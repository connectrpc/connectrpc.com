# Differences from Original RFC 008 (PR #452)

This document summarizes every structural, stylistic, and normative difference
between the standalone Connect-over-WebSocket draft in
[PR #452](https://github.com/connectrpc/connectrpc.com/pull/452) and the
integrated specification on branch `connect-protocol-websocket`
(`src/content/docs/docs/protocol.md` and
`src/content/docs/docs/governance/rfc/008-websocket-streaming.md`).

## Structural and Scope Changes

1. **Integrated into `protocol.md` rather than a separate protocol document.**
   WebSocket streaming is specified directly inside
   `src/content/docs/docs/protocol.md` (alongside `Unary-Request`,
   `Unary-Get-Request`, and `Streaming-Request`), integrated into `Summary`,
   `Outline`, and `Protocol Buffers`. RFC 008 (`008-websocket-streaming.md`) is
   now a short rationale document following the pattern of RFC 003
   (`003-http-codes.md`), rather than duplicating the normative specification.
2. **Scoped strictly to client-streaming and bidirectional-streaming RPCs.**
   * Clients `MUST NOT` open a WebSocket connection for unary or
     server-streaming RPCs.
   * WebSocket-enabled Connect handlers `MUST` reject unary and
     server-streaming procedures in-band with `unimplemented` (complete `101`
     upgrade, send `M[]`, send `S` with `unimplemented`, close `1000`, without
     dispatching), after connection-level checks pass.
   * Unary and server-streaming cardinality rules from RFC 008 §6.2 are
     removed.
   * Worked examples are changed from unary `Echo` to client-streaming
     `GreetGroup` (`connectrpc.1+json`) and bidirectional-streaming
     `ElizaService/Converse` (`connectrpc.1+proto`).
3. **Optional server capability.**
   Made explicit in the spec that WebSocket streaming is an `OPTIONAL` server
   capability (HTTP/2-only listeners cannot accept HTTP/1.1 upgrades). As with
   Connect's HTTP `GET` mode, if a client uses WebSocket streaming and the
   server supports it, the RPC works; otherwise it fails.

## Alignments with Existing `protocol.md`

4. **Dropped the mandatory Protobuf JSON requirement.**
   RFC 008 §4.3 required every server to support Protobuf JSON (`MUST`) and
   recommended Protobuf binary (`SHOULD`). Existing `protocol.md` does not
   mandate either `json` or `proto` over HTTP &mdash; a server supports
   whichever codecs it configures and returns `415` for unsupported codecs.
   Matching `protocol.md`, `## Protocol Buffers` defines
   `WebSocket-Subprotocol` for `"proto"` and `"json"` and their frame types
   without mandating a specific codec; servers select the first offered codec
   they support and reject with `400` if none match. Note that adding a `MUST`
   after shipping would be a breaking change, so this tradeoff should be
   settled before ratifying.
5. **RFC 2119 / RFC 8174 capitalization across all of `protocol.md`.**
   Existing `protocol.md` used lowercase `must`/`should`/`may`. To preserve
   RFC 008's normative precision uniformly across the entire Connect protocol,
   existing normative keywords in `protocol.md` were updated to uppercase
   `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, `MAY`, `REQUIRED`, and
   `OPTIONAL` (with an RFC 2119 / RFC 8174 convention note in the intro), while
   leaving descriptive English uses lowercase. That change is isolated in its
   own commit so the WebSocket diff can be reviewed without noise.
6. **ABNF grammar and native `protocol.md` style.**
   Handshake, message, and metadata rules are expressed in `protocol.md`'s ABNF
   style, reusing existing non-terminals (`Method-Get`, `Path`,
   `Procedure-Name`, `Message-Codec`, `Timeout-Milliseconds`, `Message`) and
   defining `WS-Metadata-Key` with exact lower-case RFC 9110 §5.6.2 token byte
   ranges.

## Edge Cases Tightened or Clarified Relative to PR #452

7. **Connection checks MUST run before completing the `101` upgrade.**
   PR #452 §4.5 listed HTTP-rejected connection failures and in-band RPC
   failures without specifying their precedence. With unary and
   server-streaming procedures now rejected in-band with `unimplemented`, a
   server that checks method kind or `connect-timeout-ms` before checking
   `Origin` or `Sec-WebSocket-Protocol` would complete `101` for a cross-origin
   request and emit a readable `S` frame to an untrusted origin (allowing a
   cross-origin page to enumerate procedures or probe validation). Requiring
   connection-level checks (HTTP-only restriction, `Origin`,
   `Sec-WebSocket-Protocol`) to run strictly before upgrading closes that leak
   at zero runtime cost, matching how upgrade handlers already execute.
8. **HTTP/2 `SETTINGS_ENABLE_CONNECT_PROTOCOL` constraint and RFC 9220.**
   PR #452 §4.1 assumed clients automatically route WebSocket handshakes to
   HTTP/1.1. That holds for standalone HTTP clients, not browsers: whenever an
   HTTP/2 listener advertises `SETTINGS_ENABLE_CONNECT_PROTOCOL=1`, Chrome and
   Firefox automatically attempt RFC 8441 Extended CONNECT over HTTP/2 instead
   of HTTP/1.1 Upgrade (the same interaction that broke Go WebSocket servers in
   `golang/go#71128` until Go disabled it by default). Without stating that an
   HTTP/1.1-only WebSocket server `MUST NOT` advertise
   `SETTINGS_ENABLE_CONNECT_PROTOCOL` (unless an intermediary proxy translates
   Extended CONNECT into HTTP/1.1 upgrades), a Connect server on an HTTP/2
   stack that enables RFC 8441 silently fails every Chrome and Firefox client
   with `1006`. Noting RFC 9220 alongside RFC 8441 closes the same ambiguity
   for HTTP/3 listeners.
9. **Client MUST send `M` immediately on open.**
   PR #452 §3.1 and §7.3 required the server to wait for client `M` before
   dispatching the handler, while §6.2 only required `M` to be the client's
   first message. Nothing forbade a client implementation from deferring `M`
   until the application writes its first request message (or waiting to read
   server `M` first). On any bidirectional stream where the server speaks
   first, a client that waits to send `M` deadlocks: the server blocks on `M`
   before running the handler, and the client blocks on the server before
   sending `M`. Requiring clients to send `M` immediately after the socket
   opens prevents that deadlock across all implementations.
10. **Outcome after `S` vs. local send error (PR #452 review question).**
    `@ajeetdsouza` raised this exact race in his PR #452 review &mdash; when
    the server terminates early with `S` and the client's application request
    stream subsequently throws while producing its next message, should the
    client surface `S` or the local send error? `@jonbodner-buf` answered in a
    PR comment that `S` wins, but the answer never made it into the RFC text.
    Leaving it unspecified invites different client libraries to disagree on
    early server errors (such as auth or validation rejections while a client
    is still streaming). Putting the rule in the spec makes client behavior
    deterministic and testable.
11. **Client-streaming second-`B` handling.**
    PR #452 §6.2 stated that a client receiving more than one `B` *"before an
    `S` without an error"* fails with `unimplemented`. Read literally, a client
    must keep reading and buffering arbitrary `B` messages until `S` arrives
    just to check whether `S` carries an error, and has no specified close code
    if it aborts early. Because a client-streaming RPC has at most one response
    message, a second `B` is already a wire violation. Failing immediately on
    the second `B` (closing with `3102` if `S` has not arrived, reporting
    `unimplemented`) bounds client memory, avoids hanging when a misbehaving
    server keeps streaming `B` frames without `S`, and keeps the close-code
    table and closing-without-`S` list complete.
12. **Handshake edge cases made explicit.**
    Each item below closes a specific ambiguity where independent Go, Python,
    Rust, and TypeScript implementations would otherwise diverge:
    * `Upgrade: websocket` and `Connection: Upgrade` `MUST NOT` be interpreted
      as a `Unary-Get-Request`: both WebSocket handshakes and Connect `GET` use
      HTTP `GET` on the same procedure path. On a `NO_SIDE_EFFECTS` unary
      procedure, a server that branches on `GET` before checking upgrade
      headers would route a WebSocket upgrade into the Connect `GET` path and
      return a missing-`encoding` `400` instead of handling it as a WebSocket
      handshake.
    * Missing `Sec-WebSocket-Protocol` (`400 Bad Request`), repeated headers,
      and case-sensitive matching: PR #452 §4.3 defined what happens when
      offered tokens are unsupported, but not when a generic WebSocket client
      omits `Sec-WebSocket-Protocol` altogether. Combining repeated headers
      follows RFC 6455 §4.1, and case-sensitive matching prevents one server
      from accepting `ConnectRPC.1+JSON` while another rejects it.
    * Clients `MUST NOT` send any `Connect-*` header on the handshake: PR #452
      §7.1 stripped all `Connect-*` handshake headers on the server, while §4.3
      only forbade `Connect-Protocol-Version` on the client. A standalone
      client that reused its HTTP header code and sent `Connect-Timeout-Ms` as
      a handshake header would silently lose its deadline. Forbidding all
      `Connect-*` handshake headers keeps client and server rules symmetric and
      catches that bug in conformance tests.
    * Query parameters in any order and unknown query parameters ignored:
      PR #452 §7.2 mentioned only `connect-timeout-ms`, leaving deployments
      that pass extra query parameters (such as routing hints, cache busters,
      or query-string auth tokens) undefined. Matching `Unary-Get-Request`'s
      rule avoids spurious rejections.
    * No `3xx` redirect following on the handshake: browsers never follow
      redirects during a WebSocket handshake (WHATWG Fetch sets redirect mode
      to `error`), whereas several non-browser WebSocket libraries follow
      `301`/`302` by default. Prohibiting redirects keeps browser and
      non-browser behavior consistent and avoids leaking ambient credentials or
      query parameters across a redirect.
    * `Origin: null`: sandboxed iframes, `file://` pages, and cross-origin
      redirects send the literal header `Origin: null` rather than omitting
      `Origin`. Because PR #452 §4.4 only contrasted a host-bearing `Origin`
      with an absent `Origin`, a naive URL parser could treat `null` as an
      empty/missing origin and skip the origin check. Explicitly requiring
      `403 Forbidden` (unless permitted) prevents an accidental auth bypass.
    * Error `details` and optional JSON `Error` body on handshake rejection:
      PR #452 §4.5 required non-browser clients to report `code` and `message`
      from a Connect `Error` body on non-`101` responses, omitting `details`
      and never stating whether servers are allowed to send a JSON `Error` body
      there. Preserving `details` matches Connect's error model everywhere
      else, and making the server JSON body an explicit `MAY` clarifies wire
      expectations without burdening proxies or minimal servers.
13. **Server `connect-` response header failure path and `S` validation.**
    PR #452 §7.4 stated that if a server handler tries to send a `connect-` key
    in `M`, the server fails the RPC with `internal` and omits the key from `M`
    and `S` &mdash; without clarifying whether `M` must still precede `S` when
    `M` itself caused the failure. Emitting `S` without `M` violates the
    client's `Awaiting M` state table and turns a server-reported `internal`
    error into a client-side protocol error (`3102`). Specifying that the
    server sends `M` (omitting any `connect-` keys) before `S` keeps both sides
    in sync. Similarly, PR #452 §9 named an empty `S` payload as a protocol
    error and §6.1 covered JSON decode failures, but neither explicitly covered
    syntactically valid JSON that violates `EndStreamResponse` (such as
    `S{"error": null}` or `S{"error": {}}`, which `protocol.md`'s
    `Error and EndStreamResponse` section already forbids). Calling that out
    closes the gap between JSON parsing and schema validation.

## Preserved Unchanged from PR #452

All remaining normative behavior from PR #452 (including the allow-list merge
in PR #452's commit `309f4f5`) is preserved unchanged:

* Single-byte markers (`M`, `B`, `C`, `S`), text/binary frame rules,
  fragmentation reassembly, and UTF-8 validation before reading markers (`1007`
  without `S`).
* Protocol error semantics (`internal`, server `1002` after `M`+`S`, client
  `3102`), with the `invalid_argument` exception for `B` codec decode failures.
* Both per-side message ordering state tables and post-`S` message discarding.
* `M` JSON array-of-arrays wire format, lower-case RFC 9110 keys, no duplicate
  keys, HTAB and empty ASCII values, whitespace trimming, unpadded base64 `-bin`
  rules (deferred decode validation), empty-by-default server allow list,
  replace semantics on allowed keys, and the complete Fetch + protocol reserved
  header list.
* Response `M` (headers) vs. `S` (`EndStreamResponse.metadata` trailers)
  separation and late-header dropping.
* `C` vs. connection-drop cancellation semantics, `1001` page navigation, and
  continued server reading after `C`.
* `connect-timeout-ms` validation, whole-RPC deadline semantics, server timeout
  clamping, PING/PONG keepalive, and idle timeout (`1011` / `3102`).
* `permessage-deflate` with mandatory `no_context_takeover` in both directions
  and browser `WebSocket.extensions` fallback.
* Decompressed whole-message size limits excluding the marker byte, compressed
  and decompressed read bounds, `1009` / `3102` handling, and 123-byte close
  reason limit.
* All close codes, IANA close code `3102`, outcome precedence over `1006`,
  graceful shutdown (`S` `unavailable` + `1001`), closing without `S` mapping,
  and server draining before closing TCP.

## Follow-Ups Outside This Spec Diff

* **Conformance suite:** drop unary and server-streaming WebSocket test cases;
  add cases for unary/server-streaming rejection (`unimplemented` in-band),
  connection-check ordering before upgrade, immediate client `M`, post-`S`
  local send failure, second-`B` on client streaming, `Origin: null`, unknown
  query parameters, and `3xx` redirects.
* **Client APIs (`connect-web`):** `createConnectTransport()` in `connect-web`
  should use WebSocket automatically for client-streaming and
  bidirectional-streaming RPCs (with no opt-in option, and no separate
  `createWebSocketTransport()` or `createTransport()` APIs). Other transports
  (`connect-node`, `connect-go`, `connect-py`, `connect-rust`) should not
  switch to WebSocket automatically, since HTTP streaming already works there.
* **IANA registry:** close code `3102` is registered; register
  `connectrpc.1+proto` and `connectrpc.1+json` in the IANA WebSocket
  Subprotocol Name Registry.

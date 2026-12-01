---
title: "008: WebSocket Streaming in Connect"
---

This RFC proposes amending the
[Connect protocol specification](/docs/protocol/#websocket-streaming) to add
optional WebSocket streaming for client-streaming and bidirectional-streaming
RPCs. This lets browser clients (and non-browser clients on HTTP/1.1-only
infrastructure) make all four RPC types using the same service definitions,
codecs, and error model, without introducing a separate user-facing protocol.

Status: **Proposal**, unratified.

## Why

Connect over HTTP supports unary and server-streaming RPCs in web browsers, but
client streaming and bidirectional streaming require streaming a request body
while reading the response. Browsers do not support full-duplex request
streaming over `fetch`.

WebSocket ([RFC 6455][]) is the full-duplex transport supported by every major
browser and passed through by most proxies and load balancers. Defining
WebSocket streaming directly inside the Connect protocol &mdash; analogous to
Connect's HTTP `GET` mode for side-effect-free unary RPCs &mdash; lets browser
client libraries such as `connect-web` use WebSocket automatically for
client-streaming and bidirectional-streaming RPCs on the standard Connect
transport, rather than forcing users to pick a separate protocol or split RPCs
across multiple clients.

## Scope: Client and Bidirectional Streaming Only

WebSocket streaming is scoped strictly to client-streaming and
bidirectional-streaming RPCs. Clients MUST NOT open WebSocket connections for
unary or server-streaming RPCs, and WebSocket-enabled Connect handlers reject
them in-band with `unimplemented`.

Each WebSocket RPC opens its own HTTP/1.1 connection (TCP, TLS, an HTTP `101`
upgrade, and an initial metadata exchange &mdash; roughly four round trips
versus one on a warm HTTP/2 connection). Running unary or server-streaming RPCs
over WebSocket also forfeits HTTP/2 and HTTP/3 multiplexing, HTTP caching,
Connect `GET`, CDN handling, and per-RPC visibility in HTTP middleware.

Specifying unary and server streaming over WebSocket would require every
conforming implementation and test suite to build and maintain code paths that
users are told never to use. Exposing a general-purpose WebSocket transport
also invites browser users who need streaming to route all RPCs over WebSocket
and hit severe latency regressions.

Restricting scope now is also the safer direction for evolution: relaxing the
rule later (for instance, if server streaming over WebSocket proves necessary
for HTTP/1.1-only proxies) is backward-compatible, whereas removing unary or
server-streaming support after implementations ship is not.

## Key Design Choices

The normative specification lives in
[WebSocket Streaming RPCs](/docs/protocol/#websocket-streaming). Its divergences
from Connect over HTTP follow directly from WebSocket and browser constraints:

* Single-byte markers replace Connect's 5-byte flags-and-length envelope
  (`M` leading metadata, `B` body, `C` client end-of-stream, `S` server
  end-of-stream), because WebSocket frames already carry message boundaries and
  lengths.
* Control messages (`M`, `C`, `S`) are always UTF-8 text frames; `B` uses
  binary frames for binary codecs (`connectrpc.1+proto`) and text frames for
  text codecs (`connectrpc.1+json`).
* Client end-of-stream (`C`) travels in-band because WebSocket has no
  half-close; servers continue reading after `C` to detect cancellation
  (`Close`) and answer `PING` frames until sending `S`.
* Application request metadata travels in `M` as a JSON array of
  `[key, value, ...]` arrays (so duplicate keys are unambiguously detectable in
  every JSON parser), because browser `WebSocket` clients cannot set custom
  handshake headers. Servers accept client `M` keys only if they appear on an
  empty-by-default allow list and never allow Fetch forbidden headers or
  protocol-controlled headers.
* Deadlines travel in the `connect-timeout-ms` query parameter so browsers can
  set them and servers can bound waiting for the client's `M` message.
* One HTTP/1.1 connection carries one RPC on the same procedure URL path, with
  codec negotiation via `Sec-WebSocket-Protocol` (`connectrpc.1+<codec>`).
* Compression uses WebSocket `permessage-deflate` ([RFC 7692][]) and requires
  `no_context_takeover` in both directions to prevent cross-message plaintext
  leaks (CRIME/BREACH).
* `S` reuses Connect's `EndStreamResponse` JSON schema and error codes
  unchanged.
* Server support is optional (HTTP/2-only listeners cannot accept HTTP/1.1
  upgrades). As with Connect's HTTP `GET` mode, if a client uses WebSocket
  streaming and the server supports it, the RPC succeeds; otherwise it fails.

## Anticipated Complications

* Browsers hide HTTP status codes, headers, and bodies on failed handshakes
  (surfacing only close code `1006`), restrict `WebSocket.close()` codes to
  `1000` and `3000`&ndash;`4999` (addressed by registering close code `3102`
  with [IANA][iana-websocket]), serialize concurrent pending WebSocket
  handshakes per host (mitigated by keeping unary and server-streaming RPCs on
  HTTP), and vary in whether `WebSocket.extensions` exposes negotiated
  `permessage-deflate` parameters.
* Browsers attach ambient credentials to WebSocket handshakes without CORS
  preflight, so servers enforce same-origin checking by default and operators
  must explicitly configure cross-origin allow lists and request-header allow
  lists. HTTP middleware sees only the upgrade request, so RPC authentication
  and authorization must run in Connect interceptors or handlers against
  effective headers.
* Browsers automatically attempt [RFC 8441][] Extended CONNECT over HTTP/2 when
  a server advertises `SETTINGS_ENABLE_CONNECT_PROTOCOL`. Servers accepting
  WebSocket streaming only over HTTP/1.1 must not advertise that setting unless
  an intermediary proxy translates Extended CONNECT into HTTP/1.1 upgrades.
* Close code `3102` is registered with IANA. Registering `connectrpc.1+proto`
  and `connectrpc.1+json` in the IANA WebSocket Subprotocol Name Registry
  remains as a follow-up.

## Alternatives

* Support all four RPC types over WebSocket: an earlier draft allowed unary and
  server-streaming RPCs over WebSocket. Rejected because unary over per-call
  HTTP/1.1 WebSockets has poor latency, loses HTTP features, adds unused
  conformance surface, and encourages split client transports.
* Multiplex multiple RPCs over a single WebSocket: amortizes connection setup,
  but requires stream IDs, per-stream flow control (to avoid head-of-line
  blocking), cancellation frames, per-RPC auth on a shared connection,
  reconnection semantics, and load-balancing workarounds &mdash; effectively
  rebuilding HTTP/2 inside WebSocket without matching HTTP/2 or HTTP/3 for
  unary calls.
* Define a separate "Connect-over-WebSocket" protocol: splits the Connect
  specification into two protocols and pushes client libraries toward separate
  transports (or hybrid wrapper transports) instead of one Connect protocol.
* Adopt RFC 8441 (HTTP/2) and RFC 9220 (HTTP/3) now: browser, proxy, and
  server-runtime support for Extended CONNECT remains uneven. Keeping the
  handshake HTTP/1.1-only works across existing infrastructure, and adopting
  Extended CONNECT later is purely additive.
* WebTransport or full-duplex `fetch`: neither is universally available across
  browsers and proxies today. When browsers support full-duplex request
  streaming over HTTP, clients can transition without changing application
  code.
* Do nothing: browser clients remain limited to unary and server-streaming
  RPCs, pushing users who need client or bidirectional streaming to build
  ad-hoc WebSocket protocols outside Connect.

## References

* [Connect Protocol Reference](/docs/protocol/#websocket-streaming)
* [RFC 6455: The WebSocket Protocol][RFC 6455]
* [RFC 7692: Compression Extensions for WebSocket][RFC 7692]
* [RFC 8441: Bootstrapping WebSockets with HTTP/2][RFC 8441]
* [RFC 9110: HTTP Semantics](https://datatracker.ietf.org/doc/html/rfc9110)
* [RFC 9220: Bootstrapping WebSockets with HTTP/3](https://datatracker.ietf.org/doc/html/rfc9220)
* [WHATWG WebSockets Standard](https://websockets.spec.whatwg.org/)
* [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/)
* [IANA WebSocket Protocol Registries][iana-websocket]

[iana-websocket]: https://www.iana.org/assignments/websocket
[RFC 6455]: https://datatracker.ietf.org/doc/html/rfc6455
[RFC 7692]: https://datatracker.ietf.org/doc/html/rfc7692
[RFC 8441]: https://datatracker.ietf.org/doc/html/rfc8441

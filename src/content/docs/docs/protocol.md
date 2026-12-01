---
title: Connect Protocol Reference
description: "The Connect protocol specification: unary and streaming RPCs over HTTP and WebSocket, with full examples and error codes."
sidebar:
  label: Connect Protocol
---

This document specifies the Connect protocol for making RPCs over HTTP, along
with an optional WebSocket transport for client-streaming and
bidirectional-streaming RPCs. Except for the WebSocket opening handshake (which
uses HTTP/1.1), the protocol does _not_ depend on framing details specific to a
particular HTTP version.

Rules use [ABNF syntax](https://datatracker.ietf.org/doc/html/rfc5234.html),
but the design goals and summary are approachable for casual readers. The key
words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in [RFC 2119][] and [RFC 8174][]
when, and only when, they appear in all capitals, as shown here. There are also
examples of [unary](#unary-examples), [streaming](#streaming-examples), and
[WebSocket streaming](#websocket-examples) RPCs.

## Design Goals

This protocol aims to:

* Be human-readable and debuggable with general-purpose HTTP tools, especially
  for unary RPCs.
* Remain conceptually close to [gRPC's HTTP/2 protocol][], so Connect
  implementations can support both protocols.
* Depend only on widely-implemented HTTP features and specify behavior in terms
  of [high-level semantics][rfc-http-semantics], so that Connect
  implementations can easily use off-the-shelf networking libraries.

## Summary

When used with Protocol Buffer schemas, the Connect protocol supports unary,
client streaming, server streaming, and bidirectional streaming RPCs, with
either binary Protobuf or JSON payloads. Over HTTP, bidirectional streaming
requires HTTP/2, while the other RPC types also support HTTP/1.1. The protocol
doesn't use HTTP trailers at all, so it works with any networking
infrastructure. To support client streaming and bidirectional streaming in web
browsers (where `fetch` cannot stream a full-duplex request body) and over
HTTP/1.1-only infrastructure, Connect also defines an optional WebSocket mode
for those two RPC types.

Unary RPCs use the `application/proto` and `application/json` Content-Types and
look similar to a stripped-down REST dialect. Most requests are POSTs, paths are
derived from the Protobuf schema, request and response bodies are valid
Protobuf or JSON (without gRPC-style binary framing), and responses have
meaningful HTTP status codes. For example:

```http
> POST /connectrpc.greet.v1.GreetService/Greet HTTP/1.1
> Host: demo.connectrpc.com
> Content-Type: application/json
>
> {"name": "Buf"}

< HTTP/1.1 200 OK
< Content-Type: application/json
<
< {"greeting": "Hello, Buf!"}
```

For RPCs that have no side effects, it is possible to use GET requests instead:

```http
> GET /connectrpc.greet.v1.GreetService/Greet?encoding=json&message=%7B%22name%22%3A%22Buf%22%7D HTTP/1.1
> Host: demo.connectrpc.com

< HTTP/1.1 200 OK
< Content-Type: application/json
<
< {"greeting": "Hello, Buf!"}
```

A request is considered to have no side effects if the associated RPC is
annotated as such with the `IdempotencyLevel` option:

```protobuf
service ElizaService {
  rpc Say(stream SayRequest) returns (SayResponse) {
    option idempotency_level = NO_SIDE_EFFECTS;
  }
}
```

The unary ABNF rules describe how metadata (like timeouts and
compression schemes) are encoded into HTTP headers and explain the details of
the error model. The [examples below](#unary-examples) also show a wider
variety of scenarios.

Streaming RPCs are naturally a bit more complex: they use the
`application/connect+proto` and `application/connect+json` Content-Types and
look similar to gRPC-Web. Requests are still POSTs and paths are still derived
from the Protobuf schema, but each request and response message is wrapped in a
few bytes of binary framing data. Responses always have an HTTP status of 200
OK, with any errors sent in the last portion of the body. For example, a client
streaming call might look like this:

```http
> POST /connectrpc.greet.v1.GreetService/GreetGroup HTTP/1.1
> Host: demo.connectrpc.com
> Content-Type: application/connect+json
>
> <binary framing: standard message>{"name": "Buf"}
> <binary framing: standard message>{"name": "Connect"}

< HTTP/1.1 200 OK
< Content-Type: application/connect+json
<
< <binary framing: standard message>{"greeting": "Hello, Buf and Connect!"}
< <binary framing: error and trailers>{}
```

Again, the ABNF rules describe the streaming HTTP headers, error model, and
framing data. The [examples below](#streaming-examples) show both successes and
errors.

For client streaming and bidirectional streaming when HTTP request streaming is
unavailable, a client can upgrade the same procedure path to a WebSocket
connection using a `connectrpc.1+<codec>` subprotocol. Each WebSocket
connection carries one RPC, and each WebSocket message begins with a
single-byte marker (`M` for leading metadata, `B` for an RPC message body, `C`
for client end-of-stream, and `S` for server end-of-stream):

```text
client →  text    M[]
client →  text    B{"name": "Buf"}
client →  text    B{"name": "Connect"}
client →  text    C
server →  text    M[]
server →  text    B{"greeting": "Hello, Buf and Connect!"}
server →  text    S{}
server →  close   1000
```

The [WebSocket examples below](#websocket-examples) show full handshakes and
both JSON and Protobuf exchanges.

## Outline

* **Request** &rarr; Unary-Request / Unary-Get-Request / Streaming-Request / WebSocket-Request
* **[Unary-Request](#unary-request)** &rarr; Unary-Request-Headers Bare-Message
* **[Unary-Get-Request](#unary-get-request)** &rarr; Unary-Get-Request-Headers
* **[Streaming-Request](#streaming-request)** &rarr; Streaming-Request-Headers \*Enveloped-Message
* **[WebSocket-Request](#websocket-request)** &rarr; WebSocket-Handshake-Request Metadata-Message \*Body-Message \[Client-End-Stream\]

Clients send HTTP requests to servers, or upgrade to a WebSocket for
client-streaming and bidirectional-streaming RPCs. Unary requests contain
exactly one message, while streaming requests contain zero or more messages.

* **Response** &rarr; Unary-Response / Streaming-Response / WebSocket-Response
* **[Unary-Response](#unary-response)** &rarr; Unary-Response-Headers Bare-Message
* **[Streaming-Response](#streaming-response)** &rarr; Streaming-Response-Headers 1\*Enveloped-Message
* **[WebSocket-Response](#websocket-response)** &rarr; WebSocket-Handshake-Response Metadata-Message \*Body-Message Server-End-Stream

Servers return HTTP responses to clients, or complete a WebSocket upgrade and
stream messages ending with a server end-of-stream message. Unary responses
contain exactly one message, while streaming responses contain one or more
messages.

The rules in this document use HTTP/2-style notation (for example, ":method
POST" and ":path /foo/bar" instead of "POST /foo/bar HTTP/1.1"). On the wire,
Connect implementations MUST represent these semantics appropriately for the
HTTP version in use.

## Unary (Request-Response) RPCs

Most RPCs are unary (or request-response). Structurally, unary RPC is similar
to the resource-oriented model of the web. The Connect protocol takes special
care to make unary RPCs easy to work with using web browsers, cURL, and other
general-purpose HTTP tools.

### Unary-Request

* **Unary-Request** &rarr; Unary-Request-Headers Bare-Message
* **Unary-Request-Headers** &rarr; Unary-Call-Specification \*Leading-Metadata
* **Unary-Call-Specification** &rarr; Method-Post Path Unary-Content-Type \[Connect-Protocol-Version\] \[Timeout\] \[Content-Encoding\] \[Accept-Encoding\]
* **Method-Post** &rarr; ":method POST"
* **Path** &rarr; ":path" "/" [Routing-Prefix "/"] Procedure-Name ; case-sensitive
* **Routing-Prefix** &rarr; \{_arbitrary prefix_\}
* **Procedure-Name** &rarr; \{_IDL-specific service &amp; method name_\} ; see [Protocol Buffers](#protobuf)
* **Message-Codec** &rarr; ("proto" / "json" / \{_custom_\})
* **Unary-Content-Type** &rarr; "content-type" "application/" Message-Codec
* **Connect-Protocol-Version** &rarr; "connect-protocol-version" "1"
* **Timeout** &rarr; "connect-timeout-ms" Timeout-Milliseconds
* **Timeout-Milliseconds** &rarr; \{_unsigned integer as ASCII string of at most 10 digits_\}
* **Content-Encoding** &rarr; "content-encoding" Content-Coding
* **Content-Coding** &rarr; "identity" / "gzip" / "br" / "zstd" / \{_custom_\}
* **Accept-Encoding** &rarr; "accept-encoding" Content-Coding \*("," [" "] Content-Coding) ; subset of HTTP quality value syntax
* **Leading-Metadata** &rarr; Custom-Metadata
* **Custom-Metadata** &rarr; ASCII-Metadata / Binary-Metadata
* **ASCII-Metadata** &rarr; Header-Name ASCII-Value
* **Binary-Metadata** &rarr; \{Header-Name "-bin"\} \{base64-encoded value\}
* **Header-Name** &rarr; 1\*( %x30-39 / %x61-7A / "\_" / "-" / ".") ; 0-9 a-z \_ - .
* **ASCII-Value** &rarr; 1\*( %x20-%x7E ) ; space &amp; printable ASCII
* **Bare-Message** &rarr; *\{binary octet\}

**Unary-Request-Headers** are sent as &mdash; and have the same semantics as
&mdash; HTTP headers. Servers MAY respond with an error if the client sends too
many headers.

If the server doesn't support the specified **Message-Codec**, it MUST respond
with an HTTP status code of 415 Unsupported Media Type.

The **Unary-Content-Type** MAY have parameters appended to it, as
described in [Section 8.3 of RFC 9110][].
If the **Unary-Content-Type** is `application/json` and the `charset` parameter
is specified, the `charset` parameter's value MUST be `utf-8`. A message
received with any other `charset` value combined with `application/json`
MUST respond with an HTTP status code of 415 Unsupported Media Type. The
`charset` parameter is ignored when the **Message-Codec** is not `json`.
All other **Unary-Content-Type** parameters MUST be ignored.

The **Connect-Protocol-Version** header distinguishes unary Connect RPC traffic
from other requests that may use the same Content-Type. (In the future, it may
also be used to support revisions to this protocol.) Clients, especially
generated clients, SHOULD send this header. Servers and proxies MAY reject
traffic without this header with an HTTP status code of 400.

Following standard HTTP semantics, servers MUST assume "identity" if the client
omits **Content-Encoding**.

If the client omits **Accept-Encoding**, servers MUST assume that the client
accepts the **Content-Encoding** used for the request if present. Servers MUST
assume that all clients accept "identity" as their least preferred encoding,
even when **Accept-Encoding** is omitted. Servers SHOULD treat **Accept-Encoding**
as an ordered list, with the client's most preferred encoding first and least
preferred encoding last. This is a simplification of standard HTTP semantics
that excludes quality values. If the client uses an unsupported **Content-Encoding**,
servers SHOULD return an error with code "unimplemented" and a message listing the
supported encodings.

If **Timeout** is omitted, the server SHOULD assume an infinite timeout. The
protocol accommodates timeouts of more than 100 days. Client implementations
MAY set a default timeout for all RPCs, and server implementations MAY clamp
timeouts to an appropriate maximum.

When **Timeout** is present, it MUST be a positive integer or zero.
No + or - SHOULD be used as a leading character and there SHOULD NOT be a
decimal point (.). If a timeout of zero is supplied, the handler is not run
and a `deadline_exceeded` error code is returned with an HTTP status code
of `504 Gateway Timeout`.

HTTP doesn't allow header values to be arbitrary binary blobs, so Connect
differentiates between **ASCII-Metadata** and **Binary-Metadata**. Binary
headers MUST use keys ending in "-bin", and implementations SHOULD emit
unpadded base64-encoded values. Implementations MUST accept both padded and
unpadded values. Because binary and non-ASCII headers are relatively uncommon,
implementations MAY represent HTTP headers using an off-the-shelf type rather
than reifying these rules in a custom type. Implementations using an
off-the-shelf type SHOULD prominently document these rules. For both ASCII and
binary metadata, keys beginning with "connect-" are reserved for use by the
Connect protocol.

**Bare-Message** is the RPC request payload, serialized using the codec
indicated by **Unary-Content-Type** and possibly compressed using
**Content-Encoding**. It's sent on the wire as the HTTP request content (often
called the body). Servers MUST NOT attempt to decompress zero-length HTTP request
content.

### Unary-Get-Request

* **Unary-Get-Request** &rarr; Unary-Get-Request-Headers
* **Unary-Get-Request-Headers** &rarr; Unary-Get-Call-Specification \*Leading-Metadata
* **Unary-Get-Call-Specification** &rarr; Method-Get Path "?" Query-Get \[Timeout\] \[Accept-Encoding\]
* **Method-Get** &rarr; ":method GET"
* **Query-Get** &rarr; \[Connect-Version-Query\] \[Base64-Query\] \[Compression-Query\] Encoding-Query Message-Query
* **Message-Query** &rarr; "message=" (*\{percent-encoded octet\})
* **Base64-Query** &rarr; "&base64=1"
* **Encoding-Query** &rarr; "&encoding=" Message-Codec
* **Compression-Query** &rarr; "&compression=" Content-Coding
* **Connect-Version-Query** &rarr; "&connect=v1"

**Unary-Get-Request** is a special variant of the unary request designed to
utilize only ordinary HTTP GET requests, for side-effect-free RPCs such as
simple queries. These requests do not require any special HTTP headers, and can
be viewed in a browser tab. They are designed to be easy to make and easy to
cache in browsers, proxies, and CDNs.

**Unary-Get-Request-Headers** are sent as &mdash; and have the same semantics as
&mdash; HTTP headers. Servers MAY respond with an error if the client sends too
many headers.

**Query-Get** is sent as the query part of the URI for the request. It has the
same semantics as HTTP URI query parameters. Clients SHOULD order parameters as
shown in the **Query-Get** rule above to maximize hit rates on shared caches.
Servers MUST accept query parameters in any order and allow unknown query parameters
alongside the Connect query parameters. Servers MAY respond with an error if the
query parameter is too long to fit in a header or results in a path or URL that
is too long.

Message payloads in Get requests SHOULD be encoded in a deterministic fashion.
Not all codecs can provide a single "canonical" encoding for any given
semantically-identical message; however, when a codec is used for an HTTP GET
request, it SHOULD at least use deterministic encoding such that a given domain
object will encode to the same exact message where possible. This is important
for the use case of cached HTTP GET requests, where multiple distinct message
encodings could lead to sub-optimal cache behavior.

**Message-Query** is the RPC request payload, serialized using the codec
indicated by **Encoding-Query** and possibly compressed using the encoding
specified in **Compression-Query**. If **Base64-Query** is specified, the raw
binary octets will be encoded with the RFC 4648 §5 "URL-safe" base64 data
encoding, otherwise a text payload can be encoded as UTF-8 using the
percent-encoding scheme specified in RFC 1738. Optionally, the base64-encoded
message MAY contain padding characters, but these characters MUST be
percent-encoded if present.

Note that base64 encoding MUST be used if the message payload contains binary
data. Payloads using percent-encoding without base64 are only permitted to have
bytes that form valid UTF-8 codepoints. Clients SHOULD NOT send requests with
percent-encoded binary data, and servers MAY reject requests with
percent-encoded binary data. Therefore, requests with any compression other
than `identity` and any encoding that uses binary data (such as `proto`)
SHOULD use base64 encoding. Also, note that clients are still REQUIRED to
explicitly specify **Base64-Query** even when base64 encoding is required.

If **Base64-Query** is present, the value of the parameter SHOULD be one. Other
values for the "base64" parameter will simply be ignored. Generally, a request
with a payload that is not base64-encoded shouldn't need a "base64" parameter.

If the server doesn't support the specified **Message-Codec**, it MUST respond
with an HTTP status code of 415 Unsupported Media Type.

Servers MUST assume "identity" if the client omits **Compression-Query**. If
the client omits **Accept-Encoding**, servers MUST assume that the client
accepts the **Compression-Query** value used for the request. Servers MUST
assume that all clients accept "identity" as their least preferred encoding.
Server implementations MAY choose to accept the full HTTP quality value syntax
for **Accept-Encoding**, but client implementations MUST restrict themselves to
sending the easy-to-parse subset outlined above. Servers SHOULD treat
**Accept-Encoding** as an ordered list, with the client's most preferred
encoding first and least preferred encoding last. If the client uses an
unsupported **Compression-Query** value, servers SHOULD return an error with
code "unimplemented" and a message listing the supported encodings.
Servers MUST NOT attempt to decompress zero-length **Message-Query**.

If **Timeout** is omitted, the server SHOULD assume an infinite timeout. The
protocol accommodates timeouts of more than 100 days. Client implementations
MAY set a default timeout for all RPCs, and server implementations MAY clamp
timeouts to an appropriate maximum. Note that timeouts, if specified, remain
specified using HTTP headers rather than query parameters.

When **Timeout** is present, it MUST be a positive integer or zero.
No + or - SHOULD be used as a leading character and there SHOULD NOT be a
decimal point (.). If a timeout of zero is supplied, the handler is not run
and a `deadline_exceeded` error code is returned with an HTTP status code
of `504 Gateway Timeout`.

The **Connect-Version-Query** parameter distinguishes Connect Get requests from
other HTTP GET requests. (In the future, it may also be used to support
revisions to this protocol.) Clients, especially generated clients, SHOULD send
this header. Servers and proxies MAY reject traffic without this parameter with
an HTTP status code of 400.

### Unary-Response

* **Unary-Response** &rarr; Unary-Response-Headers Bare-Message
* **Unary-Response-Headers** &rarr; HTTP-Status Unary-Content-Type \[Content-Encoding\] \[Accept-Encoding\] \*Leading-Metadata \*Prefixed-Trailing-Metadata
* **HTTP-Status** &rarr; ":status" ("200" / \{_error code translated to HTTP_\})
* **Prefixed-Trailing-Metadata** &rarr; Prefixed-ASCII-Metadata / Prefixed-Binary-Metadata
* **Prefixed-ASCII-Metadata** &rarr; Prefixed-Header-Name ASCII-Value
* **Prefixed-Binary-Metadata** &rarr; \{Prefixed-Header-Name "-bin"\} \{base64-encoded value\}
* **Prefixed-Header-Name** &rarr; "trailer-" Header-Name

**Unary-Response-Headers** are sent as &mdash; and have the same semantics as
&mdash; HTTP headers. This includes **Prefixed-Trailing-Metadata**: though it's
sent on the wire alongside **Leading-Metadata**, support for trailing metadata
lets Connect implementations use common interfaces for streaming and unary RPC.
Implementations MUST transparently prefix trailing metadata keys with
"trailer-" when writing data to the wire and strip the prefix when reading data
from the wire. As noted above, **Leading-Metadata** keys beginning with
"connect-" and **Prefixed-Trailing-Metadata** keys beginning with
"trailer-connect-" are reserved for use by the Connect protocol.

If **Content-Encoding** is omitted, clients MUST assume "identity". Servers
MUST either respond with an error or use a **Content-Encoding** supported by
the client.

Successful responses have an **HTTP-Status** of 200. In those cases,
**Unary-Content-Type** is the same as the request's **Unary-Content-Type**. Any parameters
appended to the request's **Unary-Content-Type** MAY be included in the response,
but are not required to be included in the response. **Bare-Message** is the
RPC response payload, serialized using the codec indicated by **Unary-Content-Type**
and possibly compressed using **Content-Encoding**. It's sent on the wire as the
HTTP response content (often called the body). Clients MUST NOT attempt to decompress
zero-length HTTP response content.

Errors are sent with a non-200 **HTTP-Status**. In those cases,
**Unary-Content-Type** MUST be "application/json". **Bare-Message** is either
omitted or a JSON-serialized [Error](#error-end-stream), possibly compressed
using **Content-Encoding** and sent on the wire as the HTTP response content.
Clients MUST NOT attempt to decompress zero-length HTTP response content. If
**Bare-Message** is an Error, **HTTP-Status** SHOULD match Error.code as specified
in [the table below](#error-codes). When reading data from the wire, client
implementations MUST use the [HTTP-to-Connect mapping](#http-to-error-code) to infer a Connect
error code if **Bare-Message** is missing or malformed.

### Examples {#unary-examples}

Using HTTP/1.1 notation, a simple request and successful response:

```http
> POST /connectrpc.greet.v1.GreetService/Greet HTTP/1.1
> Host: demo.connectrpc.com
> Content-Type: application/json
>
> {"name": "Buf"}

< HTTP/1.1 200 OK
< Content-Type: application/json
<
< {"greeting": "Hello, Buf!"}
```

The same RPC, but sent as a unary GET request instead:

```http
> GET /connectrpc.greet.v1.GreetService/Greet?message=%7B%22name%22%3A%22Buf%22%7D&encoding=json&connect=v1 HTTP/1.1
> Host: demo.connectrpc.com

< HTTP/1.1 200 OK
< Content-Type: application/json
<
< {"greeting": "Hello, Buf!"}
```

(Note that when typing into a browser URL bar, most characters will
automatically be encoded for you.)

The same RPC, but with a 5s timeout, asymmetric compression, and some
custom leading and trailing metadata.

```http
> POST /connectrpc.greet.v1.GreetService/Greet HTTP/1.1
> Host: demo.connectrpc.com
> Content-Type: application/json
> Accept-Encoding: gzip, br
> Connect-Timeout-Ms: 5000
> Acme-Shard-Id: 42
>
> {"name": "Buf"}

< HTTP/1.1 200 OK
< Content-Type: application/json
< Content-Encoding: gzip
< Trailer-Acme-Operation-Cost: 237
<
< <gzipped JSON>
```

The same RPC again, but with a Protobuf-encoded request and an error response:

```http
> POST /connectrpc.greet.v1.GreetService/Greet HTTP/1.1
> Host: demo.connectrpc.com
> Content-Type: application/proto
>
> <uncompressed binary Protobuf>

< HTTP/1.1 501 Not Implemented
< Content-Type: application/json
<
< {
<   "code": "unimplemented",
<   "message": "connectrpc.greet.v1.GreetService/Greet is not implemented"
< }
```

## Streaming RPCs

Streaming RPCs may be half- or full-duplex. In server streaming RPCs, the
client sends a single message and the server responds with a stream of
messages. In client streaming RPCs, the client sends a stream of messages and
the server responds with a single message. In bidirectional streaming RPCs,
both the client and server send a stream of messages. Depending on the Connect
implementation, IDL, and HTTP version in use, some or all of these streaming
RPC types may be unavailable.

### Streaming-Request

* **Streaming-Request** &rarr; Streaming-Request-Headers \*Enveloped-Message
* **Streaming-Request-Headers** &rarr; Streaming-Call-Specification \*Leading-Metadata
* **Streaming-Call-Specification** &rarr; Method-Post Path Streaming-Content-Type \[Connect-Protocol-Version\] \[Timeout\] \[Streaming-Content-Encoding\] \[Streaming-Accept-Encoding\]
* **Streaming-Content-Type** &rarr; "content-type" "application/connect+" Message-Codec
* **Streaming-Content-Encoding** &rarr; "connect-content-encoding" Content-Coding
* **Streaming-Accept-Encoding** &rarr; "connect-accept-encoding" Content-Coding \*("," [" "] Content-Coding)
* **Enveloped-Message** &rarr; Envelope-Flags Message-Length Message
* **Envelope-Flags** &rarr; %d0-255 ; 8 bitwise flags encoded as 1 byte unsigned integer
* **Message-Length** &rarr; \{_length of Message_\} ; encoded as 4 byte unsigned integer, big-endian
* **Message** &rarr; *\{binary octet\}

If **Streaming-Content-Type** does not begin with "application/connect+",
servers SHOULD respond with an HTTP status of 415 Unsupported Media Type. This
prevents HTTP clients unaware of Connect's semantics from interpreting a
streaming error response, which uses an HTTP Status of 200 OK, as successful.

The **Streaming-Content-Type** MAY have parameters appended to it, as
described in [Section 8.3 of RFC 9110][].
If the **Streaming-Content-Type** is `application/connect+json` and the `charset` parameter
is specified, the `charset` parameter's value MUST be `utf-8`. A message
received with any other `charset` value combined with `application/connect+json`
MUST respond with an HTTP status code of 415 Unsupported Media Type. The `charset` parameter
is ignored when the **Message-Codec** is not `json`. All other **Streaming-Content-Type**
parameters MUST be ignored.

Servers MUST interpret **Streaming-Content-Encoding** and
**Streaming-Accept-Encoding** using the same inference and error-reporting
rules as **Content-Encoding** and **Accept-Encoding**.

If **Timeout** is omitted, the server SHOULD assume an infinite timeout. The
protocol accommodates timeouts of more than 100 days. Client implementations
MAY set a default timeout for all RPCs, and server implementations MAY clamp
timeouts to an appropriate maximum.

When **Timeout** is present, it MUST be a positive integer or zero.
No + or - SHOULD be used as a leading character and there SHOULD NOT be a
decimal point (.). If a timeout of zero is supplied, the handler is not run
and a `deadline_exceeded` error code is returned.

The HTTP request content is a sequence of zero or more **Enveloped-Message**.
The first byte is **Envelope-Flags**, a set of 8 bitwise flags.

* If the least significant bit is 1, the **Message** is compressed using the
  algorithm specified in **Streaming-Content-Encoding**. If
  **Streaming-Content-Encoding** is omitted or "identity", this bit MUST be 0.
  Compression contexts are not maintained over message boundaries.
* If the next least significant bit is 1, the **Message** is an
  [EndStreamResponse](#error-end-stream) rather than the response type
  defined in the service's IDL. Response streams MUST set this bit on the final
  **Enveloped-Message** in the stream, and MUST leave this bit unset on all
  other messages in the stream. Request streams MUST always leave this bit
  unset. (Note that this is not the same as the gRPC-Web protocol, which uses
  the _most_ significant bit to mark trailers.)
* The six most significant bits are reserved for future protocol extensions.

### Streaming-Response

* **Streaming-Response** &rarr; Streaming-Response-Headers 1\*Enveloped-Message
* **Streaming-Response-Headers** &rarr; ":status 200" Streaming-Content-Type \[Streaming-Content-Encoding\] \[Streaming-Accept-Encoding\] \*Leading-Metadata

Streaming responses always have an HTTP status of 200 OK. As noted above,
server implementations MUST send an [EndStreamResponse](#error-end-stream)
as the final message in the stream, and MUST NOT send an EndStreamResponse
earlier in the stream. Any parameters appended to the request's
**Streaming-Content-Type** MAY be included in the response, but are not
required to be included in the response.

### Examples {#streaming-examples}

Using HTTP/1.1 notation and putting each **Enveloped-Message** on a separate
line for readability, a successful client streaming RPC:

```http
> POST /connectrpc.greet.v1.GreetService/GreetGroup HTTP/1.1
> Host: demo.connectrpc.com
> Content-Type: application/connect+json
>
> <flags: 0><length: 15>{"name": "Buf"}
> <flags: 0><length: 19>{"name": "Connect"}

< HTTP/1.1 200 OK
< Content-Type: application/connect+json
<
< <flags: 0><length: 39>{"greeting": "Hello, Buf and Connect!"}
< <flags: 2><length: 2>{}
```

A failed server streaming RPC:

```http
> POST /connectrpc.greet.v1.GreetService/GreetIndividuals HTTP/1.1
> Host: demo.connectrpc.com
> Content-Type: application/connect+proto
>
> <flags: 0><length: 8><binary proto>

< HTTP/1.1 200 OK
< Content-Type: application/connect+proto
<
< <flags: 2><length: 58>{"error": {"code": "unavailable", "message": "overloaded"}}
```

## WebSocket Streaming RPCs {#websocket-streaming}

WebSocket streaming carries client-streaming and bidirectional-streaming RPCs
over a WebSocket connection ([RFC 6455][]). It enables full-duplex streaming
from web browsers (where `fetch` cannot stream a request body concurrently with
reading a response) and from non-browser clients operating over HTTP/1.1-only
infrastructure.

WebSocket streaming applies only to client-streaming and bidirectional-streaming
RPCs. Clients MUST NOT open a WebSocket connection for unary or server-streaming
RPCs; those RPCs use **Unary-Request**, **Unary-Get-Request**, or
**Streaming-Request** over HTTP, where they benefit from HTTP/2 and HTTP/3
multiplexing, caching, and HTTP middleware visibility. Each WebSocket connection
carries exactly one RPC; a peer MUST NOT begin a second RPC on a connection.

WebSocket streaming is an OPTIONAL server capability (for example, an
HTTP/2-only server cannot accept HTTP/1.1 WebSocket upgrades). A server that
does not support WebSocket streaming MUST reject a WebSocket handshake with
`400 Bad Request`, as an HTTP-only endpoint does. A server that supports
WebSocket streaming MUST support the `connectrpc.1+json` subprotocol and SHOULD
support `connectrpc.1+proto` (see [Protocol Buffers](#protobuf)), so a client
that offers `connectrpc.1+json` can always connect. Such a server MAY continue
to serve client-streaming and bidirectional-streaming RPCs over HTTP
(**Streaming-Request**) on the same endpoint.

WebSocket streaming reuses Connect's procedure paths, codecs, error codes, and
[EndStreamResponse](#error-end-stream) schema. Because WebSocket frames already
delimit messages, lack half-close, and cannot carry custom request headers from
browsers, WebSocket streaming replaces **Enveloped-Message** with single-byte
message markers and carries application metadata and client end-of-stream
in-band.

### WebSocket-Request {#websocket-request}

* **WebSocket-Request** &rarr; WebSocket-Handshake-Request Metadata-Message \*Body-Message \[Client-End-Stream\]
* **WebSocket-Handshake-Request** &rarr; Method-Get Path \["?" WebSocket-Query\] WebSocket-Upgrade-Headers WebSocket-Protocol-Offer \*Handshake-Header
* **WebSocket-Query** &rarr; \[Timeout-Query\] ; alongside any other query parameters
* **Timeout-Query** &rarr; "connect-timeout-ms=" Timeout-Milliseconds
* **WebSocket-Upgrade-Headers** &rarr; "upgrade" "websocket" "connection" Connection-Tokens "sec-websocket-key" \{_base64-encoded 16-byte nonce_\} "sec-websocket-version" "13"
* **Connection-Tokens** &rarr; \{_comma-separated list of HTTP tokens that includes "Upgrade"_\}
* **WebSocket-Protocol-Offer** &rarr; "sec-websocket-protocol" WebSocket-Subprotocol \*("," \[" "\] WebSocket-Subprotocol)
* **WebSocket-Subprotocol** &rarr; "connectrpc.1+" Message-Codec
* **Handshake-Header** &rarr; \{_HTTP/1.1 request header_\}

**WebSocket-Handshake-Request** MUST be an HTTP/1.1 `GET` request per
[RFC 6455][]. This specification does not adopt Extended CONNECT over HTTP/2
([RFC 8441][]) or HTTP/3 ([RFC 9220][]). A client whose HTTP stack uses HTTP/2
MUST ensure the handshake goes over HTTP/1.1. A server supporting WebSocket
streaming MUST offer HTTP/1.1 on the listener accepting handshakes and MAY offer
HTTP/2 on the same listener for ordinary HTTP RPCs. A server offering only
HTTP/2 (including h2c) cannot accept a WebSocket handshake, and implementations
SHOULD report that as a server configuration fault rather than a client error.

Browsers automatically attempt Extended CONNECT when an HTTP/2 peer advertises
`SETTINGS_ENABLE_CONNECT_PROTOCOL`, so a server MUST NOT advertise that setting
on an HTTP/2 listener that serves Connect procedures. A server MUST refuse an
Extended CONNECT request for a Connect procedure rather than answering it as an
HTTP RPC. A proxy in front of the server that translates Extended CONNECT into
HTTP/1.1 upgrades MAY advertise the setting to clients, because the server then
receives only HTTP/1.1 handshakes.

A request carrying both `Upgrade: websocket` and `Connection: Upgrade` is a
WebSocket handshake; other tokens MAY appear alongside `Upgrade` in the
`Connection` header. Header names and the `websocket` and `Upgrade` tokens in
these headers MUST be matched case-insensitively (subprotocol tokens are matched
case-sensitively; see [WebSocket-Response](#websocket-response)). As in any
HTTP request, header order is not significant. A request carrying these upgrade
headers MUST NOT be interpreted as a **Unary-Get-Request**. A request without
these upgrade headers is handled as Connect over HTTP. A server MAY serve both
HTTP and WebSocket RPCs on any registered Connect endpoint, or a deployment MAY
mount WebSocket traffic under a routing prefix (for example, `wss://api.example.com/ws/...`).
Implementations MAY provide an option to restrict an endpoint to HTTP-only or
WebSocket-only: an HTTP-only endpoint MUST reject a WebSocket handshake with
`400 Bad Request`, and a WebSocket-only endpoint MUST reject any non-WebSocket
request with `426 Upgrade Required` and an `Upgrade: websocket` header
([Section 15.5.22 of RFC 9110][]).

Clients form the handshake URI by joining the base URL's path with
**Procedure-Name** without producing a doubled `/` separator, using the `ws` or
`wss` scheme corresponding to `http` or `https`. Query parameters MAY appear in
any order, and servers MUST ignore unknown query parameters. Clients MUST NOT
follow HTTP redirects (`3xx`) on the handshake and MUST treat any redirect
response as a handshake failure.

In **WebSocket-Protocol-Offer**, clients MUST offer one or more
**WebSocket-Subprotocol** tokens in `Sec-WebSocket-Protocol`, most preferred
first, using standard [Section 4.1 of RFC 6455][] negotiation, and MUST NOT
offer the same token twice. The codec name after `connectrpc.1+` matches the
name used in **Streaming-Content-Type**. Custom codec names MUST be lower-case
valid HTTP tokens ([Section 5.6.2 of RFC 9110][]), MUST NOT be `proto` or
`json`, and MUST define whether **Body-Message** payloads use text or binary
WebSocket frames. `Connect-Protocol-Version` is implied by the `connectrpc.1`
prefix; clients MUST NOT send `Connect-Protocol-Version` or any other
`Connect-*` header on the handshake.

Browser clients cannot set custom HTTP headers on a WebSocket handshake, so only
browser- and proxy-generated headers appear in **Handshake-Header**. Standalone
clients SHOULD likewise limit handshake HTTP headers to infrastructure headers
and send application metadata in **Metadata-Message**.

### WebSocket-Response {#websocket-response}

* **WebSocket-Response** &rarr; WebSocket-Handshake-Response Metadata-Message \*Body-Message Server-End-Stream
* **WebSocket-Handshake-Response** &rarr; ":status 101" "upgrade" "websocket" "connection" "Upgrade" "sec-websocket-accept" \{_RFC 6455 accept key_\} WebSocket-Protocol-Selected
* **WebSocket-Protocol-Selected** &rarr; "sec-websocket-protocol" WebSocket-Subprotocol

A server MUST validate connection-level requirements before completing the
`101 Switching Protocols` upgrade, and MUST reject connection-level failures
with an HTTP status without upgrading (so cross-origin pages cannot read an
in-band error). Specifically, an endpoint restricted to HTTP-only MUST respond
with `400 Bad Request`, a router in front of the Connect handler that does not
recognize the path responds with `404 Not Found`, and origin and subprotocol
checks apply as described below. On HTTP handshake rejections, a server MAY
include a JSON [Error](#error-end-stream) body with
`Content-Type: application/json`.

For **WebSocket-Protocol-Selected**, a server MUST combine repeated
`Sec-WebSocket-Protocol` request headers per
[Section 11.3.4 of RFC 6455][], ignore unrecognized tokens, match tokens
case-sensitively, select the first offered token whose codec it supports, and
echo exactly that token. If
`Sec-WebSocket-Protocol` is omitted or offers no token the server supports, the
server MUST reject the handshake with `400 Bad Request`.

A client MUST encode and decode **Body-Message** payloads with the codec of the
echoed token, and MUST verify that the echoed token matches one it offered
(case-sensitively). If the server echoes an unoffered token or echoes no token,
the handshake has failed. Some browsers fail the connection before opening
(handled as a handshake failure below); if the socket opens anyway (for example,
when the server echoes no token), a browser client MUST close it with `3102` and
fail the RPC with `internal`. Any non-browser client MUST fail the connection
without a Close frame and fail the RPC with `internal`.

#### Origin Validation

Because browsers attach ambient credentials (cookies, HTTP authentication, TLS
client certificates) to WebSocket handshakes and perform no CORS preflight, a
server MUST reject a cross-origin handshake with `403 Forbidden` unless
configured to permit that origin. A handshake with no `Origin` header is not
from a browser and MUST NOT be rejected on origin grounds.

Same-origin means the host and port of the `Origin` header, as written, match
the `Host` header case-insensitively. A server MUST NOT include a scheme
inferred from the connection or from proxy headers in this comparison: a
TLS-terminating proxy forwards `Origin: https://...` over a plaintext
connection, so comparing against the connection scheme would reject same-origin
pages. Because the comparison ignores the scheme, a page served over plain HTTP
from the same host as the server also passes this check, so a deployment that
serves plain HTTP on that host SHOULD use HSTS or configure the server to accept
only `https` origins. Default ports are not stripped: if a proxy adds an
explicit default port such as `:443` to `Host`, the comparison fails and the
deployment MUST configure permitted origins explicitly. An `Origin` of `null`
does not match `Host` and MUST be rejected with `403 Forbidden` unless
explicitly permitted.

#### Handshake Failures and In-Band Rejections

Once connection-level checks succeed, if the server rejects the RPC before
dispatch, it MUST complete the `101` upgrade, send `M[]`, send an `S` message
carrying the error, and close with `1000`, without dispatching the RPC handler
and without waiting for the client's `M` message. Because `M` and `S` are always
JSON text frames, the client can always parse the error. This applies to:

* A unary or server-streaming procedure, reported as `unimplemented`.
* An invalid `connect-timeout-ms` query parameter, reported as
  `invalid_argument`.
* A `connect-timeout-ms` value of `0`, reported as `deadline_exceeded`.

A server MUST report a handshake for a procedure it does not serve in one of
two ways: refuse the handshake with `404 Not Found`, or complete the upgrade and
report `unimplemented` in-band as above. When routing reaches the Connect
handler, the server SHOULD report the unknown procedure in-band, because
browser clients can read `S` but not an HTTP status. A router in front of the
Connect handler that does not recognize the path answers `404 Not Found`, and a
non-browser client infers `unimplemented` from that status.

The [WHATWG WebSockets Standard][] prevents browser scripts from distinguishing
a rejected handshake from an unreachable host, refused connection, or TLS error;
all surface as close code `1006`, with no access to the HTTP status, headers, or
body. A browser client whose connection fails before opening MUST fail the RPC
with `unavailable`, and the error message SHOULD note that the reason is not
available to the client. A non-browser client receiving any response other than
`101 Switching Protocols` MUST fail the RPC: if the response body is a Connect
[Error](#error-end-stream), the client MUST report its code, message, and
details; otherwise the client MUST infer the code from the HTTP status using
[HTTP to Error Code](#http-to-error-code).

### WebSocket-Message {#websocket-message}

* **WebSocket-Message** &rarr; Metadata-Message / Body-Message / Client-End-Stream / Server-End-Stream
* **Metadata-Message** &rarr; %x4D Metadata-JSON ; "M" followed by JSON array of metadata entries
* **Body-Message** &rarr; %x42 Message ; "B" followed by codec-encoded RPC message
* **Client-End-Stream** &rarr; %x43 ; "C" with no payload (client to server only)
* **Server-End-Stream** &rarr; %x53 End-Stream-JSON ; "S" followed by EndStreamResponse JSON object (server to client only)
* **End-Stream-JSON** &rarr; \{_JSON-serialized EndStreamResponse_\} ; see [Error and EndStreamResponse](#error-end-stream)

Every **WebSocket-Message** MUST contain exactly one single-byte marker followed
immediately by its payload, with nothing in between:

| Marker | Name | Direction | Frame Type | Payload |
| ------ | ---- | --------- | ---------- | ------- |
| `M` (`0x4D`) | Leading-Metadata | either | text | JSON array of metadata entries |
| `B` (`0x42`) | Body | either | codec-dependent | codec-encoded RPC message |
| `C` (`0x43`) | Client-End-Stream | client &rarr; server | text | none |
| `S` (`0x53`) | Server-End-Stream | server &rarr; client | text | `EndStreamResponse` JSON object |

These four markers are the only valid markers in protocol version
`connectrpc.1`. Any future marker SHOULD be a printable ASCII character
(`0x21`&ndash;`0x7E`), so it is readable in browser developer tools. Every
ASCII byte (`0x00`&ndash;`0x7F`) is also a valid single-byte UTF-8 sequence,
as a text frame requires. An empty message (no marker), an unknown marker, or
a marker sent in the wrong direction (`S` from a client, `C` from a server) is a
protocol error; receivers MUST NOT skip or guess at an unknown marker.

Framing applies to whole WebSocket messages, not individual frames. Senders MAY
fragment a message across continuation frames ([Section 5.4 of RFC 6455][]), and
receivers MUST reassemble the full message before interpreting the marker.

`M`, `S`, and `C` MUST always be sent as text frames. `B` MUST be sent as a
binary frame if and only if the negotiated codec is binary
(`connectrpc.1+proto`, or a binary custom codec), and as a text frame otherwise
(`connectrpc.1+json`, or a text custom codec). Mixing text and binary frames on
a connection is expected when the codec is binary. A message received in the
wrong frame type for its marker and negotiated codec is a protocol error, and the
error message MUST name the expected frame type.

`C` MUST carry no payload; any payload on `C` is a protocol error. `M` and `S`
without a payload are protocol errors (empty metadata is `M[]`; an empty
end-of-stream is `S{}`). A `B` payload, including an empty one, is decoded by
the negotiated codec: under Protobuf binary an empty payload decodes as the
empty message, whereas under Protobuf JSON an empty payload fails to decode
because the empty JSON message is `{}`.

Every text message MUST contain valid UTF-8 ([Section 8.1 of RFC 6455][]), and
text codecs MUST produce valid UTF-8. Receivers MUST validate UTF-8 on every
text message before reading its marker. A receiver finding invalid UTF-8 MUST
fail the connection with close code `1007` without sending `S`. A client that
validates UTF-8 itself fails the RPC with `internal`. A client built on the
WebSocket API (such as a browser, where the runtime closes with `1002`, `1007`,
or drops the connection without a Close frame and exposes only `1006`) fails the
RPC with `unavailable`.

#### Message Ordering and Cardinality

Each peer sends its `M` message first, even when it has no metadata (`M[]`). A
client MUST send `M` immediately after the socket opens, without waiting for the
application's first request message or for the server's `M` message; because the
server waits for the client's `M` before dispatching the RPC handler, waiting
would deadlock bidirectional streams where the server speaks first. The client
then sends zero or more `B` messages followed by `C` (unless it has already
received `S` or cancels the RPC). The server sends `M`, zero or more `B`
messages, and exactly one `S`.

Servers track client messages according to this state table:

| Server state | Valid next client message | Any other message |
| ------------ | ------------------------- | ----------------- |
| Awaiting `M` | `M` &rarr; Open | protocol error |
| Open | `B` &rarr; Open; `C` &rarr; Closed | protocol error |
| Closed (`C` received) | none | protocol error |
| Done (`S` sent) | none | discarded |

After a server sends `S`, client messages already in flight may still arrive;
the server MUST discard them rather than treat them as protocol errors.

Clients track server messages according to this state table:

| Client state | Valid next server message | Any other message |
| ------------ | ------------------------- | ----------------- |
| Awaiting `M` | `M` &rarr; Open | protocol error |
| Open | `B` &rarr; Open; `S` &rarr; Done | protocol error |
| Done (`S` received) | none | discarded |

After a client receives `S`, it MUST NOT send anything more except a Close frame
(including its own `M` or `C` if not yet sent). Once `S` has arrived, the RPC's
outcome is the result carried in `S`, even if a subsequent local send fails (for
example, if the application's request stream throws while producing its next
message). A server MUST NOT send any message after `S`; a client that receives
one MUST discard it rather than treat it as a protocol error.

Bidirectional streaming allows zero or more `B` messages in each direction, in
any interleaving. Client streaming allows zero or more client `B` messages,
while the server MUST send at most one `B` message and MUST send exactly one `B`
message before an `S` without an error. On a client-streaming RPC, a client that
receives zero `B` messages before an `S` without an error MUST fail the RPC and
SHOULD use code `unimplemented`; a client that receives a second `B` message
MUST fail the RPC, close with `3102`, and SHOULD use code `unimplemented`.

#### Protocol Errors

Wherever this section specifies a protocol error, the receiver MUST end the
stream and MUST NOT skip the offending message and continue. The error message
SHOULD describe the violation. A server MUST send its `M` message if it has not
yet sent one, send an `S` message with code `internal`, and close with `1002`. A
client MUST fail the RPC with code `internal` and close with `3102`.

One exception applies to the error code: a `B` payload that fails codec decoding
is a protocol error, but is reported with code `invalid_argument` (matching
Connect over HTTP) while still closing with `1002` (server) or `3102` (client).
Malformed or invalid `M` or `S` payloads (including JSON that does not conform
to [EndStreamResponse](#error-end-stream)) are reported as `internal`.

Two conditions end the stream without sending `S`: invalid UTF-8 in a text
message (`1007`) and a message exceeding the receiver's size limit (`1009`,
where a server `S` is OPTIONAL).

### WebSocket-Metadata {#websocket-metadata}

* **Metadata-JSON** &rarr; "[" \[Metadata-Entry \*("," Metadata-Entry)\] "]" ; JSON array (whitespace allowed per RFC 8259)
* **Metadata-Entry** &rarr; "[" Metadata-Key-String "," Metadata-Value-String \*("," Metadata-Value-String) "]"
* **Metadata-Key-String** &rarr; \{_JSON string whose decoded value matches WS-Metadata-Key_\}
* **Metadata-Value-String** &rarr; \{_JSON string whose decoded value matches WS-Metadata-Value_\}
* **WS-Metadata-Key** &rarr; 1\*( %x21 / %x23-27 / %x2A-2B / %x2D-2E / %x30-39 / %x5E-7A / %x7C / %x7E ) ; lower-case RFC 9110 token
* **WS-Metadata-Value** &rarr; \*( %x09 / %x20-7E ) ; HTAB, space, and visible ASCII (or base64 when key ends in "-bin")

**Metadata-JSON** (in either direction) MUST be a JSON array of entries, where
each entry is a JSON array of at least two JSON strings: the key followed by one
or more values (for example,
`[["acme-tenant", "tenant-42"], ["x-custom", "foo", "bar"]]`). Empty metadata
MUST be sent as `[]`. A JSON object, `null`, a non-array entry, an entry with
fewer than two elements (such as `["acme-tenant"]`), or a non-string element is
a protocol error.

Entry order carries no meaning, while value order within an entry MUST be
preserved. Per [Section 5.3 of RFC 9110][], a key's values are equivalent to one
value joined with `, `, and a receiver MAY combine them. A receiver that has
combined values cannot tell a comma inside a value from a comma between values.
This affects only keys that carry more than one value, not values that are
always interpreted as a single value (such as dates).

Keys MUST match **WS-Metadata-Key** (valid lower-case HTTP field names per
[Section 5.6.2 of RFC 9110][]); upper-case characters (`A`&ndash;`Z`) or invalid
characters are protocol errors. A key MUST NOT appear in more than one entry in
an `M` message (with no `Set-Cookie` exception); all values for a key belong in
its single entry, and duplicate keys are protocol errors.

Values for keys not ending in `-bin` MUST match **WS-Metadata-Value**: visible
ASCII (`0x21`&ndash;`0x7E`), space (`0x20`), and horizontal tab (`0x09`), per
[Section 5.5 of RFC 9110][] excluding `obs-text` (`0x80`&ndash;`0xFF`). Unlike
Connect over HTTP's **ASCII-Value**, values in `M` MAY contain horizontal tab
and MAY be empty (`""`, for example `["acme-tenant", ""]`). Senders SHOULD NOT
include leading or trailing space or horizontal tab; receivers MUST trim leading
and trailing space and horizontal tab before delivering values, preserving
internal whitespace (a whitespace-only value becomes empty).

Values for keys ending in `-bin` carry arbitrary bytes base64-encoded with the
standard alphabet. Senders MUST NOT pad base64 values, and receivers MUST accept
both padded and unpadded values. Receivers SHOULD NOT treat invalid base64 as a
protocol error while parsing `M`, and SHOULD instead report it when the
application decodes the value. Except for invalid base64 on `-bin` keys, any
violation of these rules is a protocol error.

#### Request Metadata and Allow List

A server builds an RPC's effective request headers by starting from the
handshake HTTP request headers &mdash; lower-casing header names and excluding
`Connection`, `Upgrade`, every header beginning with `Sec-WebSocket-`, and every
header beginning with `Connect-` &mdash; and then applying the client's `M`
message before dispatching the RPC. Because `Connect-*` headers are excluded
from the handshake, deadlines travel only via **Timeout-Query** in the query
string.

A server accepts a key in a client's `M` message only if it is not a reserved
key and appears on the server's allow list. The allow list is empty by default
unless a deployment configures it, and does not apply to handshake HTTP headers.
A key not on the allow list is a protocol error, and the error message SHOULD
name the key and state that it is not on the allow list. Each accepted key in a
client's `M` message replaces any value the handshake HTTP request carried for
that key.

The resulting effective headers are what Connect interceptors and business logic
see, and what RPC authentication and authorization MUST inspect. Because HTTP
middleware runs only on the handshake and never sees `M`, middleware can
authorize the connection, while RPC-level authorization MUST run in Connect
interceptors or handlers. Deployments MUST NOT place infrastructure-set identity
headers (such as user headers added by an authenticating proxy or
client-certificate headers added by a TLS-terminating proxy) on the allow list,
as doing so lets any client forge them.

A key in a client's `M` message MUST NOT be any of the following reserved names,
and MUST be rejected as a protocol error (even if configured on the allow list,
and never silently ignored):

* Any [forbidden request-header name][fetch-forbidden-header]: `accept-charset`,
  `accept-encoding`, `access-control-request-headers`,
  `access-control-request-method`, `connection`, `content-length`, `cookie`,
  `cookie2`, `date`, `dnt`, `expect`, `host`, `keep-alive`, `origin`, `referer`,
  `set-cookie`, `te`, `trailer`, `transfer-encoding`, `upgrade`, `via`, any name
  beginning with `proxy-` or `sec-`, and `x-http-method`,
  `x-http-method-override`, and `x-method-override` (forbidden outright
  regardless of value).
* Protocol-controlled names: any name beginning with `connect-`, as well as
  `content-type` and `content-encoding`.

#### Response Metadata

HTTP headers on the server's `101` handshake response are not RPC metadata
(browsers cannot read them and handlers have not yet run). Leading response
metadata travels in the server's `M` message (surfaced as response headers), and
trailing response metadata travels in `EndStreamResponse.metadata` inside `S`
(surfaced as response trailers). These are separate namespaces: a key MAY appear
in both with unrelated values, neither shadows the other, and receivers MUST
preserve the distinction between headers and trailers.

A server sends `M` when its handler sends the first `B` or `S`, or on an
explicit flush prior to either. Any response headers set after `M` has been sent
MUST be dropped. A server MUST NOT send any key beginning with `connect-` in its
`M` or `S` message; if the application attempts to do so, the server fails the
RPC with `internal`, sends `M` if not yet sent (omitting any `connect-` keys),
sends `S` with `internal` (omitting any `connect-` keys), and closes with
`1000`.

In `S`, `EndStreamResponse.metadata` keeps Connect's JSON object format
(`{"key": ["value", ...]}`) so one decoder serves both HTTP and WebSocket
streams. Its keys MUST be valid HTTP field names
([Section 5.6.2 of RFC 9110][]), the same characters that **WS-Metadata-Key**
permits, rather than the narrower **Header-Name**, so any key valid in `M` is
also valid in `S`. Its keys SHOULD be lower-case, and receivers MUST compare
them case-insensitively.

Because `M` arrives as a WebSocket message, an implementation that populates a
call-scoped metadata object during receive cannot safely expose concurrent reads
of that object alongside a receive on the same stream.

### End of Stream and Cancellation {#websocket-end-of-stream}

A client MUST end its request stream with exactly one `C` message (a bare text
frame with no payload), unless it has already received `S` or cancels the RPC. A
server MUST treat `C` as request end-of-stream. A client MUST NOT send any
message after `C`, and client APIs SHOULD report an attempt to send after `C`
as an error. A server MUST NOT deliver any message arriving after `C` and MUST
treat it as a protocol error.

Closing the connection before receiving `S` (whether or not `C` was sent)
cancels the RPC. When a browser navigates away from a page, it sends close code
`1001`, which servers MUST treat as client cancellation. A server whose
connection ends before it sends `S` MUST treat the RPC as canceled by the client
(whether or not it received `C`) and MUST NOT attempt to send `S`. Once a server
has sent `S`, the end of the connection MUST NOT be treated as a cancellation.

Implementations MUST allow RPC handlers to distinguish `C` (client finished
sending and is awaiting a response) from a dropped or closed connection
(cancellation). To detect connection closure after `C`, a server MUST continue
reading from the connection until it sends `S`: reads of the request stream
return end-of-stream, PING frames are still answered, any data message is a
protocol error, and connection closure surfaces as cancellation.

A server MUST end its response stream with exactly one `S` message (never more
than one), carrying a JSON [EndStreamResponse](#error-end-stream) in a text
frame (smallest valid payload is `{}`). After sending `S`, the server SHOULD
send a Close frame with the code assigned in
[Connection Closure](#websocket-closure) and drain before closing.

A client that has received `S` MAY close without sending `C`, and the RPC is
complete. A server MUST NOT require `C` after it has sent `S` and MUST NOT
report its absence as an error. A client that observes the connection closing
without `S` MUST treat the RPC as failed.

### Deadlines and Keepalive {#websocket-deadlines-keepalive}

A client MAY express a deadline using the OPTIONAL **Timeout-Query**
(`connect-timeout-ms`) query parameter on the handshake URI, whose value is in
milliseconds and MUST be `0` or a positive integer of at most 10 ASCII digits. A
server MUST reject each of the following as `invalid_argument` in-band without
dispatching:

* an empty value;
* any non-digit character (including `+`, `-`, or `.`);
* more than 10 digits;
* the parameter appearing more than once.

A value of `0` means the handler is not dispatched and the server reports
`deadline_exceeded` in-band.

The deadline bounds the entire RPC, not the gap between messages. The server's
timer starts when it accepts the handshake; the client's timer starts when it
sends the handshake request. A receiver MUST NOT extend or reset the deadline
when a message arrives, and MUST NOT treat the deadline as an inactivity
timeout. When the server's deadline expires, the server MUST send `M` (if not
yet sent), send `S` with code `deadline_exceeded`, and close with `1000`; this
applies even if the client's `M` has not yet arrived. If the client's timer
expires before `S` arrives, the client fails the RPC with `deadline_exceeded`
and closes with `1000` (which the server treats as a cancellation).

A server SHOULD impose a configurable maximum deadline of its own (generously
defaulted, since streams may be long-lived) so a peer that upgrades and never
sends `M` cannot hold a connection open indefinitely. The effective deadline is
the shorter of the client and server deadlines.

Either peer MAY send WebSocket PING frames, and a server SHOULD send them at a
configurable interval so intermediaries do not close idle connections.
[Section 5.5.2 of RFC 6455][] requires answering every PING with PONG (including
after `C`). Implementations MUST NOT place application data in PING frames.

A peer MAY configure an idle timeout. If no frame of any kind (data message,
PING, or PONG) arrives within that period, the peer MUST treat the connection as
ended: a server cancels the RPC and closes with `1011`, and a client fails the
RPC with `unavailable` and closes with `3102`. A PONG counts as a received
frame, keeping silent streams alive. The idle timeout verifies transport
liveness and is independent of the RPC deadline.

### Compression and Size Limits {#websocket-compression-limits}

Compression is performed only at the WebSocket layer using `permessage-deflate`
([RFC 7692][]); there is no message-level compression or
**Streaming-Content-Encoding**.

A server MUST require `no_context_takeover` in both directions
(`client_no_context_takeover` and `server_no_context_takeover`), imposing them
unilaterally under [Section 7.1.1 of RFC 7692][] if the client did not offer
them, because a compression context shared across messages leaks plaintext
across trust boundaries (CRIME/BREACH). A server that cannot negotiate
`permessage-deflate` with `no_context_takeover` in both directions MUST leave
compression disabled rather than fall back to a shared context.

A client SHOULD verify the negotiated compression parameters (exposed in
browsers via `WebSocket.extensions`). If the handshake response negotiates
`permessage-deflate` without both `client_no_context_takeover` and
`server_no_context_takeover`, the client SHOULD fail the RPC with `internal` and
close the connection with `3102`, naming the compression parameters in the close
reason. Some browsers report only the extension name in `WebSocket.extensions`
without parameters; a client running in such a browser cannot verify the
negotiated parameters and SHOULD skip this check, noting that it cannot then
detect a misconfigured server or proxy using context takeover. If an
intermediary proxy negotiates its own `permessage-deflate` with the client
(independently of the server) and uses context takeover, a verifying client
fails the RPC on open with `internal` and closes with `3102`.

Either receiver (client or server) MAY impose a maximum message size, applied to
the decompressed size of a whole WebSocket message reassembled across
continuation frames. The marker byte MUST NOT count toward the limit; the limit
is the size of the payload itself.

Receivers that control their own framing (non-browser peers; browsers deliver
only whole decompressed messages) and enforce a size limit MUST bound both
compressed bytes received and decompressed bytes, MUST stop reading once the
limit is exceeded (reading at most the limit plus a bounded margin), MUST
discard abandoned bytes with the connection, and MUST NOT resume the stream.

A server rejecting an oversized client message closes with `1009`. It MAY first
send `M` (if not yet sent) and `S` carrying code `resource_exhausted`, or it MAY
close immediately with `1009` without `S`. A client that receives close code
`1009` before `S` MUST fail the RPC with `resource_exhausted`.

A client rejecting an oversized server message fails the RPC with
`resource_exhausted`. A non-browser client SHOULD close with `1009`. Because
browser scripts cannot pass `1009` to `WebSocket.close()` (which throws
`InvalidAccessError`), a browser client enforcing its own limit closes with
`3102` (though a browser engine itself may send `1009` when its own internal
limit is exceeded). The close reason SHOULD specify the limit and MUST be no
more than 123 UTF-8 bytes ([Section 5.5 of RFC 6455][]).

### Connection Closure {#websocket-closure}

| Condition | Server sends | Client sends |
| --------- | ------------ | ------------ |
| Normal completion | `1000` | `1000` |
| Client cancels before `S` | &mdash; | `1000` |
| Page navigates away | &mdash; | `1001` (sent by browser) |
| Client deadline expires | &mdash; | `1000` |
| Server deadline expires | `1000` (after `S` with `deadline_exceeded`) | &mdash; |
| Server shuts down | `1001` (after `S` with `unavailable`) | &mdash; |
| Protocol error | `1002` (after `S`) | `3102` |
| Message in wrong frame type | `1002` (after `S`) | `3102` |
| Client-streaming cardinality violation | &mdash; | `3102` |
| Invalid UTF-8 | `1007` (no `S`) | `1007` (browsers: `1002`, or no Close) |
| Message exceeded size limit | `1009` (`S` optional) | `1009`, or `3102` from browser script |
| Compression parameters not acceptable | &mdash; | `3102` |
| Idle timeout | `1011` | `3102` |
| Server tried to send a `connect-` key | `1000` (after `S` with `internal`) | &mdash; |
| Server could not marshal its `S` message | `1011` | &mdash; |
| Internal client error | &mdash; | `3102` |
| Peer terminated without a closing handshake | (none) | (none) |

The [WHATWG WebSockets Standard][] restricts script-initiated close codes to
`1000` and `3000`&ndash;`4999`. Close code [`3102`][iana-websocket] is
registered with IANA for Connect WebSocket client errors. A client MUST always
specify a valid close code when closing, and MUST use `3102` for any unexpected
client condition.

A client MUST take the RPC's outcome from `S` (or its absence), and MUST NOT
derive it from the close code &mdash; with the two exceptions that close without
`S`: `1007` (`internal`) and `1009` (`resource_exhausted`). A browser surfaces
an absent Close frame as `1006`; a client MUST NOT report `1006` as a transport
failure without first checking whether `S` arrived.

A server shutting down while an RPC is in progress SHOULD send `M` (if not yet
sent), send `S` with code `unavailable`, and close with `1001`
([Section 7.4.1 of RFC 6455][]).

A client MUST treat a connection closing without `S` as a failed RPC and MUST
NOT infer success from close code `1000`. It MUST report `unavailable`
(including for `1006`), unless another rule assigns a specific code:

* `canceled`: client canceled the RPC;
* `deadline_exceeded`: client deadline expired;
* `invalid_argument`: client could not decode a `B` payload;
* `internal`: client detected any other protocol error, or server closed with
  `1007`;
* `resource_exhausted`: client rejected an oversized message, or server closed
  with `1009`;
* `unimplemented`: client received a second `B` message on a client-streaming
  RPC.

Whenever a server sends a Close frame (with or without `S`), it SHOULD stop
interpreting incoming messages, MAY close the write side of the transport, and
SHOULD continue reading and discarding incoming frames until it receives the
client's Close frame or reaches a byte limit or time limit, before closing the
TCP connection. A server SHOULD NOT close the connection while unread data may
remain and neither limit has been reached, because a TCP reset can destroy `S`
and the Close frame before the client reads them. The server initiates the TCP
close first, per [Section 7.1.1 of RFC 6455][]. After an oversized message, the
byte limit keeps draining within the bounded margin.

### Examples {#websocket-examples}

A successful client-streaming RPC over `connectrpc.1+json` (all WebSocket
messages are text frames):

```http
> GET /connectrpc.greet.v1.GreetService/GreetGroup HTTP/1.1
> Host: demo.connectrpc.com
> Origin: https://demo.connectrpc.com
> Upgrade: websocket
> Connection: Upgrade
> Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
> Sec-WebSocket-Version: 13
> Sec-WebSocket-Protocol: connectrpc.1+json

< HTTP/1.1 101 Switching Protocols
< Upgrade: websocket
< Connection: Upgrade
< Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
< Sec-WebSocket-Protocol: connectrpc.1+json
```

```text
client →  text    M[]
client →  text    B{"name": "Buf"}
client →  text    B{"name": "Connect"}
client →  text    C
server →  text    M[]
server →  text    B{"greeting": "Hello, Buf and Connect!"}
server →  text    S{}
server →  close   1000
```

A bidirectional-streaming RPC over `connectrpc.1+proto` with a 30-second
deadline, custom leading metadata, mixed text and binary frames, and trailing
metadata:

```http
> GET /connectrpc.eliza.v1.ElizaService/Converse?connect-timeout-ms=30000 HTTP/1.1
> Host: demo.connectrpc.com
> Origin: https://demo.connectrpc.com
> Upgrade: websocket
> Connection: Upgrade
> Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
> Sec-WebSocket-Version: 13
> Sec-WebSocket-Protocol: connectrpc.1+proto, connectrpc.1+json

< HTTP/1.1 101 Switching Protocols
< Upgrade: websocket
< Connection: Upgrade
< Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
< Sec-WebSocket-Protocol: connectrpc.1+proto
```

```text
client →  text    M[["acme-tenant", "tenant-42"]]
client →  binary  B<binary proto>
server →  text    M[["acme-session", "s-1"]]
server →  binary  B<binary proto>
client →  binary  B<binary proto>
client →  text    C
server →  binary  B<binary proto>
server →  text    S{"metadata": {"acme-operation-cost": ["237"]}}
server →  close   1000
```

## Error Codes {#error-codes}

Connect represents categories of errors as codes, and each code maps to a
specific HTTP status code. The codes and their semantics were chosen to match
gRPC. Only the codes below are valid &mdash; there are no user-defined codes.

| Code | HTTP Status | Description |
| ---- | ----------- | ----------- |
| `canceled` | 499 Client Closed Request | RPC canceled, usually by the caller. |
| `unknown` | 500 Internal Server Error | Catch-all for errors of unclear origin and errors without a more appropriate code. |
| `invalid_argument` | 400 Bad Request | Request is invalid, regardless of system state. |
| `deadline_exceeded` | 504 Gateway Timeout | Deadline expired before RPC could complete or before the client received the response. |
| `not_found` | 404 Not Found | User requested a resource (for example, a file or directory) that can't be found. |
| `already_exists` | 409 Conflict | Caller attempted to create a resource that already exists. |
| `permission_denied` | 403 Forbidden | Caller isn't authorized to perform the operation. |
| `resource_exhausted` | 429 Too Many Requests | Operation can't be completed because some resource is exhausted. Use unavailable if the server is temporarily overloaded and the caller should retry later. |
| `failed_precondition` | 400 Bad Request | Operation can't be completed because the system isn't in the required state. |
| `aborted` | 409 Conflict | The operation was aborted, often because of concurrency issues like a database transaction abort. |
| `out_of_range` | 400 Bad Request | The operation was attempted past the valid range. |
| `unimplemented` | 501 Not Implemented | The operation isn't implemented, supported, or enabled. |
| `internal` | 500 Internal Server Error | An invariant expected by the underlying system has been broken. Reserved for serious errors. |
| `unavailable` | 503 Service Unavailable | The service is currently unavailable, usually transiently. Clients should back off and retry idempotent operations. |
| `data_loss` | 500 Internal Server Error | Unrecoverable data loss or corruption. |
| `unauthenticated` | 401 Unauthorized | Caller doesn't have valid authentication credentials for the operation. |

When choosing between `invalid_argument`, `failed_precondition`, and `out_of_range`,
use `invalid_argument` if the failure is independent of the system state. For
example, attempting to seek to a file offset larger than 2^32-1 on a 32-bit
system should return `invalid_argument`. Use `out_of_range` as a common
sub-category of `failed_precondition`, so clients iterating through a space can
detect when they're done. For example, attempting to seek past the
end of a particular file should return `out_of_range`.

When choosing between `unauthenticated`, `permission_denied`, `resource_exhausted`, and
`not_found`, use `unauthenticated` if the user can't be identified or presents
invalid credentials. Use `resource_exhausted` if a per-user quota (for example, a
rate limit) is exhausted. Use `not_found` if an operation is denied for a class
of users (for example, because of a gradual rollout or an undocumented
allowlist). Use `permission_denied` for other authorization-based rejections.

When choosing between `failed_precondition`, `aborted`, and `unavailable`, use
`unavailable` if the client can back off and retry the operation. Use `aborted` if
the client should retry at a higher level (for example, restarting a
read-modify-write cycle). Use `failed_precondition` if the client must explicitly
fix the system state before retrying (for example, by emptying a directory
before attempting to remove it).

Clients must exercise judgment when deciding which errors to retry &mdash;
there's no set of error codes which are safe to retry for all applications.
Typically, services explicitly identify idempotent methods in their IDL.

If clients receive a response with non-200 HTTP status codes and no explicit
Connect error code, they SHOULD infer a Connect code using the following table.
This mapping is a superset of gRPC's: in all cases where gRPC maps an HTTP
status code to a specific gRPC status code (that is, something other than
unknown or internal), Connect maps to the semantically-equivalent error code.

#### HTTP to Error Code {#http-to-error-code}

| HTTP Status | Inferred Code |
| ----------- | ------------- |
| 400 Bad Request | `internal` |
| 401 Unauthorized | `unauthenticated` |
| 403 Forbidden | `permission_denied` |
| 404 Not Found | `unimplemented` |
| 429 Too Many Requests | `unavailable` |
| 502 Bad Gateway | `unavailable` |
| 503 Service Unavailable | `unavailable` |
| 504 Gateway Timeout | `unavailable` |
| _all others_ | `unknown` |

## Error and EndStreamResponse {#error-end-stream}

Connect serializes errors and the block of data at the end of each response
stream using JSON. This keeps errors human-readable and easy to debug.

An `Error` is a code, an optional message, and an optional array of details.
Code and message (if present) are UTF-8 strings. When message is omitted or the
empty string, clients MAY synthesize a user-facing message (and thereby avoid
representing the message as an optional or nullable type, if such types exist
in the implementation language). `{"code": null}` and `{}` are invalid. The
simplest form of `Error` contains just a code:

```json
{
  "code": "unavailable"
}
```

Details are an optional mechanism for servers to attach strongly-typed messages
to errors. Each detail is an object with "type" and "value" properties and any
number of other properties. The "type" field contains the fully-qualified
Protobuf message name as a UTF-8 string, and the "value" field contains
unpadded, base64-encoded binary Protobuf data. For readability on the wire,
server implementations MAY also serialize the detail to JSON and include the
resulting value under the "debug" key. Clients MUST NOT depend on data in the
"debug" key when deserializing details.

```json
{
  "code": "unavailable",
  "message": "overloaded: back off and retry",
  "details": [
    {
      "type": "google.rpc.RetryInfo",
      "value": "CgIIPA",
      "debug": {"retryDelay": "30s"}
    }
  ]
}
```

An `EndStreamMessage` is the final message in streaming response. It conveys
whether or not the RPC succeeded and any trailing metadata. Trailing metadata
is modeled as an object: keys follow **Header-Name** (or, for WebSocket
streaming, any valid HTTP field name; see
[WebSocket-Metadata](#websocket-metadata)), and values are arrays of
UTF-8 strings. Each string is either an **ASCII-Value** or a base64-encoded
binary value. Keys beginning with "connect-" are reserved for use by the
Connect protocol. Semantically, trailing metadata SHOULD be treated as HTTP
headers: keys are case-insensitive, values for the same key can be joined with
commas, and so on. (In practice, Connect implementations typically deserialize
trailing metadata into the same data structure used for HTTP headers.)

```json
{
  "error": {
    "code": "unavailable"
  },
  "metadata": {
    "acme-operation-cost": ["237"]
  }
}
```

Failed RPCs MUST provide an `Error` in the "error" property, and successful
RPCs MUST omit the property. `{"error": null}`, `{"error": {}}`, and
`{"error": {"code": null}}` are invalid. The "metadata" property is OPTIONAL.
After a successful RPC, `EndStreamResponse` can be as simple as `{}`.

## Protocol Buffers {#protobuf}

When used with Protocol Buffer IDL,

* **Procedure-Name** &rarr; ?( \{_proto package name_\} "." ) \{_service name_\} "/" \{_method name_\}
* **Unary-Content-Type** &rarr; "content-type application/" ("proto" / "json")
* **Streaming-Content-Type** &rarr; "content-type application/connect+" ("proto" / "json")
* **WebSocket-Subprotocol** &rarr; "connectrpc.1+" ("proto" / "json")

Choose the "proto" content types and subprotocol for binary serialization and
the "json" types and subprotocol to use the canonical JSON mapping. For
WebSocket streaming, **Body-Message** uses binary frames for "proto" and text
frames for "json".

Protocol Buffers support unary RPCs and all three types of streaming.

[fetch-forbidden-header]: https://fetch.spec.whatwg.org/#forbidden-request-header
[gRPC's HTTP/2 protocol]: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md
[iana-websocket]: https://www.iana.org/assignments/websocket
[RFC 2119]: https://datatracker.ietf.org/doc/html/rfc2119
[RFC 6455]: https://datatracker.ietf.org/doc/html/rfc6455
[Section 4.1 of RFC 6455]: https://datatracker.ietf.org/doc/html/rfc6455#section-4.1
[Section 5.4 of RFC 6455]: https://datatracker.ietf.org/doc/html/rfc6455#section-5.4
[Section 5.5 of RFC 6455]: https://datatracker.ietf.org/doc/html/rfc6455#section-5.5
[Section 5.5.2 of RFC 6455]: https://datatracker.ietf.org/doc/html/rfc6455#section-5.5.2
[Section 7.1.1 of RFC 6455]: https://datatracker.ietf.org/doc/html/rfc6455#section-7.1.1
[Section 7.4.1 of RFC 6455]: https://datatracker.ietf.org/doc/html/rfc6455#section-7.4.1
[Section 8.1 of RFC 6455]: https://datatracker.ietf.org/doc/html/rfc6455#section-8.1
[Section 11.3.4 of RFC 6455]: https://datatracker.ietf.org/doc/html/rfc6455#section-11.3.4
[RFC 7692]: https://datatracker.ietf.org/doc/html/rfc7692
[Section 7.1.1 of RFC 7692]: https://datatracker.ietf.org/doc/html/rfc7692#section-7.1.1
[RFC 8174]: https://datatracker.ietf.org/doc/html/rfc8174
[RFC 8441]: https://datatracker.ietf.org/doc/html/rfc8441
[rfc-http-semantics]: https://www.rfc-editor.org/rfc/rfc9110.html
[Section 5.3 of RFC 9110]: https://www.rfc-editor.org/rfc/rfc9110.html#section-5.3
[Section 5.5 of RFC 9110]: https://www.rfc-editor.org/rfc/rfc9110.html#section-5.5
[Section 5.6.2 of RFC 9110]: https://www.rfc-editor.org/rfc/rfc9110.html#section-5.6.2
[Section 8.3 of RFC 9110]: https://www.rfc-editor.org/rfc/rfc9110.html#section-8.3
[Section 15.5.22 of RFC 9110]: https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.22
[RFC 9220]: https://datatracker.ietf.org/doc/html/rfc9220
[WHATWG WebSockets Standard]: https://websockets.spec.whatwg.org/

---
title: Streaming
---

Connect supports several types of streaming RPCs. Streaming is exciting &mdash;
it's fundamentally different from the web's typical request-response model, and
in the right circumstances it can be very efficient. If you've been writing the
same pagination or polling code for years, streaming may look like the answer
to all your problems.

Temper your enthusiasm. Streaming also comes with many drawbacks:

- It requires excellent HTTP libraries. At the very least, the client and
  server must be able to stream HTTP/1.1 request and response bodies. For
  bidirectional streaming, both parties must support HTTP/2. Long-lived streams
  are much more likely to encounter bugs and edge cases in HTTP/2 flow control.
- It requires excellent proxies. Every proxy between the server and client
  &mdash; including those run by cloud providers &mdash; must support HTTP/2.
- It weakens the protections offered to your unary handlers, since streaming
  typically requires proxies to be configured with much longer timeouts.
- It requires complex tools. Streaming RPC protocols are much more involved
  than unary protocols, so cURL and your browser's network inspector are
  useless.

In general, streaming ties your application more closely to your
networking infrastructure and makes your application inaccessible to
less-sophisticated clients. You can minimize these downsides by keeping
streams short-lived.

Also, if your [http.Server](https://pkg.go.dev/net/http#Server) has the
`ReadTimeout` or `WriteTimeout` field configured, it applies to the entire
operation duration, even for streaming calls. See the [FAQ](/docs/faq/#stream-error)
for more information.

All that said, `connect-go` fully supports all three types of streaming. All
streaming subtypes work with the gRPC, gRPC-Web, and Connect protocols.
Web browsers can't stream a request body, so they make client-streaming and
bidirectional-streaming calls over [WebSockets](#websockets), which the server
has to enable.

## Streaming variants

In _client streaming_, the client sends multiple messages. Once the server
receives all the messages, it responds with a single message. In Protobuf
schemas, client streaming methods look like this:

```protobuf
service GreetService {
  rpc Greet(stream GreetRequest) returns (GreetResponse) {}
}
```

In Go, the generator emits a pair of stream types for each streaming RPC,
named after the service and method: `GreetServiceGreetServerStream` for the
handler and `GreetServiceGreetClientStream` for the client. Each type exposes
only the operations its streaming variant allows. For client streaming, the
handler stream can only receive and the client stream can only send. The
handler receives messages until `io.EOF` signals the end of the client's
stream, then returns its single response:

```go
// Handler
func (s *GreetServer) Greet(
	ctx context.Context,
	stream greetv1connect.GreetServiceGreetServerStream,
) (*greetv1.GreetResponse, error) {
	var names []string
	for {
		req, err := stream.Receive()
		if errors.Is(err, io.EOF) {
			break
		}
		if err != nil {
			return nil, err
		}
		names = append(names, req.Name)
	}
	return &greetv1.GreetResponse{
		Greeting: fmt.Sprintf("Hello, %s!", strings.Join(names, ", ")),
	}, nil
}
```

The client sends its messages, then calls `CloseAndReceive` to close the send
side of the stream and wait for the response:

```go
// Client
stream, err := client.Greet(context.Background())
if err != nil {
	return err
}
for _, name := range []string{"Jane", "Joe"} {
	if err := stream.Send(&greetv1.GreetRequest{Name: name}); err != nil {
		return err
	}
}
res, err := stream.CloseAndReceive()
if err != nil {
	return err
}
fmt.Println(res.Greeting)
```

In _server streaming_, the client sends a single message and the server
responds with multiple messages. In Protobuf schemas, server streaming methods
look like this:

```protobuf
service GreetService {
  rpc Greet(GreetRequest) returns (stream GreetResponse) {}
}
```

In Go, server streaming RPCs use the same generated stream types, exposing
`Send` to the handler and `Receive` to the client. The handler takes the
request message and the stream; returning ends the RPC, with `nil` for
success or an error to send the client:

```go
// Handler
func (s *GreetServer) Greet(
	ctx context.Context,
	req *greetv1.GreetRequest,
	stream greetv1connect.GreetServiceGreetServerStream,
) error {
	for _, prefix := range []string{"Hello", "Bonjour", "Hola"} {
		if err := stream.Send(&greetv1.GreetResponse{
			Greeting: fmt.Sprintf("%s, %s!", prefix, req.Name),
		}); err != nil {
			return err
		}
	}
	return nil
}
```

The client receives messages until `io.EOF` signals the end of the stream. If
the handler returned an error, the final `Receive` returns it instead of
`io.EOF`. `Close` releases the stream's resources; it's idempotent, so defer
it to clean up even if you abandon the stream early:

```go
// Client
stream, err := client.Greet(context.Background(), &greetv1.GreetRequest{Name: "Jane"})
if err != nil {
	return err
}
defer stream.Close()
for {
	res, err := stream.Receive()
	if errors.Is(err, io.EOF) {
		return nil
	}
	if err != nil {
		return err
	}
	fmt.Println(res.Greeting)
}
```

In _bidirectional streaming_ (often called bidi), the client and server may
both send multiple messages. Often, the exchange is structured like a
conversation: the client sends a message, the server responds, the client sends
another message, and so on. Keep in mind that this always requires end-to-end
HTTP/2 support (regardless of RPC protocol)! `net/http` clients and servers
support HTTP/2 by default if you're using TLS, but they need some [special
configuration](/docs/go/deployment/#h2c) to support HTTP/2 without TLS. In Protobuf
schemas, bidi streaming methods look like this:

```protobuf
service GreetService {
  rpc Greet(stream GreetRequest) returns (stream GreetResponse) {}
}
```

In Go, bidi streaming RPCs also use the generated stream types, exposing
`Send` and `Receive` on both sides. This handler responds to each message as
it arrives, and returns once the client's `io.EOF` signals the end of the
conversation:

```go
// Handler
func (s *GreetServer) Greet(
	ctx context.Context,
	stream greetv1connect.GreetServiceGreetServerStream,
) error {
	for {
		req, err := stream.Receive()
		if errors.Is(err, io.EOF) {
			return nil
		}
		if err != nil {
			return err
		}
		if err := stream.Send(&greetv1.GreetResponse{
			Greeting: fmt.Sprintf("Hello, %s!", req.Name),
		}); err != nil {
			return err
		}
	}
}
```

When the client is done sending, `CloseSend` closes the request side of the
stream, and a final `Receive` drains the stream to collect the RPC's status:
`io.EOF` for success, or the handler's error. As with server streams, defer
`Close` to release the stream's resources:

```go
// Client
stream, err := client.Greet(context.Background())
if err != nil {
	return err
}
defer stream.Close()
for _, name := range []string{"Jane", "Joe"} {
	if err := stream.Send(&greetv1.GreetRequest{Name: name}); err != nil {
		return err
	}
	res, err := stream.Receive()
	if err != nil {
		return err
	}
	fmt.Println(res.Greeting)
}
if err := stream.CloseSend(); err != nil {
	return err
}
if _, err := stream.Receive(); !errors.Is(err, io.EOF) {
	return err
}
return nil
```

## HTTP representation

In all three protocols, streaming responses always have an HTTP status of 200
OK. This may seem unusual, but it's unavoidable: the server may encounter an
error after sending a few messages, when the HTTP status has already been sent
to the client. Rather than relying on the HTTP status, streaming handlers
encode any errors in HTTP trailers or at the end of the response body
(depending on the protocol).

The body of streaming requests and responses envelopes your schema-defined
messages with a few bytes of protocol-specific binary framing data. Because of
the interspersed framing data, the payloads are no longer valid Protobuf or
JSON: instead, they use protocol-specific Content-Types like
`application/connect+proto`, `application/grpc+json`, or
`application/grpc-web+proto`.

## Headers and trailers

[As in unary RPC](/docs/go/headers-and-trailers/), headers are plain HTTP headers,
with the same ASCII-only restrictions and binary header support.

Each protocol sends response trailers differently: they may be sent as HTTP
trailers, a block of HTTP-formatted data at the end of the response body, or a
blob of JSON at the end of the body. Regardless of the wire encoding, all three
protocols give trailers the same semantics and restrictions as headers.

Headers and trailers are exposed on streaming RPCs in the same way as unary, via
a `CallInfo` type in context.

## Interceptors

[Interceptors](/docs/go/interceptors/) work the same way for streaming and
unary RPCs: every RPC is wrapped as a stream by a `connect.ClientInterceptor`
or `connect.ServerInterceptor`. Interceptors that need to observe individual
messages can wrap the `connect.ClientStream` or `connect.ServerStream` before
passing it along.

## A complete example

Let's put the pieces together in a complete program, amending the
`GreetService` we defined in [Getting Started](/docs/go/getting-started/) to
make the `Greet` method use client streaming:

```protobuf
syntax = "proto3";

package greet.v1;

import "buf/validate/validate.proto";

message GreetRequest {
  string name = 1 [(buf.validate.field).string = {
    min_len: 1
    max_len: 50
  }];
}

message GreetResponse {
  string greeting = 1;
}

service GreetService {
  rpc Greet(stream GreetRequest) returns (GreetResponse) {}
}
```

After running `buf generate` to update our generated code, we can amend our
handler implementation in `cmd/server/main.go`:

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"io"
	"log"
	"net/http"
	"strings"

	"connectrpc.com/connect/v2"
	"connectrpc.com/connect/v2/connecthttp"
	"connectrpc.com/validate"

	greetv1 "example/gen/greet/v1"
	"example/gen/greet/v1/greetv1connect"
)

type GreetServer struct{}

func (s *GreetServer) Greet(
	ctx context.Context,
	stream greetv1connect.GreetServiceGreetServerStream,
) (*greetv1.GreetResponse, error) {
	callInfo, ok := connect.CallInfoForServerContext(ctx)
	if !ok {
		return nil, connect.NewError(connect.CodeInternal, "no call info in context")
	}
	log.Println("Request headers: ", callInfo.RequestHeader())
	var greeting strings.Builder
	for {
		req, err := stream.Receive()
		if errors.Is(err, io.EOF) {
			break
		}
		if err != nil {
			return nil, err
		}
		g := fmt.Sprintf("Hello, %s!\n", req.Name)
		if _, err := greeting.WriteString(g); err != nil {
			return nil, connect.NewError(connect.CodeInternal, "failed to build greeting").WithCause(err)
		}
	}
	callInfo.ResponseHeader().Set("Greet-Version", "v1")
	res := &greetv1.GreetResponse{
		Greeting: greeting.String(),
	}
	return res, nil
}

func main() {
	greeter := &GreetServer{}
	server := connect.NewServer(
		// Validation via Protovalidate is almost always recommended
		validate.NewServerInterceptor(),
	)
	greetv1connect.RegisterGreetServiceHandler(server, greeter)
	mux := http.NewServeMux()
	connecthttp.Mount(mux, server)
	p := new(http.Protocols)
	p.SetHTTP1(true)
	// Use h2c so we can serve HTTP/2 without TLS.
	p.SetUnencryptedHTTP2(true)
	s := http.Server{
		Addr:      "localhost:8080",
		Handler:   mux,
		Protocols: p,
	}
	s.ListenAndServe()
}
```

Our [simple authentication interceptor](/docs/go/interceptors/) needs no
changes to support the new client streaming RPC. The same interceptors run
for every RPC, and we apply them just as we did before, passing them to
`connect.NewClient` and `connect.NewServer`.

## WebSockets

`connect-go` supports WebSocket streaming, an optional mode of the Connect
protocol that carries each client-streaming or bidirectional-streaming RPC over
its own WebSocket connection. Web browsers can't stream a request body with the
fetch API, so this is how [Connect for Web](/docs/web/streaming/) makes
client-streaming and bidirectional-streaming calls. It also runs bidirectional
streams over HTTP/1.1.

Unary and server-streaming RPCs always use HTTP, where they benefit from HTTP/2
multiplexing and caching. WebSocket support is opt-in on both sides: the server
has to enable it, and clients have to enable it too.

### Enabling WebSockets on a server

Pass `connecthttp.WithWebSocket()` to `connecthttp.Mount`, and list the
request headers your clients send with
`connecthttp.WithWebSocketAllowedHeaders`:

```go
server := connect.NewServer()
greetv1connect.RegisterGreetServiceHandler(server, greeter)
mux := http.NewServeMux()
connecthttp.Mount(mux, server,
	connecthttp.WithWebSocket(),
	connecthttp.WithWebSocketAllowedHeaders("Authorization", "X-Acme-Tenant"),
)
```

Client-streaming and bidirectional-streaming procedures then accept a
WebSocket upgrade on their usual path, alongside the Connect, gRPC, and gRPC-Web
protocols. Clients that don't upgrade are unaffected. A WebSocket call to a
unary or server-streaming procedure fails with code `unimplemented`.

The list of allowed headers is empty by default. If you leave it out, every
WebSocket RPC that sends a request header fails. See
[Request headers](#request-headers).

To enable WebSockets for only some procedures, pass the options through
`connecthttp.WithConditionalOptions`. A handshake for a procedure without
WebSocket support is rejected with HTTP status 400.

The WebSocket handshake uses HTTP/1.1. WebSockets over HTTP/2
([RFC 8441](https://www.rfc-editor.org/rfc/rfc8441)) aren't supported.

### Authentication and HTTP middleware

Browsers can't set headers on a WebSocket handshake, so clients send the
request headers of an RPC in the first message on the WebSocket. HTTP
middleware only sees the handshake, which carries the browser's cookies but not
the RPC's request headers. Authenticate WebSocket RPCs in an
[interceptor](/docs/go/interceptors/) or in the handler.

### Request headers

Since request headers arrive in a message rather than through your proxies,
the server accepts only the names you list, much like `AllowedHeaders` in a
[CORS](/docs/cors/) configuration. If a client sends a header that isn't on
the list, the RPC fails with code `internal`, and the error message names the
header.

- Names are compared ignoring case, and there are no wildcards.
- Reserved names, such as `Cookie`, `Host`, `Origin`, `Content-Type`, and any
  name starting with `Connect-`, `Proxy-`, or `Sec-`, are never accepted, even
  if you list them.
- A listed header replaces the handshake header of the same name.
- The list doesn't apply to the headers of the handshake itself.

Any client can set a header on the list, so don't list a header that a proxy
sets to convey identity, such as the user header of an authenticating proxy.

### Cross-origin handshakes

[CORS](/docs/cors/) doesn't apply to WebSockets, and browsers attach the
user's cookies to the handshake without a preflight. By default, the server
accepts a handshake only if the host in its `Origin` header matches the host of
the request, and rejects other handshakes with HTTP status 403. Handshakes
without an `Origin` header, which don't come from browsers, are always
accepted. On a TLS connection, the `Origin` must also use `https`.

If your web application is served from a different origin, or a proxy in front
of the server rewrites `Host`, list the origins to allow with
`connecthttp.WithWebSocketAllowedOrigins`:

```go
connecthttp.Mount(mux, server,
	connecthttp.WithWebSocket(),
	connecthttp.WithWebSocketAllowedHeaders("Authorization", "X-Acme-Tenant"),
	connecthttp.WithWebSocketAllowedOrigins("https://app.example.com"),
)
```

Each entry is a whole origin, as in CORS, and is compared ignoring case, with
the scheme and port included. There are no wildcards, and `null` is never
accepted. Every origin you allow can open streams with the user's cookies.

### Timeouts and limits

- Clients send their deadline in the `connect-timeout-ms` query parameter of
  the handshake URL, and the server enforces it like any other deadline.
  To bound WebSocket RPCs on the server, set a deadline on the request context
  in HTTP middleware. A deadline set in an interceptor doesn't interrupt a
  blocked `Receive` or `Send`.
- After the upgrade, the server waits up to 10 seconds for the first message.
- `http.Server`'s `ReadTimeout` and `WriteTimeout` stop applying once the
  connection is upgraded, and `http.TimeoutHandler` can't upgrade connections.
- `connecthttp.WithReadMaxBytes` and `connecthttp.WithSendMaxBytes` apply to
  the messages of WebSocket RPCs as well.
- Messages are compressed with the WebSocket `permessage-deflate` extension
  whenever compressors are configured, which is the default. To turn it off,
  pass `connecthttp.WithCompressors()` with no arguments.
- The server sends a ping after 30 seconds without writing, so intermediaries
  don't close idle connections.
- The server only answers pings from the client while the handler is receiving.
  A handler that stops calling `Receive` for longer than the client's idle
  timeout may lose the connection.
- `http.Server.Shutdown` doesn't close or wait for WebSocket connections. See
  the [FAQ](/docs/faq/#should-graceful-shutdown-of-streaming-endpoints-be-manually-handled-in-connect-go)
  for how to handle graceful shutdown of streams.

### Clients

Go clients can use WebSockets too, which is mostly useful for testing a server.
Pass the same option to `connecthttp.NewTransport`:

```go
client := greetv1connect.NewGreetServiceClient(
	connect.NewClient(
		connecthttp.NewTransport(
			http.DefaultClient,
			"http://localhost:8080",
			connecthttp.WithWebSocket(),
		),
	),
)
```

Client-streaming and bidirectional-streaming RPCs on the transport then each
run over their own WebSocket connection, and unary and server-streaming RPCs
keep using HTTP. The option has no effect with `connecthttp.WithGRPC()` or
`connecthttp.WithGRPCWeb()`.

The `Timeout` of an `*http.Client` only bounds the handshake. Use a context
deadline to bound an RPC. The client doesn't follow redirects on the handshake. Other implementations of `connecthttp.HTTPClient`
must return the handshake's `101 Switching Protocols` response unchanged, with
a body that implements `io.ReadWriteCloser`.

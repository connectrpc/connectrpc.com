---
title: Deployment & h2c
---

After building a Connect API, you still need to deploy it to production. This
guide covers how to configure timeouts, message size limits, observability,
HTTP/2 without TLS and CORS.

## Timeouts and connection pools

Connect's HTTP transport, `connecthttp`, stays close to `net/http`, so you
should configure your servers and
clients as you normally would. (If you're not sure what all the different
timeouts mean, [this Cloudflare blog post][cloudflare-timeouts] is a good place
to start.) There are a few RPC-specific nuances, though:

- RPC clients tend to make many requests to relatively few hosts. On your HTTP
  client, you may want to increase `Transport.MaxIdleConnsPerHost`.
- Most RPC servers don't use HTTP redirects, so you may want to configure your
  clients to never follow them:

  ```go
  client := &http.Client{
  	CheckRedirect: func(_ *http.Request, _ []*http.Request) error {
  		return http.ErrUseLastResponse
  	},
  }
  ```

- Connect always sets the `Accept-Encoding` HTTP header, so the client's
  `Transport.DisableCompression` has no effect on Connect RPCs.
- Timeouts for streaming RPCs apply to the whole message exchange. Servers must
  strike a balance between keeping timeouts reasonable for unary RPCs while
  still leaving enough time for streaming RPCs. Clients can use a compromise
  configuration or use separate HTTP clients for streaming and unary calls.

Especially if you're setting long server timeouts to accommodate streaming
RPCs, remember that under the hood `net/http` implements timeouts by calling
`SetDeadline` on a `net.Conn`. We'd really like something like an idle timeout
instead: "if no data is sent or received for N ms, close this connection."
Sadly, this API doesn't exist &mdash; and without it, any read or write can
block until the whole stream times out. This opens all `net/http` servers up to
abuse by clients who open a stream and don't send any data, but the problem is
magnified with long timeouts. You may want to keep timeouts short and avoid
streaming RPCs if your API is exposed to untrusted clients. For more detail,
see [this Go issue][go-deadlines].

Also, if your [http.Server](https://pkg.go.dev/net/http#Server) has the
`ReadTimeout` or `WriteTimeout` field configured, it applies to the entire
operation duration, even for streaming calls. See the [FAQ](/docs/faq/#stream-error)
for more information.

## Message size limits

By default, Connect doesn't limit the size of messages. A client can make your
server buffer an arbitrarily large message in memory. Before exposing a server
to untrusted clients, always set a limit with
[`WithReadMaxBytes`][read-max-bytes]:

```go
connecthttp.Mount(mux, server,
	connecthttp.WithReadMaxBytes(4*1024*1024), // 4 MiB per message
)
```

The limit applies to each message after decompression. Messages over the limit
fail with `CodeResourceExhausted`. The same option works on clients, where it
protects against oversized responses.

Because streaming RPCs exchange many messages, `WithReadMaxBytes` bounds each
message but not the stream as a whole. To also bound the total number of bytes
read from the network, wrap your handlers with
[`http.MaxBytesHandler`][max-bytes-handler]:

```go
var handler http.Handler = mux
handler = http.MaxBytesHandler(handler, 32*1024*1024) // 32 MiB per request
```

## Observability

Check out our [Observability page](/docs/go/observability/).

## HTTP/2 without TLS {#h2c}

In many environments, you'll need to use the HTTP/2 protocol _without_ TLS,
usually called h2c. For example, GCP's Cloud Run service only supports
end-to-end HTTP/2 if your server supports h2c. Similarly, you may want to
interoperate with `grpc-go` servers and clients using h2c (via the `insecure`
package).

You can add h2c support to any `http.Server` and client `http.Transport` using
[`http.Protocols`][http-protocols]. You'll typically do this when creating
your server:

```go
package main

import (
	"net/http"
)

func main() {
	mux := http.NewServeMux()
	// Mount some handlers here.
	p := new(http.Protocols)
	p.SetHTTP1(true)
	p.SetUnencryptedHTTP2(true)
	server := &http.Server{
		Addr:      ":http",
		Handler:   mux,
		Protocols: p,
		// Don't forget timeouts!
	}
}
```

Then configure your clients to use h2c:

```go
package main

import (
	"net/http"
)

func newInsecureClient() *http.Client {
	p := new(http.Protocols)
	p.SetUnencryptedHTTP2(true)
	// This client will not work for HTTP/1-only servers.
	// And if HTTP/1 is enabled, H2C will not be used, as the deprecated
	// `Upgrade: h2c` is not supported.
	return &http.Client{
		Transport: &http.Transport{
			Protocols: p,
		},
		// Don't forget timeouts!
	}
}
```

[cloudflare-timeouts]: https://blog.cloudflare.com/the-complete-guide-to-golang-net-http-timeouts/
[go-deadlines]: https://github.com/golang/go/issues/16100
[http-protocols]: https://pkg.go.dev/net/http#Protocols
[max-bytes-handler]: https://pkg.go.dev/net/http#MaxBytesHandler
[read-max-bytes]: https://pkg.go.dev/connectrpc.com/connect/v2/connecthttp#WithReadMaxBytes

## CORS

Cross-origin resource sharing (CORS) is needed to support web clients
on origins other than the server's own. In Go, servers may configure CORS
by using any popular third-party library or by writing a small `net/http`
middleware to handle `OPTIONS` requests. In either case, the
[`connectrpc.com/cors`](https://github.com/connectrpc/cors-go) package provides
some useful helper functions.

The following example shows how to add CORS support to a Connect handler with
the [`github.com/rs/cors`](https://github.com/rs/cors) package:

```go
import (
	"net/http"

	connectcors "connectrpc.com/cors"
	"github.com/rs/cors"
)

// withCORS adds CORS support to a Connect HTTP handler.
func withCORS(h http.Handler) http.Handler {
	middleware := cors.New(cors.Options{
		AllowedOrigins: []string{"example.com"},
		AllowedMethods: connectcors.AllowedMethods(),
		AllowedHeaders: connectcors.AllowedHeaders(),
		ExposedHeaders: connectcors.ExposedHeaders(),
	})
	return middleware.Handler(h)
}
```

Make sure to include application-specific request headers in the allowed headers,
and response headers in the exposed headers. If your application uses trailers,
they will be sent as header fields with a `Trailer-` prefix for unary Connect
RPCs.

## WebSockets

Web browsers can't stream a request body with the fetch API, so
[Connect for Web](/docs/web/streaming/) makes client-streaming and
bidirectional-streaming calls over a WebSocket, with one connection per RPC.
Servers have to enable this. Pass `connecthttp.WithWebSocket()` to
`connecthttp.Mount`, and list the request headers your clients send with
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

To enable WebSockets for only some procedures, pass the options through
`connecthttp.WithConditionalOptions`. A handshake for a procedure without
WebSocket support is rejected with HTTP status 400.

The WebSocket handshake uses HTTP/1.1. WebSockets over HTTP/2
([RFC 8441](https://www.rfc-editor.org/rfc/rfc8441)) aren't supported.

### Request headers

Browsers can't set headers on a WebSocket handshake, so clients send the
request headers of an RPC in the first message on the WebSocket. The server
accepts only the names you list, much like `AllowedHeaders` in a CORS
configuration. The list is empty by default. If a client sends a header that
isn't on the list, the RPC fails with code `internal`, and the error message
names the header.

- Names are compared ignoring case, and there are no wildcards.
- Reserved names, such as `Cookie`, `Host`, `Origin`, `Content-Type`, and any
  name starting with `Connect-`, `Proxy-`, or `Sec-`, are never accepted, even
  if you list them.
- A listed header replaces the handshake header of the same name.
- The list doesn't apply to the headers of the handshake itself.

Any client can set a header on the list, so don't list a header that a proxy
sets to convey identity, such as the user header of an authenticating proxy.

HTTP middleware only sees the handshake, which carries the browser's cookies
but not the RPC's request headers. Authenticate WebSocket RPCs in an
[interceptor](/docs/go/interceptors/#authentication) or in the handler.

### Cross-origin handshakes

CORS doesn't apply to WebSockets, and browsers attach the user's cookies to
the handshake without a preflight. By default, the server accepts a handshake
only if the host in its `Origin` header matches the host of the request, and
rejects other handshakes with HTTP status 403. Handshakes without an `Origin`
header, which don't come from browsers, are always accepted. On a TLS
connection, the `Origin` must also use `https`.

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

### WebSocket timeouts and limits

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

### WebSocket clients in Go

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
deadline to bound an RPC. Other implementations of `connecthttp.HTTPClient`
must return the handshake's `101 Switching Protocols` response unchanged, with
a body that implements `io.ReadWriteCloser`.

The client doesn't follow redirects on the handshake, and fails the RPC if the
server responds with one.

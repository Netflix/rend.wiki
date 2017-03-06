The server component is the piece that establishes the main REPL for each connection. The interface has only one method:

```go
type Server interface {
	Loop()
}
```

This `Loop` method is expected to be able to handle a connection from the data contained in the implementation. It is expected to service the connection for the life of the connection. In other words, it's likely to have a common structure:

```
10 parse
20 process
30 GOTO 10
```

The constructor function shows some of the pieces that a server is expected to make use of:

```go
type ServerConst func(conns []io.Closer, rp common.RequestParser, o orcas.Orca) Server
```

The conns are the external connection and backend connection(s) that will need to be closed if the server is closed. Typically this happens when a client disconnects and the read for the next request fails.

Rend, as it stands today (March 2017), has only one listen / accept loop implementation which is not pluggable. It's a basic accept loop that pulls off new connections and spins off an intermediate goroutine which then spins off a server instance constructed from the given `ServerConst`. This intermediate goroutine does protocol disambiguation, which is one of the quirks of the Memcached protocol. It must check the first byte to be received over the connection in order to determine if the connection is using the text or the binary protocol. In the future it may be possible to provide custom code to disambiguate in order to support additional protocols, but that is not available yet. The intermediate goroutine is needed in order to prevent a single connection that never sends a request from blocking the accept loop.

[[images/rend_server_accept_and_protocol_disambiguation.png|alt=Rend server accept loop and protocol disambiguation]]


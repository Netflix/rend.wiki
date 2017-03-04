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
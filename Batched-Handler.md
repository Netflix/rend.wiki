Overview
------------
This image shows the basic structure of the handler. It's a common design pattern with requests coming in the front, some kind of relay (realized or just logical), and then a pool of connections servicing the requests coming in the front end.

[[images/rend_batch_handler_high_level.png|alt=Batch handler overview]]

Relay detail
------------
The relay selects a backend connection randomly for each incoming request.

[[images/rend_batch_handler_relay.png|alt=Relay detail]]

Pooled connection detail
------------
Each pooled connection is actually a connection to the external store (Memcached) and two goroutines, one for batching up requests and writing and the other for reading the responses off the connection, matching them with the response channels, and sending off those responses. This also handles the cases like multi-gets where there may be multiple responses going to the same response channel.

[[images/rend_batch_handler_pooled_connection.png|alt=Batch handler pooled connection detail]]


### Wrapper for RESTful services
 * Providing authentication and asynchronous communication
 * Stateless RESTful interface with callbacks
 * Communicating with command line tools
 * Based on thin and nginx as a load balancer?

### Communication with Hets
 * Also stateless via wrapper
 * Hets can store a session on disk and resume it later
 * Wrapper or load balancer can select suitable server that has saved session, based on ontology IRI
 * Wrapper communications with Hets via REST, command line shell or RPC interface?

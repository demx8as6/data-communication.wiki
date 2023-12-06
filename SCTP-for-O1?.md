# Shall SCTP used for O1?

SCTP would be a good choice for harmonize control and management interfaces in the O-RAN-Alliance.
NETCONF defines operations which are useful for network management, meeting the operator requirements as defined in 
[RFC 3535](https://tools.ietf.org/html/rfc3535)  Overview of the 2002 IAB Network Management Workshop (see chapter 3 – Requirements by Network Operators).

| Operation        | Description                                                         |
|------------------|---------------------------------------------------------------------|
| `<hello>`        | Initiates a NETCONF session between the client and server, including sending supported YANG modules to the client (model-driven).           |
| `<rpc>`          | The fundamental operation for invoking procedures on the server.    |
| `<get>`          | Retrieves configuration or state data from the NETCONF server.      |
| `<get-config>`   | Retrieves a specific configuration data store from the server.      |
| `<edit-config>`  | Modifies the configuration data on the NETCONF server.              |
| `<copy-config>`  | Replaces the entire configuration of a data store with another.     |
| `<delete-config>`| Deletes an entire configuration data store.                         |
| `<lock>`         | Locks a configuration data store to prevent modifications.          |
| `<unlock>`       | Releases a lock on a configuration data store.                      |
| `<close-session>`| Gracefully terminates a NETCONF session between client and server.  |

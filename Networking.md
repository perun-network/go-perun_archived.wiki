In go-perun, certain specifics of the networking stack are configurable via dependency injection.
The API user needs to provide implementations for the following interfaces:
* [Listener](https://pkg.go.dev/perun.network/go-perun/peer?tab=doc#Listener),
* [Dialer](https://pkg.go.dev/perun.network/go-perun/peer?tab=doc#Dialer), and
* [Connection](https://pkg.go.dev/perun.network/go-perun/peer?tab=doc#Conn).

Closely modeled after Go's [net.Listener](https://pkg.go.dev/net?tab=doc#Listener), the Listener accepts connections (which fulfill the peer.Conn interface).
The Dialer interface is different from Go's Dialer, because it accepts Perun IDs instead of network addresses.
The dialer does not have to authenticate dialed connections, this is handled uniformly by the go-perun client for all connections.
The Listener and Dialer implementation must be compatible to function together.
The connection interface is simple, and can be directly converted from Go's [net.Conn](https://pkg.go.dev/net?tab=doc#Conn) via [NewIoConn](https://pkg.go.dev/perun.network/go-perun/peer?tab=doc#NewIoConn).

## Installing the Dialer and Listener
The Dialer is installed when creating the perun client via [client.New()](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#New).
This uses the supplied dialer for all connection requests this client makes.
An arbitrary number of Listeners can be installed via [Client.Listen()](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#Client.Listen), although one should usually be enough.
The connection interface is implicitly installed through the dialer and listener.

## Communicating
The perun SDK is easy to use, and no communication has to be done manually.
All communication is done indirectly through either the client (via [ProposeChannel](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#Client.ProposeChannel)), or through a [Channel](https://pkg.go.dev/perun.network/go-perun/client?tab=doc#Channel)'s methods (mainly Update()).
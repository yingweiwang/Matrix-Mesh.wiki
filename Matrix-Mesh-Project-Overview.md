Matrix-Mesh generally follows the specification of Matrix protocol with some extra features. 

Matrix-Mesh clients should be able to connect to each other in the P2P mode when their homeserver is not available.

A Matrix-Mesh server should be similar to a Matrix homeserver. 

A Matrix-Mesh client should contain two components: the UI and the dew server. 

All the features and mechanisms of a Matrix client should be placed into the UI portion or the dew server portion: 
UI provides all the functions of the instant messenger and takes care of message encryption and privacy; 

The dew server takes care of the server connection, P2P connections, auxiliary link connections, DHT maintenance, and so on. 

Tox requires that both parties of the chat need to be online for the message to be sent and received. This feature is not acceptable in Matrix-Mesh. In a disastrous condition, major data links could be broken and auxiliary links could be limited, but we still hope messages can be transmitted to other Matrix-Mesh clients nearby so that these messages could have chances to reach their destination with some delay. 

To achieve this goal, some Matrix-Mesh clients, neither the sender nor the receiver, may need to take the responsibilities to relay these messages. 

In normal conditions each Matrix-Mesh client works in the client-server mode; the client only connects to the server instead of other clients. It is not necessary for each client to keep connections with other clients. 

When the server suddenly becomes unavailable, each Matrix-Mesh client needs to have some information about the clients they are related to so that it can connect to them through P2P connections. 

How can each client keep up with the dynamic environment so that it can connect to other related clients when necessary? In this regard, the client-server architecture could provide some assistance. We might need to modify the Matrix protocol regarding to the communication between a client and the homeserver so that the server sends to a client some minimal information about this client's related clients. The client-server architecture provides support to the establishment of P2P connections among clients. This mechanism reflects the architectural integration between client-server and P2P. 

A reference Matrix-Mesh server and a reference Matrix-Mesh client should be created. The reference server and reference client will be used as Proof of Concept (PoC) and the basis of further development. 

The protocol specification, the source code of the reference server and reference client will also be provided to public as an open source project. 

We welcome anyone who is interested in the development of the Matrix-Mesh project to contact us to join the project.

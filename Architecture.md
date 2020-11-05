The architecture of Matrix-Mesh is demonstrated in the following:


[Matraix-Mesh Arcitecture](https://1drv.ms/u/s!AmlJAOIukXppgq1mbAkr2Xw52Nfo9g)

The client-server architecture is a very efficient architecture where servers provide resources and services such as accounts/groups management, message relaying, and mutual isolation, so that clients can be relatively simple. 

The biggest problem for the client-server architecture is that the server is the single point of failure. Once the server is down or unavailable, the system cannot work at all.

P2P does not rely on a server or any single point of failure, but each client may have to take a relatively heavier duty in terms of maintaining communications. 

Thus, we propose to combine client-server and P2P using the cloud-dew architecture. The messaging system works in the mode of client-server in normal conditions. When the server is not available during a disaster or similar conditions, the clients will automatically connect to each other and the system will work in the mode of P2P.

For this purpose, we would like to introduce a server in the messenger client. In dew computing, this server is called a dew server. In the context of Matrix-Mesh, we may call it a communication server or a mini router. Comparing with the main server in the messaging system, a dew server only provides limited services, and it is easier to disappear, as the name suggests.

The whole messaging system works in the client-server mode if clients can connect to the server. The dashed line shows that clients connect to each other only when the server is not available. 

Each client consists of two components: the UI (user interface) and the dew server. This architecture was inspired by the cloud-dew architecture. 
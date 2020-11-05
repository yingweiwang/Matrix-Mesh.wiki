[[Architecture|Architecture]]

Matrix-Mesh is an open instant messaging protocol. It is designed to be able to provide some vital communication ability in a disastrous environment.

In a disastrous environment, network connections may be unavailable or limited. Network connections can be described as in the following different levels:

Level 1: The Internet works well.
 
Level 2: The messaging server is not available, but the Internet is still available.

Level 3: The Internet is not available, but Local Area Network (LAN) connections, such as Ethernet and WiFi, are still available.

Level 4: The Internet and LAN connections are not available, but battery-operated mobile devices are still able to provide Personal Area Network (PAN) connections, such as Bluetooth, or Near-Field Communication (NFC) connections.

The goals of Matrix-Mesh is the following：

In Level 1, Matrix-Mesh works in the client-server mode.

In Level 2, Matrix-Mesh works in the P2P mode.

In Level 3, Matrix-Mesh nodes are able to transmit information to near-by messenger nodes.

In Level 4, Matrix-Mesh nodes are still able to transmit information through Bluetooth links or NFC links.

Matrix-Mesh is not designed completely from scratch. Instead, it is designed on top of existing open instant messaging protocols , such as Matrix and Tox, and to make full use of the features and mechanisms of these existing protocols. 

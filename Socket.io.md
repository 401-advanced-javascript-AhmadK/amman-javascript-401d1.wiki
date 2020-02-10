Web Sockets, is a communication protocol which provides dual directional communication between the client and the server using TCP connection. web socket are open all the time, they are persistent and don't stop unless the user kills the request, so it allows for real-time data transfer. 

Socket.io, is a library which enables real-time and full duplex communication between the client and the web servers. the interface is provided by webSockets. it is divided into two parts, that provides additional functionality like, broadcasting , and name-spacing.in client side, it is the library that runs inside the browser, in the server Side it is the library foe Nodejs.

Connections, when it comes to TCP it is a keep-alive connection, in Socket.io the connection is through HTTP, with a "kept alive" connection, because of the internal use of WebSocket protocol. 

Messaging, by standard emit() and on(), node events. event-driven node apps, are in memory, all parts can emit and hear events. the idea of Socket.io is to share events between 'disconnected' participants, through a mediator (server).     
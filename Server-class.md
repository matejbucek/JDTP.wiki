# Server class

This class creates ServerSocket and handles connections with Handler class.

Parameter is port, which ServerSocket will listen on.

`Server server = new Server(8080);`

Methods:

* Start - Tells server to start listening on given port.

`server.start();`

* Close - Close server.

`server.close();`

* Add EndPoint - Parameter is class, which implements ServerEndPoint Class.

`server.addEndPoint(ServerEndPoint);`

* Set EndPoints - Parameter is ArrayList<ServerEndPoint> filled with your ServerEndPoints.

`server.setEndPoints(ServerEndPoint);`
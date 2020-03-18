# Client class

This class handles connection to your JDTP Server.

Needs 3 parameters:

1. String IP Address
1. int Port
1. String EndPoint

`Client client = new Client("localhost", 8080, "/");`

Methods:

* Connect - Starts connection to server.

`client.connect();`

* Close - Closes the connection.

`client.close();`

* Set ClientEndPoint - Set the client EndPoint.

`client.setEndPoint(ClientEndPoint);`

* Send String - Sends string to server.

`client.sendString("Message");`

* Send Bytes - Sends bytes to server.

`client.sendBytes(byte[]);`

* Send Object - Sends your object to the server. (Works just with classes, which implements Serializable class)

`client.sendObject(Object);`
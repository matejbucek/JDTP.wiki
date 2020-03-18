# ServerEndPoint interface

This is a Server EndPoint interface. You will receive all data and info there.

Don't forget to add EndPoint annotation with address of your EndPoint.

Example:

```
@EndPoint(src="/")

public class ServerEP implements ServerEndPoint{

	public void onOpen(ServerClient client) {
		System.out.println("Server: open");
		try {
			client.sendString("Hello");
		} catch (IOException e) {
			e.printStackTrace();
		}
	}

	public void onMessage(ServerClient client, Message message) {
		System.out.println("Client: " + message.getString());
	}

	public void onError(ServerClient client, Error error) {
		System.out.println("Error");
	}

	public void onClose(ServerClient client) {
		System.out.println("Client close");
	}
}
```
The Event Driven Architecture is based on using a **Message Queue** for all communications. Relying on a **Publish/Subscribe** interaction pattern, instead of using a **Remote Procedure Call** mechanism. This are their advantages:
* As every node depends only on the Message Queue, this architecture adds support for having some nodes **down** for a certain period of time. Once they are back up, the can consume the messages buffered in the queue.
* Apart from that, as there is no direct connection between the nodes, all of them can be **scaled up**.

To add support for a **Request/Reply** interaction, the client side of a communication has to keep track of the **callback ID**, so that it can match up later on the **reply** with the **callback** of the corresponding **request**.

![Request/Reply pattern keeping track of callback IDs](https://github.com/alvalea/wapp/blob/master/wiki/Slide1.PNG)

![Nginx Reverse Proxy for WebSockets](https://github.com/alvalea/wapp/blob/master/wiki/Slide2.PNG)
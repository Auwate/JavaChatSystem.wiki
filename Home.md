Welcome to the JavaChatSystem wiki!


This software reviews and implements many of the concepts from concurrency, IO streams, and a slight amount of design architecture. Explaining the inner workings (as of 7/18/2023), the software contains a LocalNetwork package, that includes the Server and Client packages. The Server is run first and connects to the various clients that try to connect, funneling them into a chat system. The user is asked for their username, which is used every time they message.

Server: The Server class runs the connection hub that Clients connect to. To accomplish this, the Server uses a ServerSocket field that accepts connections from clients trying to connect.

Client: The Client class is how users connect to the server, reading and writing messages through their console. The way the user connects to the Server is through their Socket object, which directly connects to the Server's ServerSocket object. On start, the user is asked for their username, and has their own BufferedReader, BufferedWriter, and Socket object on creation.

ClientHandler: The ClientHandler class is how the Server keeps all the users connected to each other. Specifically, when a user messages, it needs to be sent to every other user present in a quick fashion. Thus, the ClientHandler accomplishes this by holding every client within an ArrayList and sends each the message with the user's username.

**Please note that the software currently only works in-network.**
## Overview

This fork of Frictional Games' Amnesia: The Dark Descent makes a couple of major modifications:

- Implements a TCP Socket Server for two-way communication with external applications
- Implements a custom communication protocol to be used with the server allowing external applications to control and communicate with the game
- Modifies and adds a number of script functions available to the scripting language

## FAQ

### Are the examples of how to write a client?

_There are no example projects just yet. But if you write one, we can link to it. =)_

---

### Can I use another programming language to communicate with the game? Do I have to use C#?

You can use any programming language that supports communication over TCP Sockets.

Here are libraries you can use in some of the most common programming languages:

#### 🦀 Rust

- **Standard Library (`std::net`)**
  - [TcpStream](https://doc.rust-lang.org/std/net/struct.TcpStream.html): Represents a TCP stream between a local and a remote socket.
  - [TcpListener](https://doc.rust-lang.org/std/net/struct.TcpListener.html): A TCP socket server, listening for incoming connections.

- **Asynchronous Networking (Tokio)**
  - [TcpSocket (Tokio)](https://docs.rs/tokio/latest/tokio/net/struct.TcpSocket.html): Configurable async TCP sockets with Tokio.

#### 🐍 Python

- **Standard Library**
  - [socket — Low-level networking interface](https://docs.python.org/3/library/socket.html)

- **Tutorial**
  - [Socket Programming in Python (GeeksforGeeks)](https://www.geeksforgeeks.org/socket-programming-python/)

#### 🟨 JavaScript (Node.js)

- **Official Docs**
  - [Node.js `net` Module](https://nodejs.org/api/net.html): TCP server/client creation with event-based API.

- **Example**
  - [TCP Socket Server and Client in Node.js](https://weblianz.com/blog/how-to-create-tcp-socket-server-and-client-in-nodejs)

#### ☕ Java

- **Official Tutorial**
  - [All About Sockets (Oracle)](https://docs.oracle.com/javase/tutorial/networking/sockets/index.html)

- **Community Guide**
  - [A Guide to Java Sockets (Baeldung)](https://www.baeldung.com/a-guide-to-java-sockets)

#### 💠 C# (.NET)

- **API Reference**
  - [TcpClient (System.Net.Sockets)](https://learn.microsoft.com/en-us/dotnet/api/system.net.sockets.tcpclient)

- **How-To**
  - [Using TcpClient and TcpListener](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/sockets/tcp-classes)

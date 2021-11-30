[中文](Home)

### Official Website
<https://mydog.wiki/#/en/>

### About
* Welcome to mydog.
* Mydog adopts a full topology structure, only need to add configuration for horizontal expansion.
* Mydog cross-server code calls are the same as local calls, which is very convenient for logic development.
* mydog is simple and powerful.

### Master Server
The master server (ie `master.ts`) reads the configuration file, starts the configured server cluster, and manages all servers. After the logical server is started, it registers with the master and recognizes other logical servers through the master.

### Logic Server
The logical server (namely `servers.ts`) is a server cluster where developers write code. The frontend (clientPort must be provided at the same time) parameter indicates that the server is connectable by the client, that is, the frontend server, commonly known as the gateway. The server without this parameter is the backend server, which handles game logic (such as scene services) and does not allow clients to connect.

### Project Directory Structure
![directory structure](images/struct.png)
*  The basic configuration file is in the `config/sys` directory. `master.ts` is the master server port configuration, `servers.ts` is the developer-defined server configuration, and `route.ts` is the communication message list.
```
{ "id": "connector-", "idStart": 1, "host": "127.0.0.1", "port": [7010, 7012] }
```
The servers.ts can be configured as above and will be parsed as the following configuration (depending on the port parameter, id starts correspondingly increasing from idStart)
```
{ "id": "connector-1", "idStart": 1, "host": "127.0.0.1", "port": 7010 },
{ "id": "connector-2", "idStart": 1, "host": "127.0.0.1", "port": 7011 },
{ "id": "connector-3", "idStart": 1, "host": "127.0.0.1", "port": 7012 },
```

*  The `servers` directory is the entry for communication messages. For example, chat represents a chat server, client messages are received under the `handler` directory, and rpc call messages between servers are received under the `remote` directory. The client sends a `chat.main.chat` message, and the server will receive the message at the chat method in the main.ts file in the chat/handler directory. Developers call `app.rpc("chat-server-1").chat.main.offline()`, and they will receive the message in the offline method in the main.ts file in the chat/remote directory. **Note: If a callback is passed in the rpc call, the receiver must call the callback, otherwise it will trigger a timeout. The internal transmission is all JSON encoding, but after the rpc call and callback remove the last function parameter, if the last parameter is Buffer, the Buffer will be transmitted directly without encoding**

* `app.ts` is the program entry file

* Actively send messages: 1. The frontend server uses `app.sendMsgByUid()`, `app.sendAll()`. 2. The backend server uses `app.sendMsgByUidSid()`, `app.sendMsgByGroup()`.

### Optional  Configuration
* The client connects directly to the socket
```
app.setConfig("connector", { "connector": connector.Tcp, "heartbeat": 6, "maxConnectionNum": 2000, "maxLen": 10 * 1024 * 1024, "clientOnCb": clientOnCb, "clientOffCb": clientOffCb })
```
This configuration is for clientPort. The connector is the socket type directly connected to the client (ws and tcp are provided inside the framework, and the default is tcp. Developers can replace it with their own socket. When ws, if you want ssl certificate, the ssl, cert and key parameters must be passed in). Heartbeat is the heartbeat interval. maxConnectionNum is the maximum number of connections. maxLen is the maximum length of a single message packet. clientOnCb is the client connection notification, and clientOffCb is the client leaving notification.

* Server rpc call
```
app.setConfig("rpc", { "timeout": 5, "maxLen": 10 * 1024 * 1024, "interval": 20, "noRpcMatrix": { "gate": ["connector"] } })
```
This configuration is for port. timeout is the rpc timeout period. maxLen is the maximum length of a single message packet. interval is the message sending frequency (in milliseconds). If it is higher than 10, it will be enabled. By default, it will be sent immediately if it is not enabled (configurable for the server type). noRpcMatrix is a matrix in which no socket connection is established between servers. The above configuration means that there is no socket connection between the gate type and connector type servers, that is, no communication is possible.

* encode decode
```
app.setConfig("encodeDecode", { "protoDecode": protoDecode, "protoEncode": protoEncode, "msgDecode": msgDecode, "msgEncode": msgEncode })。
```
This configuration is the communication protocol and codec protocol between the server and the client. After the client's single message packet arrives, it will call the protoDecode function. This function returns two parameters cmdId (integer type) and msg (Buffer type), where cmdId is the message sequence number (that is, the array subscript in route.ts), if If this message is for the frontend server, call msgDecode and execute the corresponding message interface. If the message is for the backend server, copy the session and encode it and forward it to the corresponding backend server, call msgDecode when it arrives, and execute the corresponding message interface. When the server sends a message to the client, it will call the protoEncode function for encoding.

### Routing
* When the frontend server forwards client messages to the backend server,  a routing function must be provided to determine which server to route to. as follows:
```
app.route("chat", function (session: Session) {
    return session.get("chatServerId");
});
```
* Developer rpc call.
```
// callback form
this.app.rpc("connector-server-1").connector.main.test(msg, (err:rpcErr, res) => {

});

// await form
let res = await this.app.rpcAwait("connector-server-1").connector.main.test(msg);
```
"connector-server-1" is the id of the server that receives the message. When it is "*", it is sent to all connector servers(**Note: The receiver cannot return data at this time**). rpc calls have complete code hints, which is very convenient, as shown in the following figure:
![rpc call](images/rpcshow.png)

### Session Class
There are two important fields in the session, uid and sid, sid is the name of the frontend server, and uid is the unique identifier bound to the socket connection. The server pushes messages according to these two fields. The bind method is called in the frontend server to bind a unique uid, and custom information can be stored in the session through the `set()` and `get()` methods. The session in the backend server is a copy of the frontend session every time the frontend server forwards a message. After custom storage on the backend, the `apply()` method must be called to transferred to the frontend server, or rpc to the frontend server to call` app.getSession()` method, then modify. **Note: Session will trigger the internal conversion of session to Buffer when calling set. If you get a certain value and do not reset after modification, this modification cannot be reflected in the backend server. **

### Data Flow Diagram
![data flow](images/dataflow.png)
* In the figure, there are a master management server, several backend servers, several frontend servers (ie gateways), and several clients. (Note: There is a socket connection between every two server groups, not shown in the figure)
* The client sends a message to the server: After **①**, it reaches the frontend server, calls the `protoDecode` function, and after the message filter `cmdFilter`, if the message is to this server, it calls `msgDecode` and executes the corresponding Message interface. If the message is to the backend server, copy `sessionBuff` and encode it together, and after **②**, call `msgDecode` after reaching the corresponding backend server, and execute the corresponding message interface.
* The frontend server sends a message to the client: After calling the `protoEncode` function for encoding, it passes through **③** to reach the client.
* The backend server sends a message to the client: After calling the `protoEncode` function encoding, adding the uid array information, after **④**, the uid array information is parsed after reaching the frontend server corresponding to sid, and the message is sent to the corresponding client. That is, after **⑤**, to the corresponding client.
* Between servers, the developer rpc calls: **⑥**. The message encoding of the rpc call is `json`, `and when the last one is Buffer, the Buffer does not need to be encoded and forwarded directly`.


### Mydog Command Line
1. `mydog init`  Initialize the project
2. `mydog start`  Start the server
3. `mydog list`  Server monitoring
4. `mydog stop`  Shut down the server
5. `mydog remove`  Shut down some servers
6. `mydog removeT`  Shut down some server types
7. `mydog cmd`  Generate the corresponding message number file according to route.ts

* `mydog start`
```
mydog start -d -e env [id1 id2 ...]
```
Execute this command in the project `dist` directory. -d means running in the background, -e env is the setting environment, that is, the corresponding configuration in server.ts is selected. id1 id2 means the id of the server to be started. If it is not passed, all will be started.

* `mydog list`
```
mydog list -h host -p port -t cliToken -i 5
```
mydog monitoring console. -h is the master server host, -p is the master server port number, -t is the key, and -i is the monitoring data interval. Developers can customize the data as follows
```
app.setConfig("mydogList", () => {
    return [{ "title": "cpu(%)", "value": getCpuUsage() }];
});
```
![mydog list](images/mydoglist.png)

* `mydog stop`
```
mydog stop
```
Shut down all servers.

* `mydog remove`
```
mydog remove id1 [id2 ...]
```
Shut down id1 and id2 servers

* `mydog removeT`
```
mydog removeT serverType1 [serverType2 ...]
```
Shut down servers of serverType1 and serverType2

* `mydog cmd`  

Executing this command in the project `src` directory will generate a corresponding message file based on the `config/sys/route.ts` file:
1. `config/cmd.ts`Server usage. When the server actively sends a message to the client, it uses the message number in this file.
2. `config/CmdClient.cs`Client `unity` use.
3. `config/cmdClient.ts`Client `cocos creator` use.
4. If you need other languages, please write your own code generation.

### Others
1. QQ Group：875459630
2. [mydog source video explanation](https://www.bilibili.com/video/BV1Zp4y1W7n5/)  
3. [Chat project source code](https://github.com/ahuangege/demo-chat)  ---  [Online experience](https://mydog.wiki/games/chat/) --- [Video explanation](https://www.bilibili.com/video/BV1Jr4y1K7KR/)  
4. [Doudizhu project source code](https://github.com/ahuangege/doudizhu)


### Project Directory Structure
![image](../images/struct.png)
* Take chat demo as an example
* The basic configuration file is in the `config/sys` directory. `master.ts` is the master server port configuration, `servers.ts` is the developer-defined server configuration, and `route.ts` is the communication message list. To add a server, you only need to add the corresponding configuration in `servers.ts`, and all communication messages must be in `route.ts`.
* The `servers` directory is the entry for communication messages. For example, chat represents a chat type server. Client messages are received under the `handler` directory, and rpc call messages between servers are received under the `remote` directory. The client sends a `chat.main.chat` message, the server will receive the message at the `chat` method in the `servers/chat/handler/main.ts` file, and call `next()` after receiving the message, data can be sent to the client. Developers call `app.rpc("chat-server-1").chat.main.offline()`, they will receive it in the `offline` method in the `servers/chat/remote/main.ts` file.
* `app.ts` is the program entry file
* Actively send messages:
  1. The frontend server uses `app.sendMsgByUid()`, `app.sendAll()`.
  2. The backend server uses `app.sendMsgByUidSid()`, `app.sendMsgByGroup()`.





### Master Server
The master server (ie `master.ts`) reads the configuration file, starts the configured server cluster, and manages all servers. After the logical server is started, it registers with the master, recognizes other logical servers and establishes a socket connection for communication.
``` js
{
    "development": {
        "id": "master-server-1", "host": "127.0.0.1", "port": 3005
    },
    "production": {
        "id": "master-server-1", "host": "127.0.0.1", "port": 3005
    }
}
```




### Logic Server
The logical server (ie `servers.ts`) is a server cluster where developers write code. The `frontend` (`clientPort` must be provided at the same time) parameter indicates that the server is client-connectable, that is, the frontend server. The server without this parameter is the backend server, and client connections are not allowed.
``` js
{
    "development": {
        "connector": [
            { "id": "connector-server-1", "host": "127.0.0.1", "port": 4021, "frontend": true, "clientPort": 4001, },
        ],
    },
    "production": {
        "connector": [
            { "id": "connector-server-1", "host": "127.0.0.1", "port": 4021, "frontend": true, "clientPort": 4001, },
        ],
    }
}
```
If there are too many server processes, then:  
``` js
{
    "development": {
        "connector": [
            { "id": "connector-server-1", "host": "127.0.0.1", "port": 4021 },
            { "id": "connector-server-2", "host": "127.0.0.1", "port": 4022 },
            { "id": "connector-server-3", "host": "127.0.0.1", "port": 4023 },
        ],
    }
}
```
Can be abbreviated as:
``` js
{
    "development": {
        "connector": [
            { "id": "connector-server-", "idStart": 1, "host": "127.0.0.1", "port": [4021, 4023] },
        ],
    }
}
```
According to the `port` parameter analysis




### Routing
* When the client sends a message to the `backend server`, it needs to provide a routing function to determine which server the message is sent to. as follows:
```js
app.route("chat", function (session: Session) {
    return session.get("chatServerId");
});
```  

### Rpc Call
##### 一、callback form <!-- {docsify-ignore} -->  
```js
this.app.rpc("connector-server-1").connector.main.test(msg, (err:rpcErr, res) => {

});
```
Notice:  
1. The message encoded by rpc is json. But when the last parameter is Buffer, the Buffer does not need to be encoded and forwarded directly, and the same is true for callbacks.
2. If a callback function is passed in, the message receiver needs to call the callback, otherwise it will trigger a timeout, and the type of the first parameter of the callback function must be `rpcErr`  
``` js  
const enum rpcErr {
    /**
     * no error
     */
    ok = 0,
    /**
     * no target server
     */
    noServer = 1,
    /**
     * rpc timeout
     */
    timeout = 2
}
```

##### 二、await form  <!-- {docsify-ignore} -->  
```js
let res = await this.app.rpcAwait("connector-server-1").connector.main.test(msg);
```
Notice:  
1. The message code called by rpcAwait is json. But when the last parameter of the caller is Buffer, the Buffer does not need to be encoded and forwarded directly. When the callee returns data, if the type is Buffer, or the type is an array and the last element is Buffer, the Buffer does not need to be encoded.
2. rpcAwait is called. If there is an internal error (no target server or timeout), the returned data is `undefined`.

##### 三、others   <!-- {docsify-ignore} -->   
1. `connector-server-1` is the id of the server that receives the message. When it is `*`, it is sent to all connector servers (`Note: no data will be returned at this time`).  
2. There is a complete code prompt for rpc call, just fill in the declaration file, you can refer to the project code, as follows:   

```js
    declare global {
        interface Rpc {
            connector: {
                main: Remote,
            }
        }
    }

    export default class Remote {
        constructor(app: Application) {
        }
        test(msg: string) {
            console.log("rpcMsg", msg);
        }
    }

```

`connector` in `Rpc` indicates the server type, `main` indicates the file name, and `Remote` indicates the `default` class exported from the main file.      
  



### Session Class  

The session is bound to the client socket. There are two important fields in the session, `uid` and `sid`, sid is the name of the frontend server, and uid is the unique identifier of the socket connection binding (`session.bind() method is called in the frontend server to bind a unique uid`). When the server actively sends a message to the client, it locates the client based on these two fields. Customized information can be stored in the session through the `set()` and `get()` methods. The session in the backend server is a copy of the frontend session every time the frontend server forwards a message (`so it is not recommended to store too much information in the session`). After the backend custom storage, the `apply()` method must be called to transfer to the frontend server, or rpc to the frontend server to call the `app.getSession()` method to get the `session`, and then modify. `Note: When session calls set, it will trigger the internal conversion of session to Buffer. If you get a value and modify it without re-set, this modification will not be reflected in the backend server`  


# Optional

### rpc configuration
`app.setConfig(key: "rpc", value: I_rpcConfig);`

``` js
interface I_rpcConfig {
    /**
     * timeout (seconds, use more than 5, default 10)
     */
    "timeout"?: number,
    /**
     * maximum message packet length (default 10 MB)
     */
    "maxLen"?: number,
    /**
     * message sending frequency (ms, more than 10 is enabled, the default is to send immediately)
     */
    "interval"?: number | { "default": number, [serverType: string]: number }
    /**
     * whether to enable Nagle algorithm (not enabled by default)
     */
    "noDelay"?: boolean,
    /**
     * heartbeat (seconds, use more than 5, default 60)
     */
    "heartbeat"?: number,
    /**
     * reconnection interval (seconds, default 2)
     */
    "reconnectDelay"?: number,
    /**
     * matrix without socket connection
     */
    "noRpcMatrix"?: { [serverType: string]: string[] }
    /**
     * Rpc message cache count. The default is 5000.
     */
    "rpcMsgCacheCount"?: number,
    /**
     * message cache max length when interval is on. The default is +Infinity.
     */
    "intervalCacheLen"?: number,
    /**
     * When an rpc call fails, the stack is logged (note: performance is affected, it is recommended that development mode be on and production environment be off). Off by default.
     */
    "errStack"?: boolean,
}
```

* `timeout` is the timeout period when rpc is called.
* `interval` is the frequency of sending socket messages between servers, which can be configured for the server type.
* `noRpcMatrix` a socket connection will be established between every two servers by default. When there is no need to communicate between the two server types, this configuration can prevent the connection from being established.







### connector configuration
`app.setConfig(key: "connector", value: I_connectorConfig);`

``` js
interface I_connectorConfig {
    /**
     * custom connector class (default tcp)
     */
    "connector"?: I_connectorConstructor,
    /**
     * heartbeat (seconds, default none)
     */
    "heartbeat"?: number,
    /**
     * maximum number of connections (no upper limit by default)
     */
    "maxConnectionNum"?: number,
    /**
     * maximum message packet length (default 10 MB)
     */
    "maxLen"?: number
    /**
     * whether to enable Nagle algorithm (not enabled by default)
     */
    "noDelay"?: boolean,
    /**
     * message sending frequency (ms, more than 10 is enabled, the default is to send immediately)
     */
    "interval"?: number,
    /**
     * client connection notification
     */
    "clientOnCb"?: (session: Session) => void,
    /**
     * client leaving notification
     */
    "clientOffCb"?: (session: Session) => void,

    [key: string]: any,
}
```
* `connector`The frontend server monitors the connection service of `clientPort`. There are two built-in connection service: `tcp` and `ws`(when ws, If you want to use ssl certificate, you can add configuration `{"ssl": true, "cert": cert, "key": key}`). Developers can also customize connection services.
* `clientOnCb`Callback for successful client connection
* `clientOffCb`Client disconnected callback
* `cmdFilter`The message filter is called after the `protoDecode`. Can be used to prevent the client from sending messages too frequently.








### codec configuration
`app.setConfig(key: "encodeDecode", value: I_encodeDecodeConfig);`

``` js
interface I_encodeDecodeConfig {
    /**
     * protocol encoding
     */
    "protoEncode"?: (cmd: number, msg: any) => Buffer,
    /**
     * message encoding
     */
    "msgEncode"?: (cmd: number, msg: any) => Buffer,
    /**
     * protocol decoding
     */
    "protoDecode"?: (data: Buffer) => { "cmd": number, "msg": Buffer },
    /**
     * message decoding
     */
    "msgDecode"?: (cmd: number, msg: Buffer) => any,
}
```
* The data from the client is decoded by `protoDecode` to get the message number `cmd` and the specific message byte stream `msg`, and `msg` will be passed to `msgDecode` to decode the specific message content.
* When sending a message to the client, `protoEncode` encodes the message number and specific message content into a byte stream, and the byte stream is sent directly to the client. So `msgEncode` is included in the `protoEncode` function.
* Please refer to [Data Flow Diagram](i_en_dataflow).





### ssh configuration
`app.setConfig(key: "ssh", value: string[]);`

* ssh configuration when the `master` server starts the server on other physical machines






### authentication key configuration
`app.setConfig(key: "recognizeToken", value: I_recognizeTokenConfig);`

``` js
interface I_recognizeTokenConfig {
    /**
     * server internal authentication key
     */
    "serverToken"?: string,
    /**
     * master and cli authentication key
     */
    "cliToken"?: string,
}
```
* `serverToken` is the authentication key when establishing a connection between servers to prevent illegal connections.
* `cliToken` is the authentication key when the mydog command line establishes a connection with the master server to prevent illegal connections.




### internal log output
`setConfig(key: "logger", value: (level: "debug" | "info" | "error", msg: string) => void);`
* The framework will pass relevant logs to developers through this configuration.





### custom monitoring
`app.setConfig(key: "mydogList", value: () => { "title": string, "value": string }[]);`
* Add custom display content when `mydog list`.


### Server shutdown callback
`setConfig(key: "onBeforeExit", value: (cb: () => void) => void): void;`
* This callback is triggered when the `mydog remove/removeT/stop` command is received.

### Receive messages from mydog send
`setConfig(key: "onMydogSend", value: (args: string[], cb: (data: any) => void) => void): void;`
* Receive messages from mydog send
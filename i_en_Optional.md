# Optional

### rpc configuration

`app.setConfig(key: "rpc", value: I_rpcConfig);`

```js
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

    "errStack"?: boolean,


     /**
     * timeout (seconds, use more than 5, default 10)
     */
    "timeout"?: number,
    /**
     *  maximum message packet length (default 10 MB)
     */
    "maxLen"?: number,
    /**
     * Message sending frequency (milliseconds, default 33 milliseconds)
     */
    "interval"?: number | { "default": number, [serverType: string]: number }
    /**
     * Because of the fixed interval transmission, to prevent the Buffer from being requested too large at one time, this value can be configured as the threshold for immediate transmission (default is 32 KB)
     */
    "intervalCacheLen"?: number,
    /**
     * whether to enable Nagle algorithm (not enabled by default)
     */
    "noDelay"?: boolean,
    /**
     * heartbeat (seconds, use more than 5, default 60)
     */
    "heartbeat"?: number,
    /**
     * matrix without socket connection
     */
    "noRpcMatrix"?: { [serverType: string]: string[] },
    /**
     * Maximum number of global RPC message cache (default: 50000)
     */
    "rpcMsgCacheCount"?: number,
    /**
     * The maximum size (default is 64 MB) of the global message cache for RPC
     */
    "rpcMsgCacheSize"?: number,
    /**
     * The number of concurrent connections established per second for the RPC socket (default value: 20)
     */
    "socketPerSecond"?: number,
    /**
     * When an rpc call fails, the stack is logged (note: performance is affected, it is recommended that development mode be on and production environment be off). Off by
     * default.
     */
    "errStack"?: boolean
}
```

- `timeout` is the timeout period when rpc is called.
- `interval` is the frequency of sending socket messages between servers, which can be configured for the server type.
- `noRpcMatrix` a socket connection will be established between every two servers by default. When there is no need to communicate between the two server types, this configuration can prevent the connection from being established.

* `socketPerSecond`This is the number of concurrent connections set to prevent connection storms during the service period.

### connector configuration

`app.setConfig(key: "connector", value: I_connectorConfig);`

```js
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
     * Maximum connection number (default: 2000)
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
     * Message sending frequency (milliseconds, default 33 milliseconds)
     */
    "interval"?: number,
    /**
     * Because it is sent at regular intervals, to prevent a single Buffer request from being too large, this value can be configured as the threshold for immediate sending (default 32 KB)
     */
    "intervalCacheLen"?: number,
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

- `connector`The frontend server monitors the connection service of `clientPort`. There are two built-in connection service: `tcp` and `ws`(when ws, If you want to use ssl certificate, you can add configuration `{"ssl": true, "cert": cert, "key": key}`). Developers can also customize connection services.
- `clientOnCb`Callback for successful client connection
- `clientOffCb`Client disconnected callback

### codec configuration

`app.setConfig(key: "encodeDecode", value: I_encodeDecodeConfig);`

```js
interface I_encodeDecodeConfig {
    /**
     * protocol encoding
     */
    "protoEncode"?: (cmd: number, msg: any) => { "head": Buffer, "msg": Buffer },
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

- The data from the client is decoded by `protoDecode` to get the message number `cmd` and the specific message byte stream `msg`, and `msg` will be passed to `msgDecode` to decode the specific message content.
- When sending a message to the client, `protoEncode` encodes the message number and specific message content into a byte stream, and the byte stream is sent directly to the client. So `msgEncode` is included in the `protoEncode` function.
- Please refer to [Data Flow Diagram](i_en_dataflow).

### ssh configuration

`app.setConfig(key: "ssh", value: string[]);`

- ssh configuration when the `master` server starts the server on other physical machines

### authentication key configuration

`app.setConfig(key: "recognizeToken", value: I_recognizeTokenConfig);`

```js
interface I_recognizeTokenConfig {
    /**
     * Whether to use the internal monitor -> master service discovery (default usage)
     */
    "useMonitor"?: boolean,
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

- `useMonitor`Inside mydog, the master server is used for service discovery. If you use another service discovery mechanism, you can disable this switch.

* `serverToken` is the authentication key when establishing a connection between servers to prevent illegal connections.
* `cliToken` is the authentication key when the mydog command line establishes a connection with the master server to prevent illegal connections.

### internal log output

`setConfig(key: "logger", value: (level: "debug" | "info" | "error", msg: string) => void);`

- The framework will pass relevant logs to developers through this configuration.

### custom monitoring

`app.setConfig(key: "mydogList", value: () => { "title": string, "value": string }[]);`

- Add custom display content when `mydog list`.

### Server shutdown callback

`app.setConfig(key: "onBeforeExit", value: () => Promise<void>): void;`

- This callback is triggered when the `mydog remove/removeT/stop` command is received.

### Session cache configuration

`app.setConfig(key: "session", value: I_sessionConfig): void;`

```js
interface I_sessionConfig {
    /**
     * Backend server types that do not require session synchronization (default is synchronous. When not synchronized, only uid and sid are available)
     */
    "noNeedSyncServerTypes"?: string[],
    /**
     * Backend session cache duration (seconds. Default: 15 seconds)
     */
    "expireSeconds"?: number,
    /**
     * Maximum number of backend session caches (default: 3000)
     */
    "maxCacheCount"?: number
}
```

- `noNeedSyncServerTypes`The session of the backend server is pulled from the frontend server and cached. If a certain backend server does not require any data other than `uid sid`, then there is no need to synchronize it.

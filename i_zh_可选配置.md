# 可选配置

### rpc配置

`app.setConfig(key: "rpc", value: I_rpcConfig);`

```js
interface I_rpcConfig {
    /**
     * 超时时间（秒，大于 5 则使用，默认 10）
     */
    "timeout"?: number,
    /**
     * 消息包最大长度（默认 10 MB）
     */
    "maxLen"?: number,
    /**
     * 消息发送频率（毫秒， 默认 33 毫秒）
     */
    "interval"?: number | { "default": number, [serverType: string]: number }
    /**
     * 因为固定间隔发送，为防止单次Buffer申请过大，可配置此值作为立即发送的阈值（默认 32 KB）
     */
    "intervalCacheLen"?: number,
    /**
     * 是否开启Nagle算法（默认不开启）
     */
    "noDelay"?: boolean,
    /**
     * 心跳（秒，大于 5 则使用，默认 60）
     */
    "heartbeat"?: number,
    /**
     * 不建立socket连接的矩阵
     */
    "noRpcMatrix"?: { [serverType: string]: string[] },
    /**
     * rpc 全局消息缓存最大个数（默认 50000）
     */
    "rpcMsgCacheCount"?: number,
    /**
     * Rpc 全局消息缓存最大字节数（默认 64 MB）
     */
    "rpcMsgCacheSize"?: number,
    /**
     * rpc socket 建立每秒并发个数（默认 20）
     */
    "socketPerSecond"?: number,
    /**
     * rpc 错误时是否打印原始堆栈 （QPS 过高时会影响性能，可以开发环境开启，生产环境关闭）
     */
    "errStack"?: boolean
}
```

- `timeout`为rpc调用时的超时时间。
- `interval`为服务器间的socket消息发送频率，可针对服务器类型进行配置。
- `noRpcMatrix`默认情况下每两个服务器之间都会建立socket连接。当两个服务器类型之间无需通信时，可以通过此配置阻止建立连接。
- `socketPerSecond`是防止服务期间socket建立连接风暴而设置的并发数。

### connector配置

`app.setConfig(key: "connector", value: I_connectorConfig);`

```js
interface I_connectorConfig {
     /**
     * 自定义connector （默认tcp）
     */
    "connector"?: I_connectorConstructor,
    /**
     * 心跳（秒，默认无）
     */
    "heartbeat"?: number,
    /**
     * 最大连接数（默认2000）
     */
    "maxConnectionNum"?: number,
    /**
     * 消息包最大长度（默认 10 MB）
     */
    "maxLen"?: number
    /**
     * 是否开启Nagle算法（默认不开启）
     */
    "noDelay"?: boolean,
    /**
     * 消息发送频率（毫秒，默认 33 毫秒）
     */
    "interval"?: number,
    /**
     * 因为定时发送，为防止单次Buffer申请过大，可配置此值作为立即发送的阈值（默认 32 KB）
     */
    "intervalCacheLen"?: number,
    /**
     * 客户端连接通知
     */
    "clientOnCb"?: (session: Session) => void,
    /**
     * 客户端离开通知
     */
    "clientOffCb"?: (session: Session) => void,

    [key: string]: any,
}
```

- `connector`前端服务器监听`clientPort`的连接服务，框架内置两种：`tcp`和`ws`（ws时，如果要使用 ssl 证书， 可以添加配置 `{"ssl": true, "cert": cert, "key": key}`）。开发者还可以自定义连接服务。
- `clientOnCb`客户端连接成功的回调
- `clientOffCb`客户端断开连接的回调

### 编码解码配置

`app.setConfig(key: "encodeDecode", value: I_encodeDecodeConfig);`

```js
interface I_encodeDecodeConfig {
    /**
     * 协议编码
     */
    "protoEncode"?: (cmd: number, msg: any) => { "head": Buffer, "msg": Buffer },
    /**
     * 消息编码
     */
    "msgEncode"?: (cmd: number, msg: any) => Buffer,
    /**
     * 协议解码
     */
    "protoDecode"?: (data: Buffer) => { "cmd": number, "msg": Buffer },
    /**
     * 消息解码
     */
    "msgDecode"?: (cmd: number, msg: Buffer) => any,
}
```

- 客户端来的数据经过`protoDecode`解码出消息号`cmd`和具体的消息字节流`msg`，`msg`会被传到`msgDecode`解码出具体的消息内容。
- 向客户端发消息时，`protoEncode`将消息号和具体的消息内容编码出字节流，该字节流被直接发送到客户端。所以`msgEncode`是被包含在`protoEncode`函数中的。
- 可参考[数据流向图](i_zh_数据流向图)。

### ssh配置

`app.setConfig(key: "ssh", value: string[]);`

- `master`服启动其他物理机上的服务器时的ssh配置

### 认证密钥配置

`app.setConfig(key: "recognizeToken", value: I_recognizeTokenConfig);`

```js
interface I_recognizeTokenConfig {
    /**
     * 是否使用内部 monitor -> master 服务发现 （默认使用）
     */
    "useMonitor"?: boolean,
    /**
     * 服务器内部认证密钥
     */
    "serverToken"?: string,
    /**
     * master与cli的认证密钥
     */
    "cliToken"?: string,
}
```

- `useMonitor`是mydog内部通过master服作为服务发现。如果使用其他的服务发现机制，可以关闭此开关
- `serverToken`是服务器间建立连接时的认证密钥，防止非法连接。
- `cliToken`是mydog命令行与master服务器建立连接时的认证密钥，防止非法连接。

### 内部日志输出

`app.setConfig(key: "logger", value: (level: "debug" | "info" | "error", msg: string) => void);`

- 框架内部会将相关日志通过此配置传给开发者。

### 自定义监控

`app.setConfig(key: "mydogList", value: () => { "title": string, "value": string }[]);`

- `mydog list`时添加自定义显示的内容。

### 服务器关闭回调

`app.setConfig(key: "onBeforeExit", value: () => Promise<void>): void;`

- 在收到`mydog remove/removeT/stop`命令时，会触发此回调。

### session缓存配置

`app.setConfig(key: "session", value: I_sessionConfig): void;`

```js
interface I_sessionConfig {
    /**
     * 不需要同步 session 的后端服务器类型（默认同步。 不同步时只有 uid sid 可用）
     */
    "noNeedSyncServerTypes"?: string[],
    /**
     * 后端 session 缓存时长（秒。 默认 15秒）
     */
    "expireSeconds"?: number,
    /**
     * 后端 session 缓存最大个数（默认3000）
     */
    "maxCacheCount"?: number
}
```

- `noNeedSyncServerTypes`后端服务器的session是从前端服拉取并缓存的，如果某个后端服不需要除`uid sid`之外的可以不用同步。


# mydog命令行

1. `mydog init`  初始化项目
2. `mydog start`  启动服务器
3. `mydog list`  服务器监控
4. `mydog stop`  关闭服务器
5. `mydog remove`  关闭部分服务器
6. `mydog removeT`  关闭部分服务器类型
7. `mydog cmd`  根据route.ts生成对应消息号文件
8. `mydog send`  发送消息给mydog框架

### mydog &nbsp; start
```
mydog start -d -e env [id1 id2 ...]
```  
在项目`dist`目录执行该命令。 -d表示后台运行，-e env为设置环境，即选用server.ts里对应配置。id1 id2表示启动的服务器id，不传则全部启动。id1 id2 id3 可简写成 id1~3。

### mydog &nbsp; list
```
mydog list -h host -p port -t cliToken -i 5
```
mydog 监控控制台。 -h为master服务器host,-p为master服务器端口号,-t为密钥, -i为监控数据间隔。开发者可自定义数据，如下
```js
app.setConfig("mydogList", () => {
    return [{ "title": "cpu(%)", "value": getCpuUsage() }];
});
```
![image](images/mydoglist.png)

### mydog &nbsp; stop
```
mydog stop
```
关闭所有服务器。

### mydog &nbsp; remove
```
mydog remove id1 [id2 ...]
```
关闭 id1和id2服务器

### mydog &nbsp; removeT
```
mydog removeT serverType1 [serverType2 ...]
```
关闭 serverType1 和serverType2 类型的服务器

### mydog &nbsp; cmd  
```
mydog cmd [ts cs ...]
```
在项目`src`目录执行该命令，会根据`config/sys/route.ts`文件生成对应消息文件：
1. `config/cmd.ts`服务器使用。服务器给客户端主动发消息时，使用此文件中的消息号。
2. 在`src/mydog_cli.js`文件中提供函数`mydog_cmd`，会接收到`mydog cmd`的消息，开发者可根据参数生成自己需要的客户端提示文件。

### mydog &nbsp; send  
```
mydog send [argv0 argv1 ...]
```
1. 可简单的向服务器发送消息。
2. 在`src/mydog_cli.js`文件中提供函数`mydog_send`，会接收到`mydog send`的回调消息，开发者可根据参数做出相应操作。

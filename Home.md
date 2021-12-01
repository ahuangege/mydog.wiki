
[English](wiki/Home_en)

### 简介
`mydog`框架是`typescript`开发的极简而强大的游戏服务器框架, 它是高性能、高可伸缩、分布式多进程的游戏服务器框架，并且使用很简单。

### 框架架构
* `master服`：为中心管理服，作为服务器发现和服务器管理用，不负责具体游戏逻辑。   
* `游戏逻辑服`：开发者只需在配置文件中添加配置，即可启动多台服务器，分为前端服（客户端直连，常称网关）和后端服。框架提供非常方便的服务器间rpc调用，至于每个服务器的作用，由开发者自定义。

### QQ群
* 欢迎加入官方QQ群：`875459630`  [![mydog交流群](https://pub.idqqimg.com/wpa/images/group.png)](https://qm.qq.com/cgi-bin/qm/qr?k=rfNYDL2usvpfjsI6d19OZ4H5MjfmeToj&jump_from=webapi)


### 备案
[皖ICP备20008253号-2](http://beian.miit.gov.cn/)

### 使用教程

* [安装和启动](wiki/安装和启动)
* [快速开始](wiki/start)
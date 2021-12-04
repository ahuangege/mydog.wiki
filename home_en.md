
* [中文](Home)

### About
The `mydog` framework is a minimalist and powerful game server framework developed by `typescript`. It is a high-performance, highly scalable, distributed multi-process game server framework, and it is very simple to use.

### Framework architecture
* `master server`: It is a central management server, used for server discovery and server management, and is not responsible for specific game logic.  
* `logic server`: Developers only need to add configuration in the configuration file to start multiple servers, which are divided into frontend server (client-side direct connection, often called gateway) and backend server. The framework provides very convenient rpc calls between servers. As for the role of each server, the developer can customize it.

### QQ Group
* Welcome to join the official QQ group: `875459630`


### Usage

* [Installation and startup](i_en_install_startup)
* [Quick start](i_en_quick_start)
* [Data flow](i_en_dataflow)
* [Optional](i_en_Optional)
* [Custom connector](i_en_custom_connector)  
* [Mydog cli](i_en_mydog_cli)  
* api
  * [Application](i_en_app)
  * [Session](i_en_session)
* [Others](i_en_others)
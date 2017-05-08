# 常用方法 
 
启动服务器  
## app.listen(ISocketConnectInitParm)
```javascript
    const cq = require('node-coolq')
    const app = new cq()    
    app.listen().then(_ => {})
```
默认监听coolq的socket插件的11235并开放本机的27788端口  
ISocketConnectInitParm

| 参数名 | 参数类型 |  默认值  |   备注  |
| ------------- | ------------- | ------- | ------ |
| serverPort  | number  |  11235|  服务器(coolq)端口  |
| clientPort  | number  | 27788  |  本插件监听端口  |
| serverHost  | string  | "127.0.0.1" | 服务器(coolq)监听host  |

## app.use(AsyncFunction)  
将给定的function 当做中间件加载到应用中， 必须是一个Promise函数或者AsyncFunction。详见[中间件](https://github.com/haozi23333/kuQforNodeJSPlugin/wiki/%E4%B8%AD%E9%97%B4%E4%BB%B6)  
## async app.send(msg)
发送原始信息到coolq, 此函数会返回promise  


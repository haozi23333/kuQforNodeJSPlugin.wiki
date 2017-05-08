#常用方法
启动服务器
##app.listen(ISocketConnectInitParm)
```javascript
    const cq = require('node-coolq')
    const app = new cq()    
    app.listen().then(_ => {})
```
默认监听coolq的socket插件的11235并开放本机的27788端口
ISocketConnectInitParm
| 参数名  | 参数类型 |  默认值  |
| ------------- | ------------- |
| serverPort  | number  | |
| serverPort  | number  | |
| serverPort  | number  | |
| serverPort  | number  | |
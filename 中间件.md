# 中间件  
本插件提供了一个ctx对象，将coolq发来的原始信息放到了里面  
```javascript
app.use(async (ctx, next) => {
  ctx; //上下文对象
  ctx.messageId; // 消息id(guid)
  ctx.timeStamp; // 时间戳
  ctx.content; // 当前信息的内容数组(原始信息)
  ctx.app; // 服务器的实例
  await next; // 等待下一个中间件执行 
})
```
## 错误码


### 错误信息返回格式
```
{
  "channel": "xxx channel",
  "error": 
  {
       "code": "xxx",
       "msg":"xxx"
  }
}
```

| 错误码(code) | 描述(msg) |
| --------- | ------ |
| 2003 | Cookie 失效 |
| 3009 | 推送订阅channel不合法 |
| 3010 | websocket连接异常 |
| 3017 | 推送订阅event不合法 |
| 4003 |  服务器繁忙，请稍后再试  |

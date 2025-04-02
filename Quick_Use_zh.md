# 快速使用

- 通过访问url快速发送消息：
`https://notifyme-server.521933.xyz/?uuid=填入自己的UUID&title=填入消息的标题&body=填入消息的内容&group=填入消息的分组&bigText=false`
- 共五组键值：`uuid`、`title`、`body`、`group`、`bigText`，不需要的键值可以不填。bigText默认为false，其他默认为空。


## 示例

  `https://notifyme-server.521933.xyz/?uuid=CWYMVYWQHoPGXEkh9yP5Nd&title=你好！&body=这是一条来自NotifyMe的消息！&group=test&bigText=false`

- 发送消息后，响应如下：

```json
{
  "isSuccess": true,
  "result": {
    "name": "projects/notifyme-f7507/messages/0:1743608287746841%7f1486f7f9fd7ecd"
  }
}
```

- 发送成功时`isSuccess`为`true`，若为`false`表示发送失败。
- 成功时的通知栏内的消息如下：

![notify_view](./assets/quick_use/notify_view.png)



## 其他

- Notify支持设置通知小图标、大图标、铃声、二级分组、通知点击动作等高级操作，具体参见[进阶使用](Advanced_Use_zh)。
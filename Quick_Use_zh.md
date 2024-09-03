NotifyMe支持使用POST请求发送消息。

# 使用方法

- 地址
  - 网址1：`https://send.notifyme-f7507.521933.xyz`
  - 网址2：`https://send1.notifyme-f7507.521933.xyz`
    - 优先使用网址1，网址1不可使用时，选用网址2。
- 请求头：`Content-Type:application/json`
- JSON：

```json
{
    "data": {
        "to": "dEHbLerlTyy_U_W1VDbPRv:APA91bGmZH9G70laPXXyjHoOKaWj1m_IcdP46dtkWYTQ6G7VhMZajV2v-AYE-5kzcN_tez3oBGJ_suqJFXNJDyTjK0VbjutvuLk4oVWhRvnvvkgzPOwhoPCBfzdQ2EKGnmXeG-7wlHcr",
        "ttl": 86400,
        "priority": "normal",
        "data": {
            "title": "Test",
            "body": "This is a test message"
        }
    }
}
```

- 使用时将`to`设置为NotifyMe`设置/分享Token`获得的token值，`title`与`body`分别对应消息的标题和内容，具体见下图。

> [!WARNING]
>
> 请确保`刷新Token`处不为`null`，如果始终无法获取token，请确保设备网络能够正常访问www.google.com（仅获取token需要），如果设置了AdGuard等拦截器，需暂时关闭，使NotifyMe能够正常获取token。

![token](./assets/quick_use/token.png)![notify_view](./assets/quick_use/notify_view.png)

# 示例

以[在线POST工具](https://getman.cn/)为例进行示范。(Windows设备可以使用[Postman](https://www.postman.com/)，安卓设备可以使用[Api Tester](https://play.google.com/store/apps/details?id=apitester.org))

![web_test_1](./assets/quick_use/web_test_1.png)

![web_test_2](./assets/quick_use/web_test_2.png)

点击图示`√`后，发送消息成功会返回`Response`如下：

```json
{
    "result": "projects/notifyme-f7507/messages/0:1723036740251663%7f1486f7f9fd7ecd"
}
```

# 其他

Notify支持设置通知小图标、大图标、铃声、分组等高级操作，具体参见[进阶使用](Advanced_Use_zh)。
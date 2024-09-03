NotifyMe supports sending messages by POST requests.

# How to Use

- HTTP
  - URL1：`https://send.notifyme-f7507.521933.xyz`
  - URL2：`https://send1.notifyme-f7507.521933.xyz`
    - Give priority to URL1. When URL1 is not available, choose URL2.
- Headers: `Content-Type:application/json`
- JSON:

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

- Give the token value obtained by NotifyMe `Settings/Share Token` to `to`, `title` and `body` corresponds to the title and content of the message respectively, as shown in the figure below.

> [!WARNING]
>
> Make sure that the value of `Refresh Token` is not `null`, or else check that the network can access to www.google.com(only refresh token is required), and if an interceptor(such as AdGuard) has been set, you should close it, so that NotifyMe can acquire token normally.

![token](./assets/quick_use/token.png)![notify_view](./assets/quick_use/notify_view.png)

# Example

Take the [POST Tool Online](https://getman.cn/) as an example. (Use [Postman](https://www.postman.com/) on windows devices, and [API Tester](https://play.google.com/store/apps/details?id=apitester.org) on android devices).

![web_test_1](./assets/quick_use/web_test_1.png)

![web_test_2](./assets/quick_use/web_test_2.png)

Clicking the icon `√` in the figure to send the message, and it will return `Response` as follows if succeed:

```json
{
    "result": "projects/notifyme-f7507/messages/0:1723036740251663%7f1486f7f9fd7ecd"
}
```

# Others

Notify supports [Advanced Use](Advanced-Use) such as setting small icons, large icons, ringtones, group, and so on.
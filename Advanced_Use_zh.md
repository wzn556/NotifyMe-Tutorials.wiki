# 进阶使用

## 通过http请求POST发送消息

- 地址

  - 网址：`https://notifyme-server.521933.xyz`
  - > [!IMPORTANT]
    >
    > `https://notifyme-server.521933.xyz`不再支持`token`+`pushType`的发送形式，请使用`uuid`发送消息。
    >
    > 原网址url1：`https://send-notifyme.521933.xyz`、url2：`https://send.notifyme-f7507.521933.xyz/`、url3：`https://send1.notifyme-f7507.521933.xyz` 仍可使用，但不再更新功能，建议尽快更换至新网址。
    >
    > 不支持的新功能包括：url1不支持uuid发送，OPPO推送和魅族推送的消息无法被app记录（4.3.1及之前的版本仍可记录）；url2、url3不支持uuid发送，且不支持除FCM以外的其他推送。

- 请求头：`Content-Type:application/json`

- JSON：
```JSON
{
    "data": {
        "uuid": "CWYMVYWQHoPGXEkh9yP5Nd",
        "ttl": 86400,
        "priority": "normal",
        "data": {
            "title": "NotifyMe！",
            "body": "This is a test message!",
            "group": "Messages",
            "subgroup": "10086",
            "bigText": false,
            "iconType": 0,
            "smallIcon":"smallIcon_0",
            "largeIcon":"largeIcon_0",
            "id":"0",
            "encryption":false,
            "iv":"UkAjUPykxX1Eu4h7",
            "invisible":false,
            "actionType":"0",
            "action":"",
            "channel":"quicker_channel",
            "record":1
        }
    }
}
```
### JSON数据说明  
- `to`：接收消息的设备token。  
- `ttl`：如果设备离线，消息应在 FCM 存储中保留多长时间（以秒为单位）。支持的最长时间为`2419200`( 4 周)，如果不设置，则默认值为 4 周。如果要立即发送消息，不在服务器上进行保存，请将其设置为 `0`。  
- `priority`：消息优先级。可以取`normal`和`high`。
  - `normal`：应用在前台运行时，消息会被立即传递。当应用在后台运行时，消息传递可能会延迟。
  - `high`：即使设备处于低电耗模式，FCM 也会立即尝试传递消息。  
- `pushType`：推送类型，应与`App/设置`中的推送类型对应一致。目前支持的键值有：
  - `FCM_Push`：Google推送；
  - `HMS_Push`：[华为推送](Other_Push_Type_zh#华为推送)；
  - `OPPO_Push`：[OPPO推送](Other_Push_Type_zh#OPPO推送)；
  - `Mz_Push`：[魅族推送](Other_Push_Type_zh#魅族推送)。 
- `title`：消息标题。
- `body`：消息内容。
- `group`：消息分组。对消息进行分组，便于查找消息，可自由设置。  
- `subgroup`：消息二级分组。在`group`的基础上再次分组。  
- `bigText`：消息是否为大文本。适合消息内容较多，且用户需在状态栏查看所有通知内容的场景。建议在短信转发时设置为`true`。  
- `iconType`与`smallIcon`：消息小图标，具体见[设置小图标](Set_Small_Icons_zh)。  
- `largeIcon`：设置用户自定义的大图标，取值为用户创建图标时设定的名称。未设置或值不存在时通知无大图标。  
- `id`：通知的id，新通知会在状态栏覆盖相同的`id`的旧通知，取值为任意字符串，如`今日新闻`。取值为`0`表示App自动设置通知`id`，此时任何通知都不会被覆盖。  
- `encryption`：是否进行加密。加密方法为`AES/CBC/PKCS5Padding`，加密内容为`title`和`body`。加密时请使用`App/设置`中的`AesKey`，初始化向量`iv`可自行设置，填入`iv`项中即可。  
- `iv`：AES加密的初始化向量，长度为`16`字节，用于App解密数据。  
- `invisible`：通知是否可见，设置为`true`时，将不会显示通知的`title`和`body`（仅在app内可见）。  
- `actionType`与`action`：通知点击动作。具体见[通知点击动作设置](Notification_Click_Action_zh)。  
- `channel`：通知通道，取值为用户自定义的通道名称。未设置或取值不存在时，将使用默认通道。  
- `record`：是否记录记录消息，默认为`1`。
  - 设置为`0`时，将不会记录该条消息，即在`App/消息`界面不会显示该条消息。设置为`负值`时，消息将在app内保存该天数后删除，例如`-1`表示，消息将在1天后删除，起算时间为消息发送时间。 
  - 若有0.1的小数点位（如`1.1`、`-1.1`），表示app接收到消息时默认为已读，小数点位不会影响保存天数的计算，例如`-1.1`仍表示1天后删除。


## 其他

具体使用见以下[应用场景](Usage_Scenarios_zh)。

1. [短信转发器](Usage_Scenarios_zh#短信转发器)
2. [青龙](Usage_Scenarios_zh#青龙)
3. [Quicker](Usage_Scenarios_zh#Quicker)


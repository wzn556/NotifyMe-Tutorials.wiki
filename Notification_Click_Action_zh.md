# 概述

通知点击动作通过`actionType`和`action`两个键值进行控制，支持以下几种使用方式：

| actionType |              0               |             1              |              2               |                  3                   | 4                                        |
| :--------: | :--------------------------: | :------------------------: | :--------------------------: | :----------------------------------: | ---------------------------------------- |
|   action   | [打开NotifyMe](打开NotifyMe) | [根据URI启动](根据URI启动) | [根据包名启动](根据包名启动) | [根据Activity启动](根据Activity启动) | [消息内容写入剪贴板](消息内容写入剪贴板) |



# 打开NotifyMe

- 当`actionType`为`0`时（`action`无需设置），点击通知将打开NotifyMe。

- 不设置`actionType`或设置为不属于`0~3`的任意值，也会打开Notifyme。

  ```json
  {
      "data": {
          "to": "d-NnQPgQTYGF_JhRK6iFiB:APA91bET0S07sI1bOYBQ7FrWMBcQ53SyxnwO-ODXP19mDzku4ZijawFSQFT_LZ5cUqKPjDbd61-UBzzNiiiz_vkkYoK6jnu-zWU2qo1mDKYdy2wnjsZ99g_9j-vZ-5sm2QwNDWYAF_vh",
          "ttl": 86400,
          "priority": "normal",
          "data": {
              "title": "NotifyMe！",
              "body": "This is a test message!",
              "group": "Messages",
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
              "channel":"quicker_channel"
          }
      }
  }
  ```

  

# 根据URI启动

- 当`actionType`为`1`，`action`设置为具体URI时，点击通知将打开URI。以URI为`https://www.baidu.com`为例，点击通知将打开网址 https://www.baidu.com 。

  > [!CAUTION]
  >
  > URI（统一资源标识符）并不是URL，但包含URL，关于URI的更多使用方法可自行了解。
  
  ```json
  {
    "data": {
        "to": "d-NnQPgQTYGF_JhRK6iFiB:APA91bET0S07sI1bOYBQ7FrWMBcQ53SyxnwO-ODXP19mDzku4ZijawFSQFT_LZ5cUqKPjDbd61-UBzzNiiiz_vkkYoK6jnu-zWU2qo1mDKYdy2wnjsZ99g_9j-vZ-5sm2QwNDWYAF_vh",
        "ttl": 86400,
        "priority": "normal",
        "data": {
            "title": "NotifyMe！",
            "body": "This is a test message!",
            "group": "Messages",
            "bigText": false,
            "iconType": 0,
            "smallIcon":"smallIcon_0",
            "largeIcon":"largeIcon_0",
            "id":"0",
            "encryption":false,
            "iv":"UkAjUPykxX1Eu4h7",
            "invisible":false,
            "actionType":"1",
            "action":"https://www.baidu.com",
            "channel":"quicker_channel"
        }
    }
  }
  ```



# 根据包名启动

- 当`actionType`为`2`，`action`设置为应用包名时，点击通知将根据包名打开应用。以包名`com.tencent.mobileqq`为例，点击通知将打开QQ。

  ```json
  {
      "data": {
          "to": "d-NnQPgQTYGF_JhRK6iFiB:APA91bET0S07sI1bOYBQ7FrWMBcQ53SyxnwO-ODXP19mDzku4ZijawFSQFT_LZ5cUqKPjDbd61-UBzzNiiiz_vkkYoK6jnu-zWU2qo1mDKYdy2wnjsZ99g_9j-vZ-5sm2QwNDWYAF_vh",
          "ttl": 86400,
          "priority": "normal",
          "data": {
              "title": "NotifyMe！",
              "body": "This is a test message!",
              "group": "Messages",
              "bigText": false,
              "iconType": 0,
              "smallIcon":"smallIcon_0",
              "largeIcon":"largeIcon_0",
              "id":"0",
              "encryption":false,
              "iv":"UkAjUPykxX1Eu4h7",
              "invisible":false,
              "actionType":"2",
              "action":"com.tencent.mobileqq",
              "channel":"quicker_channel"
          }
      }
  }
  ```

  


# 根据Activity启动

- 当`actionType`为`3`，`action`设置如下JSON数据时，点击通知能够向具体的Acitivity传递数据并启动该Activity。

  ```json
  {
      "packageName": "com.google.android.gms",
      "className": "com.google.android.gms.gcm.GcmDiagnostics",
      "extras": {
          "key1":"value1",
          "key2":"value2"
      }
  }
  ```

## JSON数据说明

- `packageName`：应用包名，例如`com.google.android.gms`；
- `className`：应用Activity，例如`com.google.android.gms.gcm.GcmDiagnostics`；
- `extras`：向Activity传递的键值对，可以设置多组。无数据传递需求时设置为空：`"extras": {}`。

## 示例

- 以包名为`com.google.android.gms`，Activity为`com.google.android.gms.gcm.GcmDiagnostics`为例，点击通知将打开Google Play服务的FCM Diagnostics。

  ```json
  {
      "data": {
          "to": "d-NnQPgQTYGF_JhRK6iFiB:APA91bET0S07sI1bOYBQ7FrWMBcQ53SyxnwO-ODXP19mDzku4ZijawFSQFT_LZ5cUqKPjDbd61-UBzzNiiiz_vkkYoK6jnu-zWU2qo1mDKYdy2wnjsZ99g_9j-vZ-5sm2QwNDWYAF_vh",
          "ttl": 86400,
          "priority": "normal",
          "data": {
              "title": "NotifyMe！",
              "body": "This is a test message!",
              "group": "Messages",
              "bigText": false,
              "iconType": 0,
              "smallIcon":"smallIcon_0",
              "largeIcon":"largeIcon_0",
              "id":"0",
              "encryption":false,
              "iv":"UkAjUPykxX1Eu4h7",
              "invisible":false,
              "actionType":"2",
              "action":{
                  "packageName": "com.google.android.gms",
                  "className": "com.google.android.gms.gcm.GcmDiagnostics",
                  "extras": {
                      "key1":"value1",
                      "key2":"value2"
                  }
              },
              "channel":"quicker_channel"
          }
      }
  }
  ```

# 消息内容写入剪贴板

当`actionType`为`4`时，设备收到通知时会将通知内容（即`body`）自动写入剪贴板。`action`无需设置。

## 示例

```json
{
    "data": {
        "to": "d-NnQPgQTYGF_JhRK6iFiB:APA91bET0S07sI1bOYBQ7FrWMBcQ53SyxnwO-ODXP19mDzku4ZijawFSQFT_LZ5cUqKPjDbd61-UBzzNiiiz_vkkYoK6jnu-zWU2qo1mDKYdy2wnjsZ99g_9j-vZ-5sm2QwNDWYAF_vh",
        "ttl": 86400,
        "priority": "normal",
        "data": {
            "title": "NotifyMe！",
            "body": "This is a test message!",
            "group": "Messages",
            "bigText": false,
            "iconType": 0,
            "smallIcon":"smallIcon_0",
            "largeIcon":"largeIcon_0",
            "id":"0",
            "encryption":false,
            "iv":"UkAjUPykxX1Eu4h7",
            "invisible":false,
            "actionType":"4",
            "action":"",
            "channel":"quicker_channel"
        }
    }
}
```


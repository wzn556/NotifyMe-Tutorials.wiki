# Overview

The notification click action is controlled by two key values, `actionType` and `action` , which support the following usage:

| actionType |                 0                 |                 1                 |                          2                          |                      3                      |
| :--------: | :-------------------------------: | :-------------------------------: | :-------------------------------------------------: | :-----------------------------------------: |
|   action   | [Start NotifyMe](#Start-NotifyMe) | [Start with URI](#Start-with-URI) | [Start with Package Name](#Start-with-Package-Name) | [Start with Activity](#Start-with-Activity) |



# Start NotifyMe

- When `actionType` is set to `0`(`action` does not need to be set), clicking notification will start NotifyMe.

- Notifyme will also be started without setting `actionType` or any value that does not belong to `0~3`.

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

  

# Start with URI

- When `actionType` is set to `1` and `action` is a specific URI, clicking notification will start the URI. Taking https://www.baidu.com as an example, clicking notification will open https://www.baidu.com in the browser.

  > [!CAUTION]
  >
  > URI (Uniform Resource Identifier) is not URL, but includes URL, you can learn more about how to use it by Google.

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



# Start with Package Name

- When `actionType` is set to `2` and `action` is set to the application package name, clicking notification will start the application with package name. In the case of package name `com.tencent.mobileqq`, clicking notification will start QQ.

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

  


# Start with Activity

- When `actionType` is set to `3` and action is the following JSON data, clicking the notification will pass the data to the specific Acitivity and start the Activity.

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

## JSON Interpretation

- `packageName`：Package name，for example `com.google.android.gms`;
- `className`：Application activity，for example `com.google.android.gms.gcm.GcmDiagnostics`;
- `extras`：Key-value pairs which will be conveyed to the activity can be set multiple groups. Set `extras` to be null(`"extras": {}`) when there is no need for data delivery.

## Example

- Use `com.google.android.gms` as `packageName` and `com.google.android.gms.gcm.GcmDiagnostics` as activity(`className`), clicking notification will open FCM Diagnostics activity in Google Play Service.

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


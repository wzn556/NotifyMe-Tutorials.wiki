# SmsForwarder

Github: https://github.com/pppscn/SmsForwarder  

- Create `Senders`: Choose `Webhook` to create `Senders`
- Method: `POST`
- Webhook Server：`https://send.notifyme-f7507.521933.xyz`
- Replace the content in the quotation marks following `to` in the following Params (select a specific Params based on [Sms Forward](#Sms-Forward) or [App Forward](#App-Forward)) with the copied token in NotifyMe (NotifyMe-Settings/Share Token)
- The definition of items in the Params and [Advanced Use](Advanced-Use) can be found in [JSON Interpretation](#json-interpretation)  

## Sms Forward

- Params：

  ```JSON
  {
      "data": {
          "to": "dEHbLerlTyy_U_W1VDbPRv:APA91bGmZH9G70laPXXyjHoOKaWj1m_IcdP46dtkWYTQ6G7VhMZajV2v-AYE-5kzcN_tez3oBGJ_suqJFXNJDyTjK0VbjutvuLk4oVWhRvnvvkgzPOwhoPCBfzdQ2EKGnmXeG-7wlHcr",
          "ttl": 86400,
          "priority": "normal",
          "data": {
              "title": "[from]",
              "body": "[msg]",
              "group": "Messages",
              "bigText": true
          }
      }
  }
  ```
  
- Create senders and forwarding rule

  ![en_message_1](./assets/usage_scenarios/en_message_1.png) ![en_message_2](./assets/usage_scenarios/en_message_2.png)

  

## App Forward

- Import small icons. View [Use the Icon Library "AndroidNotifyIconAdapt"](Set_Small_Icons#Use-the-Icon-Library-AndroidNotifyIconAdapt)

- Params

  ```json
  {
      "data": {
          "to": "dEHbLerlTyy_U_W1VDbPRv:APA91bGmZH9G70laPXXyjHoOKaWj1m_IcdP46dtkWYTQ6G7VhMZajV2v-AYE-5kzcN_tez3oBGJ_suqJFXNJDyTjK0VbjutvuLk4oVWhRvnvvkgzPOwhoPCBfzdQ2EKGnmXeG-7wlHcr",
          "ttl": 86400,
          "priority": "normal",
          "data": {
              "title": "[title]",
              "body": "[msg]",
              "group": "{{APP_NAME}}",
              "iconType": 8,
              "smallIcon": "[from]"
          }
      }
  }
  ```
  
- Create senders and forwarding rule

    ![en_app_1](./assets/usage_scenarios/en_app_1.png) ![en_app_2](./assets/usage_scenarios/en_app_2.png) ![en_app_3](./assets/usage_scenarios/en_app_3.png)



# Qinglong

Github：https://github.com/whyour/qinglong

进入`System Settings/Notification Settings`进行通知设置：

- Notification Method: Choose `Custom Notification`

- webhookMethod: Choose `POST`

- webhookContentType: Choose `application/json`

- webhookUrl：`https://send.notifyme-f7507.521933.xyz`

- webhookBody：

  Replace the content in the quotation marks following `to` with the copied token in NotifyMe (NotifyMe-Settings/Share Token).

  ```json
  data:{"data":{"body":"$content","group":"Qinglong","title":"$title"},"priority":"normal","to":"dEHbLerlTyy_U_W1VDbPRv:APA91bGmZH9G70laPXXyjHoOKaWj1m_IcdP46dtkWYTQ6G7VhMZajV2v-AYE-5kzcN_tez3oBGJ_suqJFXNJDyTjK0VbjutvuLk4oVWhRvnvvkgzPOwhoPCBfzdQ2EKGnmXeG-7wlHcr","ttl":86400}
  ```

- The definition of items in the webhookBody and [Advanced Use](Advanced-Use) can be find in [JSON Interpretation](Advanced_Use#json-interpretation).

![en_qinglong](./assets/usage_scenarios/en_qinglong.png)

# Serv00/Ct8 Login

- github: https://github.com/wzn556/serv00-login-notifyme

# Quicker

- Download Quicker: https://getquicker.net/  
- Action for Quicker: https://getquicker.net/Sharedaction?code=a709b6bc-ca19-4a07-89ca-08dc547a3ff5  
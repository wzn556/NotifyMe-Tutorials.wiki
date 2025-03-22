# 短信转发器  

Github：https://github.com/pppscn/SmsForwarder  

- 创建发送通道：选择`Webhook`创建发送通道。

- 请求方式：`POST`

- Webhook Server：`https://send-notifyme.521933.xyz`

- 将下文消息模板（根据[短信转发](##短信转发)或[应用通知转发](#应用通知转发)选择具体消息模板）中`to`后引号内的内容，替换为NotifyMe中复制的token（NotifyMe-设置/分享Token）。

- 消息模板中各项的定义及设置小图标、通知点击动作等[进阶使用](Advanced_Use_zh)参见[JSON数据说明](Advanced_Use_zh#JSON数据说明)。

## 短信转发 


- 消息模板

  ```json
  {
      "data": {
          "to": "dEHbLerlTyy_U_W1VDbPRv:APA91bGmZH9G70laPXXyjHoOKaWj1m_IcdP46dtkWYTQ6G7VhMZajV2v-AYE-5kzcN_tez3oBGJ_suqJFXNJDyTjK0VbjutvuLk4oVWhRvnvvkgzPOwhoPCBfzdQ2EKGnmXeG-7wlHcr",
          "ttl": 86400,
          "priority": "normal",
          "data": {
              "title": "[from]",
              "body": "[msg]",
              "group": "短信",
              "bigText": true
          }
      }
  }
  ```

- 通知通道及转发规则创建

  ![message_1](./assets/usage_scenarios/message_1.png) ![message_2](./assets/usage_scenarios/message_2.png)

  

## 应用通知转发

- 导入应用图标。具体参见[使用”Android 通知图标规范适配计划“图标库](Set_Small_Icons_zh#使用Android-通知图标规范适配计划图标库)。

- 消息模板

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
  
- 通知通道及转发规则创建

  ![app_1](./assets/usage_scenarios/app_1.png) ![app_2](./assets/usage_scenarios/app_2.png) ![app_3](./assets/usage_scenarios/app_3.png)



# 青龙

Github：https://github.com/whyour/qinglong

进入`系统设置/通知设置`进行通知设置：

- 通知方式：选择`自定义通知`

- webhookMethod：选择`POST`

- webhookContentType：选择`application/json`

- webhookUrl：`https://send-notifyme.521933.xyz`

- webhookBody：

  将`to`后面引号内的内容替换为NotifyMe中复制的token（NotifyMe-设置/分享Token）。
  
  ```json
  data:{"data":{"body":"$content","group":"青龙","title":"$title"},"priority":"normal","to":"dEHbLerlTyy_U_W1VDbPRv:APA91bGmZH9G70laPXXyjHoOKaWj1m_IcdP46dtkWYTQ6G7VhMZajV2v-AYE-5kzcN_tez3oBGJ_suqJFXNJDyTjK0VbjutvuLk4oVWhRvnvvkgzPOwhoPCBfzdQ2EKGnmXeG-7wlHcr","ttl":86400}
  ```

- webhookBody中各项的定义及设置小图标、通知点击动作等[进阶使用](Advanced_Use_zh)参见[JSON数据说明](Advanced_Use_zh#JSON数据说明)。

![qinglong](./assets/usage_scenarios/qinglong.png)



# Quicker

Quicker下载地址：https://getquicker.net/  

## 通知测试

- 动作地址：https://getquicker.net/Sharedaction?code=a709b6bc-ca19-4a07-89ca-08dc547a3ff5  

## 剪贴板共享

- 动作地址：https://getquicker.net/Sharedaction?code=896e2174-4aef-4ad2-55e5-08dd62568c20  
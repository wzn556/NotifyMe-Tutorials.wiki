# 小图标概述

小图标指图中1处指向的图标：

![notification_mark](./assets/notification_mark.png)

小图标通过`iconType`和`smallIcon`两个键值进行控制，支持以下几种使用方式：

- 使用应用内置通知图标；
- 使用`配置/小图标/＋`添加的通知图标（应用内提前设置）；
- 使用网络通知图标（发送消息时设置）；
- 使用`配置/小图标/顶部菜单/导入小图标`导入的通知图标（应用内提前设置）；
- 使用JSON设置通知图标（发送消息时设置）。



# 小图标具体设置

## 使用内置图标

- 发送消息时，将`iconType`设置为`0~5`任意一键值，`smallIcon`无需设置。示例如下：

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
              "smallIcon":"",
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

  

- `iconType`键值与图标的对应关系如下表：

<table>
    <tr style="font-weight: bold;text-align: center;">
		<td >iconType</td>
		<td>0</td>
		<td>1</td>
		<td>2</td>
		<td>3</td>
		<td>4</td>
		<td>5</td>
	</tr>
	<tr style="background-color: #D8D8D8; text-align: center;">
        <td>对应图标</td>
		<td><img src="./assets/small_icons/bulidin/0.png" alt="0" /></td>
		<td><img src="./assets/small_icons/bulidin/1.png" alt="1" /></td>
		<td><img src="./assets/small_icons/bulidin/2.png" alt="2" /></td>
		<td><img src="./assets/small_icons/bulidin/3.png" alt="3" /></td>
		<td><img src="./assets/small_icons/bulidin/4.png" alt="4" /></td>
		<td><img src="./assets/small_icons/bulidin/5.png" alt="5" /></td>
	</tr>
</table>




## 使用自定义图标

### 图片添加

- 点击`配置/小图标/＋`后，选择图片，并输入图标名（以`Lena`为例），完成小图标添加。
- 单击添加完成的图标，可以删除图标。

> [!CAUTION]
>
> 此种方法添加的小图标并不符合Google规范，如果使用的系统为原生（类原生）系统，或使用时效果不佳（如出现图标为全白，或被其他图形包裹等情况），请使用[批量导入](#批量导入)或[JSON图标](#JSON图标)。

![add](./assets/small_icons/add/add.png) ![add_complete](./assets/small_icons/add/add_complete.png)

- 发送消息时，将`iconType`设置为`6`，将`smallIcon`设置为导入小图标时输入的名称（以`Lena`为例），即可使用。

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
            "iconType": 6,
            "smallIcon":"Lena",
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



### 网络图片

- 发送消息时，将`iconType`设置为`7`，将`smallIcon`设置为图片的网址（需NotifyMe能够访问，以 https://raw.githubusercontent.com/wzn556/NotifyMe-Tutorials/main/assets/small_icons/web/Lena.jpeg 为例），即可使用。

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
            "iconType": 7,
            "smallIcon":"https://raw.githubusercontent.com/wzn556/NotifyMe-Tutorials/main/assets/small_icons/web/Lena.jpeg",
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

> [!CAUTION]
>
> 首次使用时NotifyMe会从网络保存此图片缓存，由于网络访问需要时间，可能会存在一定延迟。再次使用，NotifyMe会直接从缓存调用此图片，不会因为网络访问导致延迟。
>
> 若网络图片发生变更，需在`配置/顶部菜单/其他小图标/缓存图标`单击删除该图标（或通过`缓存图标`界面的`菜单/清空图标`删除所有缓存图标），再次发送消息使NotifyMe重新缓存该图标。
>
> 此方法与[图片添加](#图片添加)原理相同，同样不符合Google规范，如果使用的系统为原生（类原生）系统，或使用时效果不佳（如出现图标为全白，或被其他图形包裹等情况），请使用[批量导入](#批量导入)或[JSON图标](#JSON图标)。

![web_view](./assets/small_icons/web/web_view.png) ![web_cache](./assets/small_icons/web/web_cache.png) ![web_clear](./assets/small_icons/web/web_clear.png)



### 批量导入

#### 使用示例文件

- 通过`配置/小图标/顶部菜单/导入小图标`可批量导入图标，支持使用网址导入或从文件导入。以 https://raw.githubusercontent.com/wzn556/NotifyMe-Tutorials/main/import.json 为例，可将该网址复制至文本栏，点击`确定`使用；或下载文件，通过`选择文件`导入。
- 发送消息时，将`iconType`设置为`8`，将`smallIcon`设置为导入图标的名称（例如本示例中的`cuiliang.quicker`），即可使用。
- 在`配置/顶部菜单/其他小图标/导入图标`单击可删除图标（或通过`导入图标`界面的`菜单/清空图标`删除所有图标）。

![import_0](./assets/small_icons/import/import_0.png) ![import_1](./assets/small_icons/import/import_1.png) ![import_view](./assets/small_icons/import/import_view.png)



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
            "iconType": 8,
            "smallIcon":"cuiliang.quicker",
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



#### 使用”Android 通知图标规范适配计划“图标库

- ”Android 通知图标规范适配计划“旨在：为国内 Android 不规范的 APP 和厂商适配原生通知图标与规范图标修复，规范国内乱七八糟的 APP 生态，让国内用户也能体验到原生 Android 通知图标的规范美。
- 项目地址：[Android 通知图标规范适配计划](https://fankes.github.io/AndroidNotifyIconAdapt/) | [Github](https://github.com/fankes/AndroidNotifyIconAdapt)
- 使用方法：

  通过`配置/小图标/顶部菜单/导入小图标`批量导入图标，可将网址 `https://raw.githubusercontent.com/fankes/AndroidNotifyIconAdapt/main/APP/NotifyIconsSupportConfig.json` 复制至文本栏，点击`确定`使用；或下载文件，通过`选择文件`导入。
  
  具体调用方法参见[使用示例文件](####使用示例文件)。

> [!IMPORTANT]
>
> 请尊重原项目作者@fankes的劳动成果，转载时**务必在显著的地方声明对原项目的引用和来源**。

![import_0](./assets/small_icons/import/import_0.png) ![import_1](./assets/small_icons/import/import_1.png) ![import_view](./assets/small_icons/import/import_view_1.png)



#### 自定义导入文件

- 导入文件为JSON数组形式的`.json`文件（格式见 https://raw.githubusercontent.com/wzn556/NotifyMe-Tutorials/main/import.json ），该JSON数组包含一个或多个JSON对象，JSON对象的具体内容见[JSON图标](#JSON图标)。



### JSON图标

- 发送消息时，将`iconType`设置为`9`，将`smallIcon`设置为JSON对象，即可使用。

- JSON对象示例如下：

```json
{
    "bitmap": "iVBORw0KGgoAAAANSUhEUgAAAEgAAABICAYAAABV7bNHAAAAAXNSR0IArs4c6QAAAvpJREFUeF7tm9tNxDAQRe1OoBOoBLYSoBKgEugEOjF7pUSyInb9mnvHidY/fGCS7NkzY884xHAbVwnEGfmklB5CCL8xxl/v55sKUErpLoTwHkIAoLcY4+sN0EJgsQZwAGkd7pCmMGiB83XBFldI7oBSSgijl0IouUFyBZRSgjXINzXjFGP8qJloOccF0CYZt3yee/XKJgdUyDc1sKSQpIAq800JEvZGjyqTZIAa8800kOiABvLNFJCogAzyjTskGiABnBXedwgBWwBK3UYBZJSMS/bkv387lygfDEjmgIyTcRMkRnFrBoiYjFsgme+RTAAJ8801WOgf3bfQrJk7DMgh32w/F5IzillKnTYEyDHfABJWL4DBT9roAuScb2DKJxvMSrwXUKJ9ZdcvjBqMasz29r2AfjatUQUvaZE6ahD6xmh25f1jBSSEF/IOZdf83wfoMmi90LKCPYlBAQ5KC0moDQECqAunEQqbaOVF/vDDgCawido8MwN0VJtMAWU24QDwWRFn2T0obQ8KoCPZRAN0FJvogJxtOqFmG9k3SQAtkLCpxBHzrnKTDFAWcgAEUOpdeNfRtRxQZtP6HpBysWte6VwAbTaXpTc7rAE2Fb2ugBab5K2TeO7u11Kvnlh7wZZ5Dr3s5kLXG5DSHpybYdlvGm6AhM3+Zmso1XzL17L0tNGVZI8ua2YAxG7ZDlnjCkgQWsPWuAEih5aZNZ6AWt5qbclPpta4ACKFFsUaOSBSaKGN8diiWc9cyT6IcIYvO2GlAzIOLYk1shAzDi2ZNUpAFquW3BoJIKNK3cUaOiCD0HK1RgGo5n/ALq267tZQAQ2E1jTWsAH1VOpTWUMD1LHnmdIaCqCOxDytNSxAtaE1vTXmgBpCaxfWmAKqDK1dWWMNqFRO7M4aM0CF0NqtNSaACqG1a2usAP0XWs1vT/R0+ZR/09UwSynhHR+8vpKPw1gzbFA6J5/sIoezxgLQuik8pDXDgJQ5wPteXTnI+6GV978BKtC+ASoA+gM1yWtYaHIK6AAAAABJRU5ErkJggg==",
    "color": "#ff1d93ec",
    "name": "cuiliang.quicker",
    "contributor": "wzn556"
}
```

该JSON对象具有`bitmap`、`color`、`name`、`contributor`四个键值对。消息图标主要由`bitmap`和`color`组成，`bitmap`为消息图标的图形，应为背景透明的纯白色图形（图中2处白色图形），`color`为消息图标的背景色（图中1处蓝色背景）,`name`为图标名称（图中3处），`contributor`为贡献者名称。

![icon_view](./assets/small_icons/json/icon_view.png)

- 各键值对对应数据如下：

`bitmap`：消息图标位图数据，将png格式图片（尺寸72×72或略小，背景透明，图形纯白）转换为Base64字符串使用。可使用网站[图片转Base64 (lddgo.net)](https://www.lddgo.net/convert/imagebasesix)进行转换，注意删掉前面的`data:image/png;base64,`部分。

`color`：消息图标的背景颜色，无需设置透明度（透明度不会生效）。

`name`：消息图标的名称，建议使用应用包名作为名称（便于通知转发时使用），或使用`作者.作品`的形式（例如`cuiliang.quicker`）。

> [!CAUTION]
>
> 位图不应过大，否则发送消息时可能出现`Android message is too big`错误，建议尺寸为72×72（可以略小，但不要超过）。图片细节过多时，即使将尺寸设置为72×72，也可能过大，可将图片进行压缩（损失清晰度），或使用Illustrator进行处理（`对象/图像描摹/建立`，选择`预设：低保真度照片`，可以消除部分细节，但保证清晰度）。采用[批量导入](#批量导入)不存在位图过大情况，但仍然建议适当减小位图体积。
>
> 在某些系统中（例如ColorOS），彩色`bitmap`能够以完整的色彩显示（不会显示背景色`color`），如下图；但在（类）原生系统中，彩色`bitmap`会强制转化为白色。其他系统表现可能不同，可测试后反馈，便于作者在此补充。
>
> ![coloros](./assets/small_icons/json/coloros.png)
>
> 

- 使用时的消息JSON如下：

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
            "iconType": 9,
            "smallIcon":{
                "bitmap": "iVBORw0KGgoAAAANSUhEUgAAAEgAAABICAYAAABV7bNHAAAAAXNSR0IArs4c6QAAAvpJREFUeF7tm9tNxDAQRe1OoBOoBLYSoBKgEugEOjF7pUSyInb9mnvHidY/fGCS7NkzY884xHAbVwnEGfmklB5CCL8xxl/v55sKUErpLoTwHkIAoLcY4+sN0EJgsQZwAGkd7pCmMGiB83XBFldI7oBSSgijl0IouUFyBZRSgjXINzXjFGP8qJloOccF0CYZt3yee/XKJgdUyDc1sKSQpIAq800JEvZGjyqTZIAa8800kOiABvLNFJCogAzyjTskGiABnBXedwgBWwBK3UYBZJSMS/bkv387lygfDEjmgIyTcRMkRnFrBoiYjFsgme+RTAAJ8801WOgf3bfQrJk7DMgh32w/F5IzillKnTYEyDHfABJWL4DBT9roAuScb2DKJxvMSrwXUKJ9ZdcvjBqMasz29r2AfjatUQUvaZE6ahD6xmh25f1jBSSEF/IOZdf83wfoMmi90LKCPYlBAQ5KC0moDQECqAunEQqbaOVF/vDDgCawido8MwN0VJtMAWU24QDwWRFn2T0obQ8KoCPZRAN0FJvogJxtOqFmG9k3SQAtkLCpxBHzrnKTDFAWcgAEUOpdeNfRtRxQZtP6HpBysWte6VwAbTaXpTc7rAE2Fb2ugBab5K2TeO7u11Kvnlh7wZZ5Dr3s5kLXG5DSHpybYdlvGm6AhM3+Zmso1XzL17L0tNGVZI8ua2YAxG7ZDlnjCkgQWsPWuAEih5aZNZ6AWt5qbclPpta4ACKFFsUaOSBSaKGN8diiWc9cyT6IcIYvO2GlAzIOLYk1shAzDi2ZNUpAFquW3BoJIKNK3cUaOiCD0HK1RgGo5n/ALq267tZQAQ2E1jTWsAH1VOpTWUMD1LHnmdIaCqCOxDytNSxAtaE1vTXmgBpCaxfWmAKqDK1dWWMNqFRO7M4aM0CF0NqtNSaACqG1a2usAP0XWs1vT/R0+ZR/09UwSynhHR+8vpKPw1gzbFA6J5/sIoezxgLQuik8pDXDgJQ5wPteXTnI+6GV978BKtC+ASoA+gM1yWtYaHIK6AAAAABJRU5ErkJggg==",
                "color": "#ff1d93ec",
                "name": "cuiliang.quicker"
            },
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


# Overview of small icons

The small icon refers to the icon at 1 in the following figure:

![notification_mark](./assets/notification_mark.png)

The small icon is controlled by the value `iconType` and `smallIcon` , which support the following usage:

- Use the app's built-in notification icons;
- Use notification icons added in `Profiles/Small Icons/＋` (pre-added in application) ;
- Use the network notification icons (set when sending a message) ;
- Use notification icons  imported in `Profiles/Small Icons/Top Menu/Import Small Icons` (pre-added in application) ;
- Set the notification icon using the JSON(when sending the message).



# Set Specific Small Icons

## Use the Build-in Icons

- Set `iconType` to any value of `0~5` when sending a message, `smallIcon` needn't to be set. example is as follows:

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

  

- `iconType` corresponds to the icon in the following table:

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
        <td>Icon</td>
		<td><img src="./assets/small_icons/bulidin/0.png" alt="0" /></td>
		<td><img src="./assets/small_icons/bulidin/1.png" alt="1" /></td>
		<td><img src="./assets/small_icons/bulidin/2.png" alt="2" /></td>
		<td><img src="./assets/small_icons/bulidin/3.png" alt="3" /></td>
		<td><img src="./assets/small_icons/bulidin/4.png" alt="4" /></td>
		<td><img src="./assets/small_icons/bulidin/5.png" alt="5" /></td>
	</tr>
</table>





## Use Custom Icons

### Add with Pictures

- Click `Profiles/Small Icons/＋` to select the picture, then enter the name of the icon (for example `Lena` ) to complete to add the small icon.
- Click the existing icon to remove it.

> [!CAUTION]
>
> Small icons added in this method are not in line with the Google specification. If your OS is AOSP (or based on AOSP) or icons do not work well(For example, the icon is completely white, or it is wrapped in other pattern, etc.), use either [Batch Import](#Batch-Import) or [JSON Icons](#JSON-Icons) .

![add](./assets/small_icons/add/add.png) ![add_complete](./assets/small_icons/add/add_complete.png)

- When sending a message,  set `iconType` to `6` and set `smallIcon` to the name entered when importing the small icon (in the case of `Lena` ) .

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



### Web Icons

- When sending a message, set `iconType` to `7` and set `smallIcon` to the URL of the picture (which is accessible for NotifyMe), take https://raw.githubusercontent.com/wzn556/NotifyMe-Tutorials/main/assets/small_icons/web/Lena.jpeg as an example.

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
> NotifyMe saves the image cache from the network when a URL is first used, which will lead to delay because of the time required to access the network. If the URL is used again, NotifyMe will get the image directly from the cache without any network access delays.
>
> If the image on the internet changed, click `Profiles/Top Menu/Other Small Icons/Cached Icons` to remove the icon (or through `Menu/Clear Icons` in the `Cached Icons` interface to remove all cached icons) and send a message again to make NotifyMe re-cache the icon.
>
> This method works in the same way as [Add with Pictures](#Add-with-Pictures) and also does not comply with the Google specification. If you are using AOSP(or based on AOSP), or it doesn't work well(for example the icon is completely white, or it's wrapped in other pattern), use either [Batch Import](#Batch-Import) or [JSON Icons](#JSON-Icons).

![web_view](./assets/small_icons/web/web_view.png) ![web_cache](./assets/small_icons/web/web_cache.png) ![web_clear](./assets/small_icons/web/web_clear.png)



### Batch Import

#### Import with the Sample File

- Batch import icons via `Profiles/Small Icons/Top Menu/Import Small Icons`, and the supporting ways include URL or file. Take https://raw.githubusercontent.com/wzn556/NotifyMe-Tutorials/main/import.json as an example. You can copy the URL into the textfield, click `Ok` to use it, or download the file and import it via `From File`.
- When sending a message, set `iconType` to `8` and set `smallIcon` to the name of the import icon (for example, `cuiliang.quicker`) .
- Click icon in the`Profiles/Small Icons/Top Menu/Imported Icons` to delete it(or delete all icons through `Menu/Clear Icons` in the `Imported Icons`) .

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

#### Use the Icon Library "AndroidNotifyIconAdapt"

- The purpose of "AndroidNotifyIconAdapt" is to help Android non-standard APP and manufacturers adapt native notification icons, so that Chinese users can experience the beauty of standard native Android notification icons.

- Project Address: [AndroidNotifyIconAdapt](https://fankes.github.io/AndroidNotifyIconAdapt/) | [Github](https://github.com/fankes/AndroidNotifyIconAdapt)

- Usage：

  Batch import icons via `Profiles/Small Icons/Top Menu/Import Small Icons`. You can copy the URL `https://raw.githubusercontent.com/fankes/AndroidNotifyIconAdapt/main/APP/NotifyIconsSupportConfig.json` into the textfield, click `Ok` to use it, or download the file and import it via `From File`.
  
  Refer to [Import with the Sample File](####Import_with_the_Sample_File) for specific invocation methods.

> [!IMPORTANT]
>
> Please respect the work of the original project author, @fankes , and be sure to **state the references and sources of the original project in prominent places when reprinting**.

![import_0](./assets/small_icons/import/import_0.png) ![import_1](./assets/small_icons/import/import_1.png) ![import_view](./assets/small_icons/import/import_view_1.png)



#### Custom Import File

- The import file is a `.json` file in the form of a JSON array (https://raw.githubusercontent.com/wzn556/NotifyMe-Tutorials/main/import.json) that contains one or more JSON objects, the details of which can be found in [JSON Icons](#JSON-Icons).



### JSON Icons

- Set `iconType` to `9` and set `smallIcon` to a JSON object when sending a message.

- An example of a JSON object is as follows:

```json
{
    "bitmap": "iVBORw0KGgoAAAANSUhEUgAAAEgAAABICAYAAABV7bNHAAAAAXNSR0IArs4c6QAAAvpJREFUeF7tm9tNxDAQRe1OoBOoBLYSoBKgEugEOjF7pUSyInb9mnvHidY/fGCS7NkzY884xHAbVwnEGfmklB5CCL8xxl/v55sKUErpLoTwHkIAoLcY4+sN0EJgsQZwAGkd7pCmMGiB83XBFldI7oBSSgijl0IouUFyBZRSgjXINzXjFGP8qJloOccF0CYZt3yee/XKJgdUyDc1sKSQpIAq800JEvZGjyqTZIAa8800kOiABvLNFJCogAzyjTskGiABnBXedwgBWwBK3UYBZJSMS/bkv387lygfDEjmgIyTcRMkRnFrBoiYjFsgme+RTAAJ8801WOgf3bfQrJk7DMgh32w/F5IzillKnTYEyDHfABJWL4DBT9roAuScb2DKJxvMSrwXUKJ9ZdcvjBqMasz29r2AfjatUQUvaZE6ahD6xmh25f1jBSSEF/IOZdf83wfoMmi90LKCPYlBAQ5KC0moDQECqAunEQqbaOVF/vDDgCawido8MwN0VJtMAWU24QDwWRFn2T0obQ8KoCPZRAN0FJvogJxtOqFmG9k3SQAtkLCpxBHzrnKTDFAWcgAEUOpdeNfRtRxQZtP6HpBysWte6VwAbTaXpTc7rAE2Fb2ugBab5K2TeO7u11Kvnlh7wZZ5Dr3s5kLXG5DSHpybYdlvGm6AhM3+Zmso1XzL17L0tNGVZI8ua2YAxG7ZDlnjCkgQWsPWuAEih5aZNZ6AWt5qbclPpta4ACKFFsUaOSBSaKGN8diiWc9cyT6IcIYvO2GlAzIOLYk1shAzDi2ZNUpAFquW3BoJIKNK3cUaOiCD0HK1RgGo5n/ALq267tZQAQ2E1jTWsAH1VOpTWUMD1LHnmdIaCqCOxDytNSxAtaE1vTXmgBpCaxfWmAKqDK1dWWMNqFRO7M4aM0CF0NqtNSaACqG1a2usAP0XWs1vT/R0+ZR/09UwSynhHR+8vpKPw1gzbFA6J5/sIoezxgLQuik8pDXDgJQ5wPteXTnI+6GV978BKtC+ASoA+gM1yWtYaHIK6AAAAABJRU5ErkJggg==",
    "color": "#ff1d93ec",
    "name": "cuiliang.quicker",
    "contributor": "wzn556"
}
```

The JSON object has four keys(`bitmap` , `color` ,  `name`，and `contributor`). The icon mainly consists of `bitmap` and `color`. `bitmap`(white pattern at 2 in the figure) is the icon's pattern and should be pure white with a transparent background. `color` is the background color of the icon(bule background at 1 in the figure) , `name` is the name of the icon(at 3 in Figure)，`contributor` is the contributor of the icon.

![icon_view](./assets/small_icons/json/icon_view.png)

- The corresponding value for the key are as follows:

`bitmap`：Icon bitmap data, convert PNG format images (size 72 × 72 or smaller, background transparent, white pattern) to Base64 strings for use. You can use the web tool [Image to Base64 (lddgo.net)](https://www.lddgo.net/convert/imagebasesix) to complete conversion. Note to delete the previous string `data:image/png;base64,`.

`color`：The background color of the icon, transparency is not required(transparency does not take effect).

`name`： The name of the message icon. It is recommended to use the application package name as the name (for easily using application notifications forwarding) or the form `Author.Work`(for example, `cuiliang.quicker`).

> [!CAUTION]
>
> The bitmap should not be too large, or a `Android message is too big` error may occur when sending the message, and the recommended size is 72 × 72(can be slightly smaller, but not larger) . When there are too many details in the Image, the bitmap will also be too large even if the size is set to 72 × 72, the image should be compressed(loss of clarity), or use Image Trace in Illustrator to deal with the icon which can remove some of the details but keep the clarity). Oversize bitmap have no effect in [Batch Import](#Batch-Import) , but it is still recommended to reduce the bitmap volume.
>
> In some OSs(such as ColorOS), colorful bitmap can be displayed as a full color (no background color is shown), as shown below; but in AOSP(or based on AOSP), colorful bitmap is forced to be white.  Other OSs may perform differently and can be tested for feedback for me to add here.
>
> ![coloros](./assets/small_icons/json/coloros.png)
>

- The message JSON as an example:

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
                "name": "cuiliang.quicker",
    			"contributor": "wzn556"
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


# 华为推送

- 使用时将`pushType`设置为`HMS_Push`，华为推送支持所有的键值对，具体如下示例。
- 非华为/荣耀设备（即非EMUI或HarmonyOS）需下载HMS Core，并授予HMS Core关联启动权限；此外，将HMS Core设置为允许应用后台运行，并关闭电池优化，打开自启动权限。（无需使用HMS Push模块。但如果其他应用有HMS Push需求，导致需通过LSPatch对HMS Core进行优化，则必须对NotifyMe也进行优化。若使用LSPosed无须在作用域勾选NotifyMe。）
- 每个键值对的具体含义见[进阶使用](Advanced_Use_zh)。

## 示例

```json
{
    "data": {
        "to": "d-NnQPgQTYGF_JhRK6iFiB:APA91bET0S07sI1bOYBQ7FrWMBcQ53SyxnwO-ODXP19mDzku4ZijawFSQFT_LZ5cUqKPjDbd61-UBzzNiiiz_vkkYoK6jnu-zWU2qo1mDKYdy2wnjsZ99g_9j-vZ-5sm2QwNDWYAF_vh",
        "ttl": 86400,
        "priority": "normal",
        "pushType": "HMS_Push",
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



# OPPO推送

- OPPO推送仅支持有限的键值对，具体如下示例。

- 每个键值对的具体含义见[进阶使用](Advanced_Use_zh)。

- 由于OPPO推送服务自身的限制，以及尽可能的降低功耗，目前消息界面需手动刷新消息。

- OPPO推送分为国内推送和海外推送，根据设备自动识别。由于没有国内企业开发者账号，国内推送目前每天仅支持两条消息，海外推送则无限制。

- 通过token可区分国内外设备，token使用“_”符号分隔成数组。

  - 数组大小为1：属于国内；如：`b6bbd94b59cdb5df8391642c1509b7fe`；

  - 数组大小为2：第一个值为`CN`，属于国内；如：`CN_b6bbd94b59cdb5df8391642c1509b7fe`；

  - 数组大小为3：第二个值为`CN`，属于国内；如：`OPPO_CN_b6bbd94b59cdb5df8391642c1509b7fe`；

  - 其他设备为海外设备。

## 示例

```json
{
    "data": {
        "to": "OnePlus_CN_aee3e01c456cb68ba534f0d8b09341af",
        "ttl": 86400,
        "pushType": "OPPO_Push",
        "data": {
            "title": "NotifyMe！",
            "body": "This is a test message!",
            "group": "Messages",
            "subgroup": "10086",
            "bigText": false,
            "record":1
        }
    }
}
```



# 魅族推送

- 魅族推送仅支持有限的键值对，具体如下示例。
- 每个键值对的具体含义见[进阶使用](Advanced_Use_zh)。
- 由于魅族推送自身限制，`group`键值对目前仅支持应用内分类（`App/消息`界面），无法在通知栏中反映。

## 示例

```json
{
    "data": {
        "to": "OnePlus_CN_aee3e01c456cb68ba534f0d8b09341af",
        "ttl": 86400,
        "pushType": "OPPO_Push",
        "data": {
            "title": "NotifyMe！",
            "body": "This is a test message!",
            "group": "Messages",
            "subgroup": "10086",
            "bigText": false,
            "record":1
        }
    }
}
```



# 其他推送

- 如果您有国内企业开发者账号，或者有资格申请企业开发者账号（具有国内营业执照），且有意愿帮助完善NotifyMe，支持其他系统级推送（包括但不限于小米推送、VIVO推送、荣耀推送，OPPO推送国内部分等），可与开发者联系。联系方式：
  - QQ：2263199778
  - 邮箱：w13797340682@Gmail.com
  - Telegram：https://t.me/+A_95tYx7rGJlZWE1
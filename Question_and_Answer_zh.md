# 消息延迟或无法收到消息

## 推送端设置

- 将`priority`设置为`high`，即`"priority": "high"`；
- 将`ttl`设置为`86400`。

## 设备端设置

根据推送类型及设备类型具体设置。

### FCM（谷歌）

授予NotifyMe“自启动权限”。

#### ColorOS/realmeUI

- 下载[电池APP(1.2.5)](https://raw.githubusercontent.com/wzn556/NotifyMe-Tutorials/refs/heads/main/ColorOS/%E7%94%B5%E6%B1%A0_1.2.5.apk);

- 清除电池APP数据，`手机设置/应用/应用管理/电池/存储占用/清除数据`；

- 安装下载的电池APP；

- 再次清除电池APP数据。

> [!IMPORTANT]
>
> 安装前后都需要清除数据。
>
> 若此处提供的电池APP版本过低，可下载设备当前系统版本对应的氧OS，提取其中的电池APP，按此方法操作。
>

#### 国行三星

国行三星在网络无法访问Google时，会禁用FCM，防止一直重连导致耗电。解决方法包括：

- 确保设备能够正常访问Google服务；
- 刷港版系统；
- 安装HMS core，切换推送类型为`HMS（华为）`。

若有其他解决方案，欢迎反馈。

### HMS（华为）

- 非华为/荣耀设备使用HMS推送时，需要保证HMS core在后台正常运行，且HMS core能够唤醒NotifyMe，才能保证消息送达率。具体措施（任选其一即可）包括：
- 尽可能授予HMS core权限，包括但不限于，自启动权限、允许应用后台行为、关联启动权限。
- 将HMS core转化为系统应用（需root）。同样需授予上述权限。部分系统无法设置系统应用的某些权限，因此建议在授予权限后再转化为系统应用。
- 使用HMS Push保活（需xposed或lsposed等框架）。

> [!IMPORTANT]
>
> 在非华为/荣耀设备上，NotifyMe并不依赖HMS Push，但若使用HMS Push修补了HMS core，则同样需修补NotifyMe，否则签名校验不通过会导致HMS推送无法使用。

# TCL 同款电视换 Aerial 桌面：手把手操作指南

这份是把我家电视实际处理的过程整理给有类似需要的人参考。电视是 **TCL 98T5M Plus**，系统自报 `Smart TV Pro / T966D5`，Android 14，固件标识 `TCL/T966D5_4K_CN/T966D5:14/UTT2.250416.001/AU01`。电视连接家庭局域网，用 Windows 电脑通过 ADB 操作。

**先说最后结果：**我家这台电视完成桌面替换和精简后，按我的现场测试，电视能正常运行，新桌面能打开，HOME、声控、红绿快捷键能使用；待机再唤醒、正常重启、断电后重新上电也达到我的使用目的。昨晚整个操作和这些测试中，我没有遇到电视黑屏或无法进入桌面的情况。

这些是机主对本机现场测试的确认，不等于每个底层功能、每个应用及以后长期运行都经过完整测试。电视固件、软件更新后也可能出现变化。

## 一、我们要做什么

把原来有很多影视推荐、会员广告和瀑布流的 TCL 桌面，换成开源的 **Aerial TV** 桌面。保留 TCL 原厂系统、电视驱动、系统安装器、网络、声音、画质、信号源、语音及多屏互动。没有 Root，没有刷机，也没有改写系统分区。

开源项目：<https://github.com/pengchujin/aerial-tv>。本机用的是官方 **Aerial TV 2.21 standard 版**；包名是 `app.orchard.tv`。下载和安装前，请自己核对官方发布页面的版本和文件校验值。

## 二、开始之前先准备

1. 电视和 Windows 电脑接入同一个家庭网络，先看清电视当前 IP。我的电视当时是 `192.168.31.170`，你自己的电视不一定相同。
2. 在电视设置中打开开发者选项和 ADB 调试；电视出现调试授权提示时，按实际提示同意自己的电脑。具体菜单名称可能随固件不同。
3. 电脑准备 Android 官方 Platform Tools。打开 PowerShell，进入 `adb.exe` 所在目录，后面命令中的 `adb` 指这个工具。
4. 准备一个文件夹存备份。先记录默认 HOME、已停用的应用、红绿蓝快捷键设置；同时确认电视网络和遥控器可用。
5. 不要一开始就停用原厂桌面。一定先安装新桌面、实际打开、设置 HOME、验证遥控器，确认有可用的恢复入口后，再考虑下一步。

电脑连接并核对设备：

```powershell
adb connect 电视IP:5555
adb devices -l
adb -s 电视IP:5555 shell getprop ro.product.model
adb -s 电视IP:5555 shell getprop ro.build.fingerprint
```

把 `电视IP` 换成实际地址。`devices` 里目标应显示 `device`；如果是 `unauthorized`，先在电视上完成授权。不要把命令发给另一台电视。

## 三、先把原来状态记下来

下面的例子是保存**操作前的记录**，不是修改电视：

```powershell
adb -s 电视IP:5555 shell pm list packages -d --user 0 > disabled_before.txt
adb -s 电视IP:5555 shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME > home_before.txt
adb -s 电视IP:5555 shell settings get global custom_key1 > red_key_before.txt
adb -s 电视IP:5555 shell settings get global custom_key2 > green_key_before.txt
```

这些是我家电视用到的检查方式。按键配置是设备自己的私人设置；如果不同固件读取不到，不能凭空填别人的值。也要记下电视原来关闭了哪些软件，回滚时不能把原本关闭的项目无条件全部开启。

## 四、下载并安装 Aerial

1. 从项目官方发布页面下载适合电视的 APK。本机当时使用 **2.21 standard 版**，其 SHA-256 是 `81b69c392e43efa24845e13aad2668d3315a110615a4bb2e51d4a69d177b8dd3`；其他版本不能拿这个值套用。
2. 本机最初尝试用 `adb install` 安装，系统返回 `INSTALL_FAILED_VERIFICATION_FAILURE`，没有安装成功。
3. 随后使用 TCL 自带的**多屏互动**推送安装，并在电视屏幕上确认安装。最终系统记录的安装来源是 `com.tcl.MultiScreenInteraction_TV`。
4. 本机当时还针对 `app.orchard.tv` 做过一次**临时单应用安装例外**：原始安装策略的 `launcherStrategy` 原本启用、包列表为空；临时只加 Aerial 包名。安装结束后，安装策略和缓存都对照备份恢复了原样。

**这个安装例外不是一个能在所有 TCL 电视上安全照搬的固定命令。**如果同款电视的多屏互动就能正常安装，无需做这一步；如果仍被校验拒绝，应先保存本机安装策略和缓存、确认具备逐项恢复能力，再由熟悉该固件的人判断。不能因为安装失败就关闭系统安装器、照搬其他电视的完整策略或强行修改系统分区。

本机安装后用下面方式核对包是否存在：

```powershell
adb -s 电视IP:5555 shell pm list packages app.orchard.tv
adb -s 电视IP:5555 shell dumpsys package app.orchard.tv
```

然后在电视上打开 Aerial，先确认遥控器方向键和确认键可以使用。

## 五、设置成 HOME 桌面

确认 Aerial 已安装并能正常打开后，在电脑执行：

```powershell
adb -s 电视IP:5555 shell cmd package set-home-activity --user 0 app.orchard.tv/.MainActivity
adb -s 电视IP:5555 shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
```

再拿遥控器按 HOME。我的电视当时可以回到 Aerial。此时先测试电视设置、声音、网络、语音、信号源和你常用的应用。不要为了追求一次性清理，马上停掉所有原厂服务。

## 六、按需要停用不用的项目

我家电视按照自己的需求，停用了下列包。每条命令都是对**当前用户**执行 `disable-user`；这不是删除系统分区中的文件。其他人的使用习惯不同，尤其原厂媒体中心、应用商店和天气，可能仍然需要。

```powershell
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.ffeducation
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.ffkaraoke
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.bootadservice
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.c2dm.client
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.wholenetsearch
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.common.weather
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.appreciate.art
```

后来我又根据自己的需求停用了：

```powershell
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.playskill
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.appmarket2
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.usercenter
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.t_solo
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.tvsmartalbum
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.ui_mediaCenter
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.tliveplay
adb -s 电视IP:5555 shell pm disable-user --user 0 com.kookong.tvplus
```

上面依次涉及玩机技巧、应用商店、用户中心、蓝牙单独听、智能相册、媒体中心、有线频道或机顶盒设置相关项目。本机曾确认声控和彩键正常，但不代表这些包没有其他关联。停用后立即测试自己的需求；需要恢复**原来启用**的某个包时，将对应命令的 `disable-user` 改成 `enable`，并核对系统返回结果。

## 七、原厂桌面与十分钟恢复测试

我在确认 Aerial 正常后，才测试停用原厂桌面 `com.tcl.cyberui`。第一次测试前，曾在电视中安排一个约十分钟后尝试恢复的任务；现场观察无问题后又做了待机和启动测试，最后把临时任务撤掉，让原厂桌面维持停用。

最终停用命令是：

```powershell
adb -s 电视IP:5555 shell pm disable-user --user 0 com.tcl.cyberui
```

十分钟任务只是当时的临时保护措施，**不是保险箱**：它可能因为电视重启、断电、进程被终止或固件限制而失效。没有完整备份、不能恢复原厂桌面、ADB 在重启后不能可靠连接时，不应依靠它贸然停用 HOME。

如果 ADB 还能连接，需要恢复原厂桌面，本机的恢复顺序是：

```powershell
adb -s 电视IP:5555 shell pm enable --user 0 com.tcl.cyberui
adb -s 电视IP:5555 shell cmd package set-home-activity --user 0 com.tcl.cyberui/.MainActivity
adb -s 电视IP:5555 shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
```

然后按 HOME 看原厂桌面是否回来。ADB 连不上时，这几条命令不能远程执行；也不能保证机械键或遥控器在任何故障下都能恢复。恢复出厂可能删除用户数据，不应当作无损回滚。

## 八、TCL 影视包的额外处理

`com.tcl.vod` 一开始也停用过，但我家电视重启后检查时，它曾再次出现进程。后来先备份了本机 APK 和状态，再对当前用户执行保留数据的移除：

```powershell
adb -s 电视IP:5555 shell pm uninstall -k --user 0 com.tcl.vod
```

这一步比普通停用更进一步，但仍不是删除系统分区的 APK。我家电视后来检查过可使用 `cmd package install-existing --user 0 com.tcl.vod` 恢复当前用户的安装状态，之后按需要重新启用或停用。

这项可能影响原厂影视及关联功能，不需要的人才考虑操作；也不能保证其他固件能用相同方式恢复。

## 九、更新、快捷键和最后测试

本机还停用了 `com.tcl.versionUpdateApp`、`com.snm.upgrade` 两个更新相关包。不能因此保证所有自动更新都已关闭，手动 OTA 等也可能受影响；长期不更新要考虑安全风险。

过程中红键和绿键曾跳回设置页。对照操作前备份，发现本机的快捷键执行配置变空，恢复本机自己的原始配置后，我实测红键打开 YouTube、绿键打开网易爆米花正常。不能确定是谁清空配置，也不能直接写入其他电视。

完成后，我实际检查了 HOME、新桌面、语音、红绿键，并进行了待机唤醒、正常重启和断电后重新上电测试。**我家电视在这些测试中没有发生黑屏，最终能正常运行。**这不等于 HDMI-CEC、所有画质模式、所有 USB 应用以及每次未来固件更新都已测试通过。

内存数值会随缓存和后台任务变化；我们当时观察到的快照差异不是严格对照，不能承诺换桌面以后一定大幅释放内存。用户层停用也不等于回收系统分区的全部空间。

## 十、回滚资料在哪里

我自己的回滚资料在同一个总文件夹的 `02_本机私人回滚资料` 中，包括操作记录、原厂桌面恢复说明、本机快捷键配置备份和 APK。那里面有本机私人配置及厂商文件，**不建议公开分享**；回滚包也不是完整固件或整机系统镜像。

**以上是我家这台 TCL 98T5M Plus 的实际经过。最好只作为相同型号、相同机芯和固件的参考；即使完全同款，也不保证一定成功。其他型号或固件的权限、依赖和恢复方式可能不同，照做有失去桌面或 ADB 恢复能力的风险。**

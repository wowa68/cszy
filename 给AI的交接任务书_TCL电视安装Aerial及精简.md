# 给 WorkBuddy / Codex 等 AI：TCL 电视更换 Aerial 桌面交接任务书

这份文件可直接发给另一个具备电脑与 ADB 操作能力的 AI。它既是一次成功案例的记录，也是对后续操作顺序的说明；**读取本文件不代表电视主人自动授权你修改另一台电视**。先确认用户授权及实际目标设备，未知情况不要照抄本机设置。

## 1. 案例目标与最终结果

机主希望保留 TCL 原厂底层系统、信号源、网络、声控、遥控器和常用应用，减少原厂桌面的商业推荐，改用开源 Aerial TV 桌面。无需 Root、刷机或改写系统分区。

**机主事后确认：**本机最终系统成功运行；昨晚操作过程中未出现黑屏等意外，Aerial 桌面可用；待机唤醒、正常重启、断电后重新上电达到机主的使用目的。HOME、声控、红绿快捷键也曾由机主实测正常。

证据边界：系统日志曾直接记录 Aerial 作为 HOME、原厂桌面停用后的普通重启，ADB 恢复连接；待机和物理断电结果来自机主现场确认。不能由此推断所有 HDMI/CEC、投屏、音画模式、应用安装或未来固件更新都经过测试。

## 2. 参考电视与环境

- 商品型号由机主确认：TCL 98T5M Plus，灵控 3.0。
- 系统自报：`Smart TV Pro`，设备 `T966D5`，Android 14，API 34，32 位 `armeabi-v7a`。
- 当时 build fingerprint：`TCL/T966D5_4K_CN/T966D5:14/UTT2.250416.001/AU01:user/release-keys`。
- 当时电视 IP `192.168.31.170:5555`；IP 会改变，**不是后续操作的固定目标**。
- Windows 参考 ADB：`C:\Users\mwl07\AppData\Local\Android\CodexPlatformTools\platform-tools\adb.exe`；其他机器请定位自己的官方 ADB。
- 成功的桌面：开源 [Aerial TV](https://github.com/pengchujin/aerial-tv) 2.21 standard，包 `app.orchard.tv`，HOME `app.orchard.tv/.MainActivity`；当时 APK SHA-256 `81b69c392e43efa24845e13aad2668d3315a110615a4bb2e51d4a69d177b8dd3`。这个摘要只对应该版本和文件。

**适配边界：**最好相同型号、机芯和固件也要重新核对；同型号不能保证相同软件包、功能依赖或成功。不能拿外部论坛的停用清单当本机兼容证明。

## 3. 本案例发生的关键事件：不要遗漏

1. 先用 ADB 直接安装 Aerial standard，返回 `INSTALL_FAILED_VERIFICATION_FAILURE`。对本机该次 standard 安装，日志显示厂商 verifier 因桌面签名校验拒绝；这不是所有机型和所有 APK 的通用结论。
2. 随后对 **Aerial 单包**做过临时安装例外，并用 TCL 官方**多屏互动**推送 APK，机主在电视上确认安装。完成后把例外策略和相关缓存恢复为改动前状态；系统包记录的 installer 是 `com.tcl.MultiScreenInteraction_TV`。因此不能把这次成功简化为“多屏互动必然能安装”。
3. 原始 `InstallConfig` 中 `launcherStrategy` 为启用，`packages` 为空；本机临时版本只增加 `app.orchard.tv`。恢复时比对了数据库值和 FeatureCache，必要时重启以使缓存恢复。**这是设备专有记录，不是可直接复制到其他电视的写入模板。**
4. 设置 Aerial 为默认 HOME，测试按 HOME 进入 Aerial。后来才测试停用 `com.tcl.cyberui` 原厂桌面。
5. 临时使用过一个约 10 分钟后重新启用原厂桌面的电视本机任务；验证后该任务已撤除。任务可能因重启、断电或进程停止失效，不是可靠的脱机恢复承诺。
6. 红绿实体快捷键一度只进入配置页。对照设备自己的备份发现 `custom_key1`、`custom_key2` 的执行配置曾变空；恢复本机原始值后机主确认红键 YouTube、绿键网易爆米花可用。没有证据说明哪个操作清空了它们，不要套用别人的值。
7. `com.tcl.vod` 曾在禁用后重现进程，最后备份后使用 `pm uninstall -k --user 0 com.tcl.vod`；该操作只移除当前用户的安装状态，保留数据，不是删除系统分区 APK。本机曾验证 `cmd package install-existing --user 0 com.tcl.vod` 可恢复用户安装。
8. 本机曾停用 `com.tcl.versionUpdateApp`、`com.snm.upgrade` 以及应用商店；不能因此断言所有自动更新均被关闭，手动更新也可能受到影响。

## 4. 实施边界和保护对象

先确认目标电视和机主期望保留的功能。不要触碰其他电视、路由器配置或用户账号。禁止 Root、刷机、修改系统分区、恢复出厂或清除应用数据；禁止停用 Android 系统安装器。不要默认停用语音、`com.tcl.ttvs`、`com.tcl.walleve`、`com.tcl.tvinput`、`com.tcl.tv`、`com.tcl.settings`、`com.tcl.common.shortcutmenu`、多屏互动、网络、音画、蓝牙、系统界面和 YouTube 等保护对象。

对任何需要写入安装安全策略的操作：先证明用户授权、固件匹配、只针对目标 APK、保存原值并具备可执行回滚；遇到权限拒绝或平台安全检查时不得绕过。策略和缓存的语义与本案例不同或不能验证恢复时，停止该安装路径，保留原厂 HOME。

## 5. 执行顺序和检查点

### 5.1 建立只读基线

定位当前电视 IP 和 ADB，`adb devices -l` 确认目标显示 `device`；用 `getprop ro.product.model`、`getprop ro.build.fingerprint`、`getprop ro.build.version.release` 核对设备。授权提示由用户或已授权的正规 UI 完成，不能猜密码或绕过认证。

记录：`pm list packages -d --user 0`、系统和用户包清单、默认 HOME（`cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME`）、需要处理包的当前状态、ADB 当前连接方式、快捷键原始值与时间。只备份所需信息，保护隐私。验证恢复途径；如果不能可靠恢复，不要停用唯一可用桌面。

### 5.2 安装并验证新桌面

从项目可信来源下载与电视 CPU ABI 匹配的官方版本，核验版本、签名/摘要和包名；先尝试系统允许的正常安装渠道。若出现本案例那样的校验失败，按第 3、4 节检查；不可声称所有电视用同一策略修改一定成功。

安装后核验 `pm list packages app.orchard.tv` 和 `dumpsys package app.orchard.tv`，确认是目标版本；实际启动 Aerial 并让用户确认遥控方向键和确认键正常。若安装策略做过有授权的临时修改，安装后逐值恢复**该设备自己的**原始配置和缓存，重新读取确认。

### 5.3 修改 HOME 并验收

本机命令：`adb -s <目标IP>:5555 shell cmd package set-home-activity --user 0 app.orchard.tv/.MainActivity`。执行后重新 resolve HOME、实际按 HOME，并验证桌面能打开、设置及常用应用能进入。保留原厂桌面，直到上述都成立。

### 5.4 精简必须根据用户选择

本机实际禁用过以下当前用户包：

- 教育、K 歌、广告及推荐相关：`com.tcl.ffeducation`、`com.tcl.ffkaraoke`、`com.tcl.bootadservice`、`com.tcl.c2dm.client`、`com.tcl.wholenetsearch`、`com.tcl.common.weather`、`com.tcl.appreciate.art`。
- 用户主动不需要的其他入口：`com.tcl.playskill`、`com.tcl.appmarket2`、`com.tcl.usercenter`、`com.tcl.t_solo`、`com.tcl.tvsmartalbum`、`com.tcl.ui_mediaCenter`、`com.tcl.tliveplay`、`com.kookong.tvplus`。
- 原厂桌面 `com.tcl.cyberui`；更新相关 `com.tcl.versionUpdateApp`、`com.snm.upgrade`。
- `com.tcl.vod` 最终是保留数据的用户级移除，操作不同于 disable。

上面是**历史记录，不是通用安全白名单**。逐项查目标设备是否存在、当前状态、用户是否需要以及可能依赖；例如媒体中心可能承载 USB 播放，应用商店和更新服务可能影响安装或升级，用户中心可能与账号/语音关联。只执行明确授权的项目，并记录每项 before/after 与返回值；发生回归先恢复相关项。不能仅凭包名、进程数量或 CPU 数值断定安全。

### 5.5 原桌面、持久化与测试

仅在 Aerial 可用、HOME 生效、原厂恢复方式和 ADB 连接都已核实，且机主授权后，考虑 `pm disable-user --user 0 com.tcl.cyberui`。先备份当前状态。十分钟恢复任务只能辅助测试，不能替代独立可靠恢复；重启或断电可能让它消失。

在授权条件下实际测试：HOME、上下左右及确认、原厂设置、声控、红绿蓝键、HDMI 信号源、音画输出、网络、多屏互动、第三方应用安装及 YouTube；再测试待机、正常重启和断电后上电，并核查 HOME、ADB 及停用状态。未测的项目写未测，不能因为程序退出码是 0 就声称通过。保留断电和系统更新可能改变配置的风险。

## 6. 本机回滚逻辑

优先恢复必要功能，而非重置整台电视。若 ADB 可连，原厂桌面恢复顺序为：

```text
adb -s <目标IP>:5555 shell pm enable --user 0 com.tcl.cyberui
adb -s <目标IP>:5555 shell cmd package set-home-activity --user 0 com.tcl.cyberui/.MainActivity
adb -s <目标IP>:5555 shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
```

再按 HOME 确认。其他包只恢复**本次变更且原来启用**的项目：`pm enable --user 0 <包名>`。如果用户级移除了影视包，系统分区原包仍在时先尝试 `cmd package install-existing --user 0 com.tcl.vod`，再按本机原状态启用或禁用。更新服务恢复后可能重新自动检查更新。

彩键只允许恢复当前设备自己事前保存的值；在没有备份或含义不清楚时不要写入。安装策略恢复必须使用该设备自己的 before 值并检查缓存；不能用这台电视的 JSON 覆盖其他电视。ADB 不可连接时不要承诺命令仍能执行；本资料也不是完整系统固件。

## 7. 本案例原始证据与附件

如果你正在原 Windows 电脑上，可只读查看：

- `C:\AI-Review\TCL-98T5M-Plus\Aerial_尝试\结果.md`：安装失败、多屏互动及最终安装记录。
- 同目录 `install_policy_20261128_020016.json`：本机策略 before/临时 after；`restore_policy.py` 是**针对当时本机状态**的脚本，只可阅读，不能直接在其他电视执行。
- 同目录 `tcast-push-review.py`：多屏互动推送协议参考。其文件内对其他机型/guard 包的泛化陈述未在本机完整证明。
- `C:\AI-Review\TCL-98T5M-Plus\Aerial_持久化\彩键与天气排查.md`：快捷键证据。
- `C:\AI-Review\TCL-98T5M-Plus\25_当前电视状态持久化检查.md` 与 `VOD_启动排查\执行记录.md`：历史状态快照。
- 随教程总目录的 `02_本机私人回滚资料` 包含本机按键配置及厂商 APK，含私有信息，不适合直接公开分享；其他 AI 不在这台电脑上时，上述绝对路径可能不可访问。

输出时区分：实际设备读到的状态、机主亲自确认的测试、推断、失败及未测试。不可把服务器脚本正常运行、APK 安装成功、某一次启动或本文件中的案例，当作目标设备完整验收。

**最后再次强调：以上是本机实测成功的经验。最好只作为 TCL 98T5M Plus 且机芯和固件相同设备的参考；即使同款也不保证一定适用，更不保证停用原厂桌面后永远不会黑屏。**

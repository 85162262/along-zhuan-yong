# 阿龙专用 · 极核智行 + CarWithin 整合版

极核（ZEEHO）AE5i Pro 车主的自用 iOS 客户端：以「极核智行」为主干，第二页替换为 CarWithin 接收端，原投屏模块整套移除，其余三页保持原样。

- 工程：`JiheDrive`（XcodeGen 生成 xcodeproj，`project.yml` 是唯一来源）
- 系统：iOS 16.7 起，仅 iPhone，竖屏
- 包名：`com.liruixin.jihedrive`，显示名 `极核智行`
- 版本：1.1（build 200）

## 四个页面

| 页码 | 页面 | 状态 | 说明 |
|---|---|---|---|
| 1 | 车辆 | 原样 | 主视觉、电量玻璃卡、开解锁/寻车/开坐垫、电池胎压、3D 看车、背景设置 |
| 2 | CarWithin | 替换 | 同机 CarPlay → 极核 6.2 寸仪表（1024×480 H.264），v10 音频配置、BMS 卡片叠加、全屏退出按钮 |
| 3 | 骑行 | 原样 | 里程概览、轨迹列表与回放 |
| 4 | 我的 | 原样 | 账号、车辆管理、背景、关于、退出 |

原「投屏」页的 `MirrorView`、`CarPlayMirror`、`ZeehoMirror`、`JiheDriveMirror` 广播扩展已全部删除，仓库中不再包含对应源码与构建目标。

## 第二页 CarWithin 关键配置

- 音频：`audioEnabled = true`，删除 media 音频格式，启用 A2DP 允许与抢回；公告通道 6 次 × 2 秒，失败后 60 秒重试
- 画面：拉帧式 PXC 协议，1024×480 @25fps / 2.5Mbps / Baseline，首帧 IDR
- BMS：ANT 蓝牙读取，叠加到 `Zeeho62Legacy` 管线的每一帧（手机端与仪表端同时可见），压差/电流/功率同卡显示
- 全屏：退出按钮无条件创建，不再依赖车机返回键上报
- 网络：`TDS_WIFI_NAME_DETECTION = NO`，SSID 日志 + 容错预检；Wi-Fi 密码按 SSID 记忆
- 身份：`certificate.p7b / leaf.cer / private.x963` 随包放在 app 根目录

## 目录

```
JiheDrive/
  App/                     JiheDriveApp / RootView / MainTabView / CarWithinTabView
  CarWithin/               CarWithin 界面层（ReceiverViewController 等）
  CarWithinCore/           TDSCarKitCore、Crypto C 源码、传输与 ikcp
  Core/                    Theme、Design、Personalization、Models、AppModel、ZeehoClient
  Features/                Login / Vehicle / Map / Ride / Settings
JiheDriveWidget/           桌面小组件（唯一保留的扩展）
```

## 构建

仓库内 `source.zip` 是完整源码包，`.github/workflows/build-along.yml` 在 `macos-15-intel` 上解压、`xcodegen generate`、`xcodebuild`（`CODE_SIGNING_ALLOWED=NO`），产出 `ALong-unsigned.ipa`。

- Actions：`https://github.com/l85162262-lab/along-zhuan-yong/actions/workflows/build-along.yml`
- 产物结构：`Payload/JiheDrive.app`
- 本地安装：Windows 用 [Sideloadly](https://sideloadly.io/) 自签，免费证书 7 天

修改源码后重新打包：在工程根目录执行 `tar -a -c -f source.zip --exclude source.zip --exclude build-workflow.yml .`，覆盖仓库内 `source.zip`，再手动触发 workflow。所有文件名保持 ASCII，否则 macOS 解压会失败。

## 已知事项

- 免费证书签名下 `com.apple.developer.networking.wifi-info` 不生效，SSID 读取回退为日志与手动输入
- 第二页为 UIKit 控制器嵌入 SwiftUI 分页，底部悬浮导航可能遮住 CarWithin 最底部控件
- 车锁指令方向、地图坐标基准等原项目待办未改动

## 免责

非官方客户端，接口与投屏协议随时可能变更；仅供个人自用，不要分发或商用。

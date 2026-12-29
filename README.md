# ADB 远程异地组网（PC 调试工具 + Android 车机客户端）

基于 EasyTier 的异地 ADB 调试方案：车机以**纯穿透模式（no_tun）**加入 EasyTier 虚拟网络并开放本地无线 ADB，
PC 端内置 EasyTier 核心（no_tun + 端口转发）把 `127.0.0.1:15555` 转发到车机虚拟 IP 的 `5555`，
再通过内置 adb 连接、内置 scrcpy 实时画面操作车机。**两端均无需公网 IP、无需路由器端口映射。**

```
┌─────────────────────── PC（Windows）───────────────────────┐        ┌────────────── 车机（Android）──────────────┐
│ AdbDebugTool.exe（单文件，内置 Python 运行时）               │        │ ADB远程异地组网.apk                        │
│  ├─ adb.exe（内置）                                        │        │  ├─ libeasytier_android_jni.so（EasyTier） │
│  ├─ scrcpy 5.2（内置）─── 实时画面/多屏/鼠标点击控制         │  Easy  │  ├─ 本地 HTTP 配置页（扫码填写）           │
│  └─ easytier-core + cli（内置，no_tun + 端口转发）          │◀──────▶│  ├─ 无线 ADB 开启（德赛指令序列）          │
│     127.0.0.1:15555 ──端口转发──▶ 车机虚拟IP:5555            │  Tier  │  └─ 二维码（手机扫码配置）                 │
└─────────────────────────────────────────────────────────────┘        └────────────────────────────────────────────┘
```

![](1.png)
![防骗提醒哈弗益达冒充王忘杰骗钱](防骗提醒哈弗益达冒充王忘杰骗钱.jpg)

## 目录结构

```
pc/                                  PC 端（Python + PyInstaller 打包为单文件 exe）
├─ app.py                            主程序：Fluent 11 自绘 GUI（Win32 + GDI+）
├─ adb_core.py                       内置 adb 查找、设备枚举/清理离线、多屏解析、截图、输入注入
├─ easytier_core.py                  内置 EasyTier 封装：TOML 生成、启动核心、easytier-cli 在线节点查询
├─ icon_data.py / relay_icon.ico     图标资源
├─ version_info.txt                  exe 版本信息（v2.0）
├─ AdbDebugTool.spec                 PyInstaller 打包配置
└─ tools/                            随包内置的第三方二进制（构建/运行依赖）
   ├─ adb/                           adb.exe + AdbWinApi.dll + AdbWinUsbApi.dll
   ├─ scrcpy/                        scrcpy 5.2（scrcpy.exe / scrcpy-server / FFmpeg+SDL DLL）
   └─ easytier/                      easytier-core.exe / easytier-cli.exe / wintun.dll / Packet.dll / WinDivert64.sys

android/                            Android 车机客户端（Gradle 工程）
├─ build.gradle / settings.gradle / gradle.properties
├─ local.properties.example        复制为 local.properties 并填写本机 Android SDK 路径
├─ make_icon.py                     应用图标生成脚本（Pillow）
└─ app/
   ├─ build.gradle                  minSdk 24 / targetSdk 28 / versionName 2.0
   ├─ keystore/platform.p12         AOSP 公共平台测试密钥（仅自测签名用，正式发布请替换）
   └─ src/main/
      ├─ AndroidManifest.xml
      ├─ java/com/adb/relay/
      │   ├─ MainActivity.java      车机界面（左右分栏 + 二维码 + 手动配置）
      │   ├─ EasyTierService.java   前台服务：EasyTier no_tun 核心、自动无线 ADB、配置 HTTP 服务
      │   ├─ EasyTierConfig.java    Prefs → EasyTier TOML；collectNetworkInfos 状态解析
      │   ├─ ConfigServer.java      0.0.0.0:18080 内嵌 HTTP：手机配置页 /save /status（随机 token）
      │   ├─ QrCodeUtil.java        ZXing 生成配置二维码
      │   ├─ AdbEnabler.java        德赛车机无线 ADB 开启指令序列
      │   ├─ BootReceiver.java      开机自启
      │   ├─ Prefs.java             配置持久化
      │   ├─ NetUtil.java           IP 获取（Wi-Fi 优先）
      │   └─ Shell.java             命令执行封装
      ├─ java/com/easytier/jni/      EasyTier JNI 符号声明（EasyTierJNI / ConfigServerEventCallback）
      ├─ jniLibs/{arm64-v8a,x86_64}/libeasytier_android_jni.so
      └─ res/                        布局、iOS 风格 drawable、字符串、图标
```

## 快速使用

### 1. 车机端（APK）
1. 安装 APK，打开后右侧二维码用于**手机扫码填写配置**（同一局域网）。
2. 扫码页填写：网络名称、网络密钥、车机固定虚拟 IP（默认 `10.144.144.10`，可不勾选「自动虚拟 IP」）。
3. 也可在车机界面左侧直接手动填写并点「保存配置」。
4. 打开「自动组网」「自动无线 ADB」后，会以后台服务常驻运行；界面状态显示「穿透已连接 · N 个节点」。

### 2. PC 端（AdbDebugTool.exe）
1. 打开 exe（单文件，无需安装 Python / adb / scrcpy / EasyTier）。
2. 右下「EasyTier 组网（内置）」填写**与车机相同的网络名称、密钥、车机虚拟 IP**；
   「节点设置」为多行输入框，默认内置 8 个公共节点，每行一个，可增删修改。
3. 点「启动组网」→ 自动 `adb connect 127.0.0.1:15555` → 设备列表出现 `127.0.0.1:15555`。
4. 左侧「屏幕」勾选一块或多块屏（多屏同显），默认自动弹出 **scrcpy 实时画面**窗口；
   右键=返回、滚轮=滑动，直接在 scrcpy 窗口内点击/拖动操作。
5. 「截图预览」切到工具内低帧率预览（按钮变为「关闭预览」，点击恢复实时画面）；
   「刷新设备」会清除离线设备。
6. 下方「在线节点」实时显示客户端 / 服务器 / 本机（来自内置 easytier-cli，每 2.5s 刷新）。

## 从源码构建

### PC 端（Windows）
```bat
cd pc
pip install pyinstaller
python -m PyInstaller --noconfirm --onefile --windowed --name AdbDebugTool ^
  --icon relay_icon.ico --version-file version_info.txt ^
  --add-binary "tools\adb\adb.exe;adb" ^
  --add-binary "tools\adb\AdbWinApi.dll;adb" ^
  --add-binary "tools\adb\AdbWinUsbApi.dll;adb" ^
  --add-data "tools\scrcpy;scrcpy" --add-data "tools\easytier;easytier" app.py
```
或直接 `pyinstaller AdbDebugTool.spec`（产物在 `dist\AdbDebugTool.exe`）。
源码运行：`python app.py`（需 tools 目录与 Python 3.9+）。

### Android 端
1. 复制 `android\local.properties.example` 为 `local.properties`，把 `sdk.dir` 改为本机 Android SDK 路径
   （需要 Android SDK Platform 28 与 Build-Tools 33.0.2；如路径不同可改 `app/build.gradle` 的 `buildToolsVersion`）。
2. 用 Gradle 7.x 执行 `assembleDebug` 或 `assembleRelease`
   （`assembleRelease` 使用 `app/keystore/platform.p12` 的 AOSP 测试平台密钥签名，口令 `android`；
   正式发布请替换为自己的 keystore）。
3. 产物：`app/build/outputs/apk/release/AdbRelayClient-release.apk`。

## 网络与安全说明
- 车机端使用 EasyTier `no_tun = true`（穿透模式，**不创建 VPN/TUN，无需系统 VPN 授权**）：
  发往车机虚拟 IP 的 TCP 连接由 EasyTier 用户态数据面转发到本机 `127.0.0.1` 对应端口（`5555` 即 adbd）。
- PC 端同样 `no_tun = true` + `[[port_forward]]`（`127.0.0.1:15555 → 车机虚拟IP:5555`），免管理员权限、无需虚拟网卡。
- 配置二维码只携带 `车机局域网 IP:18080` 与一次性随机 token；HTTP 服务只监听局域网，仅接受带正确 token 的保存请求。
- 两端内置相同的 8 个 EasyTier 公共节点（见 `Prefs.DEFAULT_PEERS` / `easytier_core.DEFAULT_PEERS`），
  可通过车机端或 PC 端「节点设置」替换为自建节点。

## 第三方组件与许可
| 组件 | 版本 | 用途 | 许可 |
|---|---|---|---|
| EasyTier | 2.7.2 | 虚拟组网核心（Windows 版 `easytier-core/cli`.exe；Android 版 `libeasytier_android_jni.so`） | LGPL-3.0 |
| scrcpy | 5.2 | 实时画面 / 多屏投屏 / 输入控制 | Apache-2.0 |
| Android platform-tools (adb) | 37.0.1 | ADB 调试 | Apache-2.0 |
| ZXing core | 3.5.3 | 二维码生成 | Apache-2.0 |
| FFmpeg 运行库（scrcpy 附带） | LGPL | 视频解码 | LGPL |

打包分发时请保留各组件原有许可文件（`pc/tools/scrcpy/LICENSE.txt` 等）。

## 已知限制
- Android 端 `minSdk 24`（Android 7.0+）；已按 x86_64 模拟器与 arm64 真机验证。
- 部分车机的无线 ADB 开启依赖德赛（Desay）指令序列（`AdbEnabler.java`），其他平台可能需自行适配。
- 部分「叠加屏 / 虚拟屏」无独立物理显示 ID，仅支持 scrcpy 实时画面，截图预览不显示。
- EasyTier 公共节点可用性受第三方节点影响，建议生产环境使用自建节点。

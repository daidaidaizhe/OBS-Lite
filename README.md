# OBS-Lite

OBS-Lite 是一个面向 Windows 的轻量录屏工具，用最小操作完成：

`屏幕捕获 -> 视频编码 -> 麦克风录制 -> 音视频合成`

它不包含直播、场景、滤镜、混音、转场等功能，只专注于把屏幕和麦克风声音录制成一个视频文件。

## 下载

请前往 [GitHub Releases](https://github.com/daidaidaizhe/OBS-Lite/releases/latest) 下载最新版 `OBS-Lite.exe`。

当前版本：`v1.0.0`

文件：`OBS-Lite.exe`

SHA-256：

```text
82fccb3bd8ab015e540a64fc40eeaf359c4abb7bd5f51fa245bd13b6793b50af
```

在下载目录打开 PowerShell，可以验证文件：

```powershell
Get-FileHash .\OBS-Lite.exe -Algorithm SHA256
```

只有计算出的哈希与上面完全一致时，才应继续运行。

## 系统要求

- Windows 10 或 Windows 11
- 64 位系统
- 麦克风输入设备（只在启用语音录制时需要）

程序已经打包 Python 运行环境和所需组件，不需要单独安装 Python、OpenCV 或 FFmpeg。

## 使用

1. 运行 `OBS-Lite.exe`。
2. 选择帧率、捕获源和保存目录。
3. 按需启用麦克风语音并选择输入设备。
4. 点击“开始录制”。
5. 点击“停止录制”，等待视频合成完成。

默认保存目录是当前用户的 `Videos/OBS-Lite`。

## 功能

- 支持全部显示器和单个显示器捕获
- 支持 10、15、20、24、30 FPS
- 支持麦克风设备选择
- 音频不可用时仍可保留无声视频
- 自动生成带时间戳的文件名
- 支持命令行定时录制
- 不需要管理员权限

## 当前限制

- 只录制麦克风，不录制系统声音
- 没有录制预览、暂停、场景、滤镜或直播功能
- 视频编码优先使用 OpenCV 可用编码器，不保证所有播放器都使用 H.264
- 高分辨率、高帧率或长时间录制可能受 CPU 性能影响

## 隐私与网络

- 录屏和录音内容只保存在本机。
- 程序不会上传录制文件。
- 主程序未包含账号、遥测或远程上传功能。
- 程序需要屏幕捕获和麦克风权限。

## Windows 安全提示

当前版本没有 Authenticode 数字签名，Windows SmartScreen 可能显示“未知发布者”或阻止首次运行。

这不是 Microsoft Store 签名版本。请只从本仓库的 GitHub Releases 下载，并先核对 SHA-256。不要为了运行程序而关闭 Windows Defender 或 Smart App Control。

后续版本建立可信代码签名后，这里会更新验证方式。

## 命令行

录制 5 秒：

```powershell
.\OBS-Lite.exe --cli --seconds 5
```

录制 10 秒、30 FPS、只录无声视频：

```powershell
.\OBS-Lite.exe --cli --seconds 10 --fps 30 --no-audio
```

指定输出文件：

```powershell
.\OBS-Lite.exe --cli --seconds 10 --out "$env:USERPROFILE\Videos\demo.mp4"
```

查看全部参数：

```powershell
.\OBS-Lite.exe --help
```

## 发布说明

本仓库当前用于发布编译后的 Windows 程序。仓库本身不包含 `obs_lite.py` 源码，也未授予源码再分发许可。

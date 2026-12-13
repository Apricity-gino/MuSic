<p align="center"><img src="assets/icon.png" width="88" height="88" alt="MuSic"></p>
<h1 align="center">MuSic</h1>

<p align="center">在 Windows 和 Mac 上听本地音乐、整理歌单、看同步歌词。</p>
<p align="center">
  <a href="https://github.com/Apricity-gino/MuSic/releases/download/v0.1.0/MuSic-Setup-0.1.0-win-x64.exe"><strong>下载 Windows 版</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Apricity-gino/MuSic/releases/download/v0.1.0/MuSic-0.1.0-mac-arm64.dmg"><strong>下载 Mac 版</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Apricity-gino/MuSic/releases/latest">版本说明</a>
</p>

<p align="center">
  <img width="49%" src="assets/library.png" alt="MuSic 音乐库">
  <img width="49%" src="assets/lyrics.png" alt="MuSic 展开播放器与同步歌词">
  <br><sub>音乐库与同步歌词界面 · 图中曲目为演示内容，安装包不含音乐。</sub>
</p>

## 安装 v0.1.0

| 系统 | 安装包 | 安装方式 |
| --- | --- | --- |
| Windows x64 | [EXE 安装程序](https://github.com/Apricity-gino/MuSic/releases/download/v0.1.0/MuSic-Setup-0.1.0-win-x64.exe) | 运行安装程序，按提示完成安装，再从开始菜单打开 MuSic。 |
| macOS 14 及以上，Apple 芯片（M 系列） | [DMG 磁盘映像](https://github.com/Apricity-gino/MuSic/releases/download/v0.1.0/MuSic-0.1.0-mac-arm64.dmg) | 打开磁盘映像，将 MuSic 拖进 Applications，再从“应用程序”打开。 |

本版 Windows 安装包未签名，Mac 版采用临时签名，未经 Apple 公证。首次打开时系统可能提示无法验证开发者。请从本仓库的 [Releases](https://github.com/Apricity-gino/MuSic/releases) 下载，并核对 [SHA-256 校验值](https://github.com/Apricity-gino/MuSic/releases/download/v0.1.0/SHA256SUMS.txt)。

## 开始听歌

> [!IMPORTANT]
> **导入会移动原音频文件。** MuSic 会把音频存入自己的音乐库，校验成功后移除原位置的文件，重复导入也会合并。如果要保留原目录，请先复制文件，再导入副本。

1. **导入音乐**　打开「音乐库 → 导入音乐」，选择 MP3、FLAC、M4A、WAV、OGG、Opus、AAC 或 AIFF 文件。本地播放无需登录。
2. **整理歌单**　点「我的歌单」旁的加号新建歌单，右键歌曲即可加入。歌单支持网格和列表两种视图。
3. **跟着歌词听**　把同名 `.lrc` 文件放在音频旁边一起导入。点底部封面展开播放器，点击带时间戳的歌词就能跳到那一句。

### 可选的 Telegram 连接

打开右上角「设置 → 连接与下载」，选择「后台网页版」，按提示登录自己的 Telegram 账号。也可以选择「API 直连」，使用自己的 API ID 和 API Hash。

使用机器人搜索、选歌或获取歌词时，相关请求会通过你的 Telegram 账号发给第三方机器人，默认是 `@Music163DownBot`。可用曲目、音质和响应时间取决于第三方服务。请只获取和使用你有权使用的内容。

## 反馈

遇到问题可以[提交 Issue](https://github.com/Apricity-gino/MuSic/issues/new)，请附上系统版本、MuSic 版本和复现步骤。请勿上传验证码、API Hash、会话文件或含个人信息的截图。

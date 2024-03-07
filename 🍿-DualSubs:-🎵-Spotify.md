## 简介
  * 翻译歌词功能：详见[🍿 DualSubs: 🎦 Universal#简介](../../Universal/wiki/🍿-DualSubs:-🎦-Universal#简介)
  * 外部歌词功能：自动为无歌词的歌曲补全歌词，来源为用户自选的第三方音乐API（默认为 `网易云音乐`）

## 功能列表
  * 翻译歌词功能：详见[🍿 DualSubs: 🎦 Universal#功能列表](../../Universal/wiki/🍿-DualSubs:-🎦-Universal#功能列表)
  * 外部歌词功能：在第三方平台上检索对应的歌曲歌词，转换为Spotify格式并输出
    * 网易云音乐（官方，支持逐字歌词）
    * 网易云音乐 Node.js API（支持逐字歌词）
    * QQ 音乐（官方）

## 使用说明
  * 开箱即用
  * App: 拥有歌词的歌曲，点击歌词面板右上角的`翻译`按钮即可显示双语歌词
  * Web: 拥有歌词的歌曲，歌词直接显示为双语

## 安装链接
### 🆕V1.x版
  * ⚠️不含`播客语音转译文本翻译`，如需要请安装独立模块
  * Loon:
    * 🆕点击一键安装: [DualSubs.Spotify.plugin](https://api.boxjs.app/loon/import?plugin=https://raw.githubusercontent.com/DualSubs/Spotify/main/modules/DualSubs.Spotify.plugin "🍿️ DualSubs: 🎵 Spotify") 
    * `插件`链接: [DualSubs.Spotify.plugin](../raw/main/modules/DualSubs.Spotify.plugin "🍿️ DualSubs: 🎵 Spotify")
  * Quantumult X:
    * ☑️`Quantumult X` 1.4.x 仅支持`翻译器`翻译歌词，不支持`外部源`歌词检索功能
    * ✅`Quantumult X`完整支持需要 1.5.0 (824) 及以上版本
    * 🆕点击一键安装: [DualSubs.Spotify.snippet](https://api.boxjs.app/quanx/add-resource?remote-resource=%7B%22rewrite_remote%22%3A%5B%22https%3A%2F%2Fraw.githubusercontent.com%2FDualSubs%2FSpotify%2Fmain%2Fmodules%2FDualSubs.Spotify.snippet%2Ctag%3D%F0%9F%8D%BF%20DualSubs%3A%20%F0%9F%8E%B5%20Spotify%22%5D%7D "🍿️ DualSubs: 🎵 Spotify")
    * `重写`链接: [DualSubs.Spotify.snippet](../raw/main/modules/DualSubs.Spotify.snippet "🍿️ DualSubs: 🎵 Spotify")
  * Surge:
    * ✅`Surge`完整支持需要 iOS 5.21.0 (3021) 或 macOS 5.4.4 (2551) 及以上版本
    * 🆕点击一键安装(Surge): [DualSubs.Spotify.sgmodule](https://api.boxjs.app/surge/install-module?url=https://github.com/DualSubs/Spotify/raw/main/modules/DualSubs.Spotify.sgmodule "🍿 DualSubs: 🎵 Spotify")
    * `模块`链接: [DualSubs.Spotify.sgmodule](../raw/main/modules/DualSubs.Spotify.sgmodule "🍿️ DualSubs: 🎵 Spotify")
  * Stash:
      * 🆕点击一键安装: [DualSubs.Spotify.stoverride](https://link.stash.ws/install-override/github.com/DualSubs/Spotify/raw/main/modules/DualSubs.Spotify.stoverride "🍿 DualSubs: 🎵 Spotify")
    * `覆写`链接: [DualSubs.Spotify.stoverride](../raw/main/modules/DualSubs.Spotify.stoverride "🍿️ DualSubs: 🎵 Spotify")
  * Egern:
    * `模块`链接: [DualSubs.Spotify.yaml](../raw/main/modules/DualSubs.Spotify.yaml "🍿️ DualSubs: 🎵 Spotify")
  * Shadowrocket:
    * ✅`Shadowrocket`需要 iOS 2.2.45 (2165) 及以上版本
    * 🆕点击一键安装: [DualSubs.Spotify.srmodule](https://api.boxjs.app/shadowrocket/install?module=https://raw.githubusercontent.com/DualSubs/Spotify/main/modules/DualSubs.Spotify.srmodule "🍿️ DualSubs: 🎵 Spotify")
    * `模块`链接: [DualSubs.Spotify.srmodule](../raw/main/modules/DualSubs.Spotify.srmodule "🍿️ DualSubs: 🎵 Spotify")
### 🆕播客语音转译文本翻译
  * ⚠️转译文本量巨大，30分钟播客文本量相当于一部3小时的电影，强烈建议使用`Microsoft Translate`或其他付费API进行翻译，否则大概率会造成请求失败
  * Loon:
    * 🆕点击一键安装: [DualSubs.Spotify.Transcripts.plugin](https://api.boxjs.app/loon/import?plugin=https://raw.githubusercontent.com/DualSubs/Spotify/main/modules/DualSubs.Spotify.Transcripts.plugin "🍿️ DualSubs: 🎵 Spotify Transcripts") 
    * `插件`链接: [DualSubs.Spotify.Transcripts.plugin](../raw/main/modules/DualSubs.Spotify.Transcripts.plugin "🍿️ DualSubs: 🎵 Spotify Transcripts")
  * Quantumult X:
    * 🆕点击一键安装: [DualSubs.Spotify.Transcripts.snippet](https://api.boxjs.app/quanx/add-resource?remote-resource=%7B%22rewrite_remote%22%3A%5B%22https%3A%2F%2Fraw.githubusercontent.com%2FDualSubs%2FSpotify%2Fmain%2Fmodules%2FDualSubs.Spotify.Transcripts.snippet%2Ctag%3D%F0%9F%8D%BF%20DualSubs%3A%20%F0%9F%8E%B5%20Spotify%20Transcripts%22%5D%7D "🍿️ DualSubs: 🎵 Spotify Transcripts")
    * `重写`链接: [DualSubs.Spotify.Transcripts.snippet](../raw/main/modules/DualSubs.Spotify.Transcripts.snippet "🍿️ DualSubs: 🎵 Spotify Transcripts")
  * Surge(Shadowrocket):
    * 🆕点击一键安装(Shadowrocket): [DualSubs.Spotify.Transcripts.sgmodule](https://api.boxjs.app/shadowrocket/install?module=https://raw.githubusercontent.com/DualSubs/Spotify/main/modules/DualSubs.Spotify.Transcripts.sgmodule "🍿️ DualSubs: 🎵 Spotify Transcripts")
    * `模块`链接: [DualSubs.Spotify.Transcripts.sgmodule](../raw/main/modules/DualSubs.Spotify.Transcripts.sgmodule "🍿️ DualSubs: 🎵 Spotify Transcripts")
  * Stash:
      * 🆕点击一键安装: [DualSubs.Spotify.Transcripts.stoverride](https://link.stash.ws/install-override/github.com/DualSubs/Spotify/raw/main/modules/DualSubs.Spotify.Transcripts.stoverride "🍿 DualSubs: 🎵 Spotify Transcripts")
    * `覆写`链接: [DualSubs.Spotify.Transcripts.stoverride](../raw/main/modules/DualSubs.Spotify.Transcripts.stoverride "🍿️ DualSubs: 🎵 Spotify Transcripts")

## 更新日志
  * 翻译功能：详见[🍿 DualSubs: 🎦 Universal#更新日志](../../Universal/wiki/🍿-DualSubs:-🎦-Universal#更新日志)

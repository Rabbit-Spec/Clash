<a href="https://ifdian.net/a/Rabbit-Spec"><img src="https://img.shields.io/badge/Support-爱发电-orange.svg?style=flat-square&logo=afdian" alt="Support on Afdian"></a> <a href="https://t.me/RabbitSpec"><img src="https://img.shields.io/badge/Telegram-我的频道-26A5E4.svg?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Channel"></a> <a href="https://space.bilibili.com/7135720"><img src="https://img.shields.io/badge/Bilibili-汤圆__Lyric-FB7299.svg?style=flat-square&logo=bilibili&logoColor=white" alt="Bilibili 汤圆_Lyric"></a>
<h1 align="center">Clash 自用配置文件</h1>

<h4 align="center">干净、省心、不靠在线订阅转换器的 Mihomo 自用配置</h4>

<p align="center">
<img src="https://raw.githubusercontent.com/Rabbit-Spec/Clash/Master/img/1.PNG" width="700"></img>
</p>

> ⚠️ **先说前提**：这份配置专门针对 **[Mihomo 内核（原 Clash.Meta）](https://github.com/MetaCubeX/mihomo/tree/Alpha)** 编写，老旧原版 Clash 内核跑不起来，动手前建议先确保客户端用的是 Mihomo 核心。

## 为什么要自己维护一份？

以前用第三方在线订阅转换的时候，经常遇到后端挂掉、规则几个月不更，甚至还得担心订阅链接泄露。后来干脆把在线转换器这堆拖油瓶全扔了，自己用 YAML 锚点和 `proxy-providers` 搓了这套自用方案。

整份配置走的是克制路线，没塞那些花里胡哨、容易互相打架的玄学参数，但把日常真有用的底子都打好了：
* **订阅直拉不经第三方**：节点通过 `proxy-providers` 在你本机直接拉取并每 24 小时自动更新，地区策略组（港 / 美 / 日 / 韩 / 新）用正则自动归类并开启 `fallback` 惰性健康检查，节点挂了自动切走。
* **外部规则每日同步**：分流规则集（`Rules/`）每天自动走代理由 GitHub 更新，不用隔三差五手动重新导配置。
* **防断流与家用小细节**：默认启用 Fake-IP + 国内 DoH（`223.5.5.5` / `doh.pub`）和域名嗅探，同时专门把米家（`+.mijia.com`）加进了嗅探白名单，避免家里智能设备偶发掉线；另外还单独留了 `10808` 端口的直连 Socks5 入口方便挂 P2P 下载。

---

### 📢 Telegram 频道

想第一时间获取 Clash 自用配置文件的更新通知，欢迎订阅频道。  
👉 [点击加入 Telegram 频道](https://t.me/RabbitSpec)

### ☕ 赞助与支持

如果你觉得 **Rabbit-Spec** 的「Clash 自用配置文件」项目对你有帮助，欢迎请我喝杯咖啡。  
👉 [点击前往爱发电支持我](https://ifdian.net/a/Rabbit-Spec)

---

### 怎么选、怎么用？

### 1. 挑一个适合你的版本
仓库里准备了三套现成模板，按自己平时的习惯挑一套就行：

* **迷你版（省心首选）**：https://raw.githubusercontent.com/Rabbit-Spec/Clash/Master/Yaml/Clash_Mini.yaml  
  只保留 `Proxy`、`Apple`、`AIGC` 和 `GlobalMedia` 四个核心入口加上 5 个地区自动容灾组，装好基本不用再管。
* **完整版（精细分流）**：https://raw.githubusercontent.com/Rabbit-Spec/Clash/Master/Yaml/Clash_Max.yaml  
  把 `YouTube`、`Netflix`、`Disney+`、`Spotify`、`TikTok`、`BiliBili`、`Telegram`、`Microsoft`、`Game` 全部拆成独立策略组，适合手里有多个地区节点、想单独指定流媒体出口的朋友。
* **双机场版（主备容灾）**：https://raw.githubusercontent.com/Rabbit-Spec/Clash/Master/Yaml/Clash_Duo.yaml  
  分流策略组与完整版保持一致，专门针对双订阅场景拆出 `订阅 A` 和 `订阅 B` 并自动加上 `[A]` / `[B]` 前缀，默认优先走订阅 A，故障时自动回退到订阅 B。

### 2. 只需改一行就能跑
把上面的 YAML 文件下载到本地后用文本编辑器打开，搜索 **`proxy-providers`**，找到 `我的节点` 下面的 `url: '机场的订阅地址'`，把引号里的文字替换成你自己的机场 Clash / Mihomo 订阅链接（如果有多个机场，照着格式往下复制一段就行），保存导入客户端即可。

> 💡 **敲黑板**：别直接把仓库里的原始链接原封不动填进客户端当订阅拉——里面还没填你的机场地址呢，**一定要先改好 `proxy-providers` 里的订阅链接再用！**

## 我日常实测顺手的客户端
* **macOS & Windows**：[Mihomo Party](https://github.com/pompurin404/mihomo-party)
* **Android**：[Clash Meta for Android](https://github.com/MetaCubeX/ClashMetaForAndroid)
* **OpenWrt / iStoreOS**：[OpenClash](https://github.com/vernesong/OpenClash)

### 特别感谢
* 配置结构与 Geo 数据库参考致谢：[@可莉🅥](https://gitlab.com/lodepuly/vpn_tool/-/tree/master/Tool/Clash/Config)

---

## 我用的机场
**我用着好用不代表你用着也好用，如果想要入手的话，建议先买一个月体验一下。任何机场都有跑路的可能。**<br>
> **「Nexitally」:** [佩奇家主站，一家全线中转线路的高端机场，延迟低速度快。](https://nxonearth.com/signupbyemail.aspx?MemberCode=0b532ff85dda43e595fb1ae17843ae6d20211110231626) <br>

> **「肯の机」:** [三网优化高端直连机场，直连机场天花板，支持协议丰富。](https://kendeji.io/#/auth?invite=uuYIpWNi) <br>

> **「TAG」:** [目前共有90+个国家地区节点，覆盖范围目前是机场里最广的。](482469.l49.net) <br>

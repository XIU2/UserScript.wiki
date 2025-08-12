> ***高速下载 Git Clone/SSH、Release、Raw、Code(ZIP) 等文件 (公益加速)、项目列表单文件快捷下载 (☁)...***

****

# [`安装此脚本`](https://github.com/XIU2/UserScript/raw/refs/heads/master/GithubEnhanced-High-Speed-Download.user.js) / [`备用安装`](https://bitbucket.org/xiu2/userscript/raw/master/GithubEnhanced-High-Speed-Download.user.js)

> _**注意**：在 **Safari 浏览器**上访问 Github 时，是**无法运行**任何油猴脚本的，具体原因请见：[**#107**](https://github.com/XIU2/UserScript/issues/107)_

****

## 该脚本有什么用？

安装后为 Github 的 **Git Clone/SSH、Release、Raw、Code(ZIP)** 等任何需要下载的文件添加 **高速下载（加速下载）**！  
以及在项目列表页，添加**单文件快捷下载 (☁)** 链接，方便单独下载某个文件！  
以及在项目 Git 地址处，自动在开头添加 `git clone` 命令，默认开启！（下图不是最新因此未显示）

> 另外，对于 `Git Clone/SSH`，可以直接**点击文字**来将其复制（后面的复制按钮功能重复我也干脆隐藏了）。

<img width="40%" height="40%" alt="27" src="https://github.com/user-attachments/assets/98fc0320-7985-45dc-8df9-e32fa7d93a81" />

> _**注意**：这是几年前截的图，仅为**展示效果**，具体加速源以最新脚本为准~_  

<img width="40%" height="40%" alt="19" src="https://github.com/user-attachments/assets/2b56c7f9-cae0-4e45-b216-21d166066a87" />

****

### \# `自定义加速源`

考虑到稳定性和速度等因素，部分人可能有自建加速源自用的需求，所以我就加了个简单的自定义加速源菜单选项。

点击浏览器右上角的 Tampermonkey 扩展图标 `#️⃣ 自定义加速源`，会弹出 3 次自定义加速源地址输入框，分别是 Raw、Git Clone、Release/Code(ZIP)，会显示当前设置值、示例、设置提示等内容，你可以输入加速源地址或留空（代表不设置），点击 `[确定]` 保存 并 继续设置下一个，点击 `[取消]` 不保存 并 终止后续设置。

你设置的自定义加速源，会默认添加到相应加速源按钮的**首位**并显示名称为 **[自定义]** （ **`Raw 快捷下载 [ ☁ ]`** 除外，会排到第 1 个 **[Github 原生]** 的后面，即对应的数字是 1️⃣），另外，对于 Release/Code(ZIP) 因为需要限制数量避免网页位置不足，所以会将原先的**随机 6 个**加速源改为**自定义 1 个 + 随机 5 个**的组合（当然如果你没设置 Release/Code(ZIP) 自定义加速源，那么还是**默认随机 6 个**）。

****

## 如何进一步提速？

如果要进一步提速，可以尝试开启 **[Chrome 浏览器隐藏的多线程下载功能](https://zhuanlan.zhihu.com/p/93176490)** ，这样理论上下载速度会翻几倍。  

****

## 原理是什么？

目前有很多 Github 文件下载加速的网站或[开源项目](https://github.com/hunshcn/gh-proxy)，脚本只是将**加速后的文件下载地址**添加到了网页，省去了手动获取的麻烦，方便直接点击高速下载！

正常来说从 Github 下载文件可能并没那么慢，但是 Github 经常会被**干扰、限制**，导致速度慢甚至完全无法访问，因此只要你**链接加速源的速度**比 Github 原生用的 CDN 速度更快，就是**加速下载**啦 ~  

****

## 无法访问 Github ？

该脚本只能提高 Github 文件下载速度，但是大家可能发现了自从 2021 年 3 月初某会开始，很多地区已经**间歇性无法访问** Github 了。  
这种情况无论是改 DNS 还是改 Hosts 都没用，因为是蔷对 Github 域名 SNI 干扰/封锁，**任意 IP 指向 Github 去访问时，该 IP 的 443 端口就会超时 3 分钟！**  
因为是随机干扰的，所以有时候会碰到 **“短暂” 可用**的 IP（**模拟丢包、伪装为网站自身网络问题**）。

> 有兴趣可以看看这篇详细讲解分析的文章： https://www.v2ex.com/t/758568

因此目前只有三种方法可以访问 Github 了：

1. 梯子
2. 镜像站（ 具体地址见脚本代码开头的 `// @match` 后面域名 / [访问 Github 自动重定向至镜像站的方法](https://greasyfork.org/zh-CN/scripts/412245/discussions/79355#comment-192045)）  
3. 肉身出国
4. ***本地代理直连加速，绕过 SNI 干扰（ https://github.com/docmirror/dev-sidecar / https://gitee.com/docmirror/dev-sidecar ）***

****

## 为什么快捷下载 [ ☁ ] 不能直接点击下载？

这是因为**浏览器安全策略禁止了跨域下载文件**（即文件下载地址的域名与当前网站域名不一致），浏览器为了安全性从根本上限制了该功能，所以只能通过 **[Alt + 左键]** 或 **[右键 - 另存为...]** 来下载文件了。

****

## 是否可以实现单独下载项目里的某个文件夹？

目前脚本无法实现该功能，但 **Github 自带的在线版 VSCode** 支持单独下载某个文件夹（目前无法添加至脚本中...）。  

在任意 Github 项目页，点击键盘上的 ` . ` 点（英文句号）键，即可直接切换到 Github 自带的在线版 VSCode（`github.dev`），在左侧文件树中右键点击你要下载的文件夹，在展开的右键菜单中选择 `下载` 即可，此时网页会提醒你选择保存到电脑上的哪个文件夹，似乎因为安全性问题无法保存到系统盘？具体大家试一下就知道啦~

****

## `⭐温馨提示：⭐`

这些年我见到好几个因为**反代 Github 整站主域名**而被 netcraft 发现并以钓鱼网站为理由向服务器商家**举报投诉**的，导致服务器被封（如果套了 Cloudflare 等 CDN，那么会导致 CDN 封禁拉黑这个域名）。。。  

因此对于想要自建反代加速的无论是否自用，都**建议不要反代 Github 整站**，只用来加速文件下载就好了（目前没见到有人因为单纯反代 Raw、Release 等文件而被投诉举报的，我遇到都是只针对反代主站的），因此我**强烈建议加个防火墙规则之类的**，***`只允许 国内 IP 访问`***（Cloudflare CDN 的话则是在域名里添加防火墙规则，除了 CN 都阻止即可）。

****

## `✨ 感谢这些 公益加速源 及其 无私运营的分享者 ✨`：  

> 注意：所有加速源均为**非盈利的公益项目**，因此不会保证**速度、稳定性、可用性**等等，遇到速度慢也很正常，但请**不要对免费的公益服务要求过高**！对速度要求高的可尝试[自行搭建](https://github.com/hunshcn/gh-proxy)或走梯子。

> 另外，我不会天天检查这么多加速源，因此遇到不能用的、速度慢的请先改用其他加速源（当然也可以顺便提醒我一声）。

> 注意：以下的列出的公益加速源可能不会每次更新脚本后都会同步更新到下面（每隔一段时间我会同步更新一下），具体加速源以最新脚本内为准。

#### Release、Code(ZIP) 文件加速：

|  |  |  |
| ---- | ---- | ---- |
| [https://gh.h233.eu.org](https://github.com/XIU2) | **美国**_（由 @X.I.U / [XIU2](https://github.com/xiu2) 提供_ |
| https://gh.api.99988866.xyz | **美国**_（由 [hunshcn/gh-proxy](https://github.com/hunshcn/gh-proxy) 提供_ | 
| https://ghproxy.1888866.xyz | **美国**_（由 [WJQSERVER-STUDIO/ghproxy](https://github.com/WJQSERVER-STUDIO/ghproxy) 提供_ | 
| https://gh.ddlc.top | **美国**_（由 @mtr-static-official 提供_ |
| https://dl.ghpig.top | **美国**_（由 [feizhuqwq](https://www.feizhuqwq.com) 提供_ |
| https://slink.ltd | **美国**_（由 [知了小站](https://www.ydyno.com/) 提供_ | 
| https://gh-proxy.com | **美国**_（由 [gh-proxy.com](https://gh-proxy.com) 提供_ | 
| https://cors.isteed.cc | **美国**_（由 [Lufs's](https://blog.isteed.cc/) 提供_ | 
| https://hub.gitmirror.com | **美国**_（由 [GitMirror](https://gitmirror.com) 提供_ |
| https://down.sciproxy.com | **美国**_（由 [sciproxy](https://sciproxy.com) 提供_ |
| https://ghproxy.cfd | **美国**_（由 @"yionchilau" 提供_ |
| https://github.boki.moe | **美国**_（由 [天命](https://blog.boki.moe) 提供_ |
| https://github.moeyy.xyz | **美国**_（由 [Moeyy](https://moeyy.cn) 提供_ |
| https://github.moeyy.xyz | **美国**_（由 [Moeyy](https://moeyy.cn) 提供_ |
| https://gh-proxy.net | **美国**_（由 [gh-proxy.net](https://gh-proxy.net) 提供_ |
| https://github.yongyong.online | **美国**_（由 [github.yongyong.online](https://github.yongyong.online) 提供_ |
| https://ghdd.862510.xyz | **美国**_（由 [ghdd.862510.xyz](https://ghdd.862510.xyz) 提供_ |
| https://dgithub.xyz | **美国**_（由 [dgithub](https://dgithub.xyz) 提供_ |
| https://gh-proxy.ygxz.in | **美国**_（由 [@一个小站](https://www.ygxz.in/free/) 提供_ |
| https://ghproxy.net| **英国**_（由 [ghproxy](https://ghproxy.net) 提供_ |
| https://ghfast.top | **韩国 首尔**_（由 [ghproxy](https://ghproxy.link) 提供_ |
| https://wget.la | **中国 香港**_（由 [UCDN](https://ucdn.me) 提供_ |
| https://kkgithub.com | **其他**_（由 [KGithub](https://help.kkgithub.com/donate/) 提供_ |

> ~~由于 美国 加速源占比较多，也为了负载均衡，特将其改为每次打开网页只随机选择其中几个。~~  
> 为了缓解非美国公益节点压力（考虑到很多人从来不用前面的随机美国节点），干脆也将其加入随机池，每次随机显示 6 个。  

> **注意**！**国内部分地区/运营商**可能**无法访问其中的某些美国加速源**，这是因为上面大部分美国加速源都是套了 Cloudflare CDN，而国内部分地区/运营商从几年前就开始**干扰、阻断 Cloudflare CDN** 了，而因为 Release 加速流量消耗很大，因此为了降低成本很多公益分享者都会套上良心免费的 Cloudflare CDN，这也是没办法的事情。。。  
> 所以，这部分地区/运营商的用户，尝试改用非美国加速源吧（主要是美国加速源虽然有几个不是 Cloudflare CDN 的，但是因为每次都是随机的原因，不容易碰巧遇到），但非美国加速源因为用的人多，往往速度不佳（服务器宽带是有限的），自行取舍吧~

> 对于 下面 Git Clone、Raw，因为其亚洲节点较多，且网页可显示的加速源位置有限，所以优先显示亚洲节点，欧美等作为备用替补。

#### Git Clone 加速：

|  |  |  |
| ---- | ---- | ---- |
| https://gitclone.com| **中国 国内**_（由 GitClone 提供_ |
| https://kkgithub.com | **中国 香港**_（由 [KGithub](https://help.kkgithub.com/donate/) 提供_ |
| https://wget.la | **中国 香港**_（由 [UCDN](https://ucdn.me) 提供_ |
| https://ghfast.top | **韩国 首尔**_（由 [ghproxy](https://ghproxy.link) 提供_ |
| https://gh-proxy.com | **韩国 首尔**_（由 [ghproxy](https://gh-proxy.com) 提供_ |
| https://githubfast.com | **韩国 首尔**_（由 [Github Fast](https://githubfast.com) 提供_ |
| https://ghproxy.net| **日本 东京**_（由 [ghproxy.net](https://ghproxy.net) 提供_ |
| https://github.moeyy.xyz | **美国**_（由 [Moeyy](https://moeyy.cn) 提供_ |
| [https://gh.h233.eu.org](https://github.com/XIU2) | **美国**_（由 @X.I.U / [XIU2](https://github.com/xiu2) 提供_ |
| https://slink.ltd | **美国**_（由 [知了小站](https://www.ydyno.com) 提供_ | 
| https://hub.gitmirror.com | **美国**_（由 [GitMirror](https://gitmirror.com) 提供_ |
| https://ghproxy.cfd | **美国**_（由 @"yionchilau" 提供_ |
| https://gh.jiasu.in | **美国**_（由 @"0-RTT" 提供_ |
| https://dgithub.xyz | **美国**_（由 [dgithub](https://dgithub.xyz) 提供_ |


#### Git Clone SSH 加速：

|  |  |  |
| ---- | ---- | ---- |
| git@ssh.fastgit.org | **中国 香港**_（由 [FastGit](https://fastgit.org) 提供_ |
| ~~git@git.zhlh6.cn~~ | **美国** |


#### Raw 文件加速：

|  |  |  |
| ---- | ---- | ---- |
| https://raw.kkgithub.com | **中国 香港**_（由 [KGithub](https://help.kkgithub.com/donate/) 提供_ |
| https://jsd.proxy.aks.moe | **中国 香港**_（由 [akass](https://cdn.akass.cn) 提供_ |
| https://wget.la | **中国 香港**_（由 [UCDN](https://ucdn.me) 提供_ |
| https://ghfast.top | **韩国 首尔**_（由 [ghproxy](https://ghproxy.link) 提供_ |
| https://ghproxy.net | **日本 大阪**_（由 [ghproxy.net](https://ghproxy.net ) 提供_ |
| https://fastly.jsdelivr.net | **日本 东京**_（由 JSDelivr CDN 提供_ |
| https://jsdelivr.pai233.top | **日本 东京**_（由 [pai233](https://blog.pai233.top ) 提供_ |
| https://github.moeyy.xyz | **美国**_（由 [Moeyy](https://moeyy.cn) 提供_ |
| https://raw.cachefly.998111.xyz| **其他**_新加坡、日本、印度等，不固定（由 [XxXxXxXx...XxXxXxX0](https://github.com/XxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxX0) 提供_ |
| [https://gh.h233.eu.org](https://github.com/XIU2) | **美国**_（由 @X.I.U / [XIU2](https://github.com/xiu2) 提供_ |
| https://ghproxy.cfd | **美国**_（由 @"yionchilau" 提供_ |
| https://gh.jiasu.in | **美国**_（由 @"0-RTT" 提供_ |
| https://raw.dgithub.xyz | **美国**_（由 [dgithub](https://dgithub.xyz) 提供_ |


> 注意！部分 Raw 加速源会 **`缓存`** 文件，因此下载的文件**可能不是最新**的，可鼠标指向下载按钮查看该加速源有无缓存机制（仅代表其刚添加时的测试结果，后续可能会有变动而导致标注缓存机制信息过时，所以仅供参考）。  

> **以上公益网站均由热心网友提供，你有其他类似网站？欢迎通过 _[GreasyFork](https://greasyfork.org/zh-CN/scripts/412245-github-%E5%A2%9E%E5%BC%BA-%E9%AB%98%E9%80%9F%E4%B8%8B%E8%BD%BD/feedback)、[Github](https://github.com/XIU2/UserScript)_ 告诉我！**  

****

## 更新日志：

- _**https://github.com/XIU2/UserScript/commits/master/GithubEnhanced-High-Speed-Download.user.js**_
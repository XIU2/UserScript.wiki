> ***修复 Steam 创意工坊预览大图无法显示的问题...***

****

# [`安装此脚本`](https://github.com/XIU2/UserScript/raw/refs/heads/master/SteamWorkshopImageRepair.user.js) / [`备用安装`](https://bitbucket.org/xiu2/userscript/raw/master/SteamWorkshopImageRepair.user.js)

****

## 该脚本有什么用？

如果你喜欢逛 Steam 创意工坊，那肯定遇到过创意工坊物品预览大图无法显示的问题，是不是很苦恼呢？

其实我很早就注意并解决了该问题（写了个脚本自用），直到我朋友问我的时候，我才发现很多人需要这个脚本，于是我就上传共享给大家~

<img width="40%" height="40%" alt="01" src="https://github.com/user-attachments/assets/5d5db999-0055-4478-9256-0445ecbc46c4" />

****

## 为什么创意工预览大图无法显示呢？

因 YouTube 域名被屏蔽，导致 Steam 创意工坊无法加载其 API，因此没有正确执行 `onYouTubeIframeAPIReady()` 函数，才会出现预览大图无法显示的问题。

该脚本原理很简单，在访问 Steam 创意工坊物品页面时，自动执行该函数。

****

## 什么情况下会出现该问题？

只要你无法访问 YouTube 就会出现这个问题，无论是使用 [SteamCommunity302](https://www.lanzoux.com/u/dogfight360) 还是 游戏加速器（正规的）。

只有挂梯子时才没有这个问题（因为能正常访问 YouTube 了）。

****

## 如何解决？

点击网页顶部链接安装脚本。

> 确保已安装 Tampermonkey 扩展后，再去点击上面链接来安装脚本！

安装该脚本后，刷新 Steam 创意工坊物品网页，就会发现大图正常显示了！

****

## 更新日志：

- _**https://github.com/XIU2/UserScript/commits/master/SteamWorkshopImageRepair.user.js**_
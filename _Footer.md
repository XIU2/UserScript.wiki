## 如何安装/使用脚本？

要使用任何脚本，首先需要浏览器安装 **Tampermonkey  脚本管理器扩展（[Chrome](https://xiu.lanzoub.com/b073l8d1e)** / **[Firefox](https://addons.mozilla.org/firefox/addon/tampermonkey/)** / **[Edge](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd?hl=zh-CN)）。**  

- 点击表格 **\[安装\]** 进入 GreasyFork 网页，点击 **\[安装脚本\]** 后弹出扩展提示，再点击 **\[安装\]** 即可。  
- 如果 GreasyFork 访问速度太慢，可以选择点击 **\[备用\]** 后弹出扩展提示，再去点击 **\[安装\]** 即可。

> [!IMPORTANT]
> - _其他基于 **Chromium** 内核的浏览器（如国内套皮浏览器）一般都可以使用 Chrome 扩展。_  
> - _请确保使用 **Tampermonkey 正式版** 扩展，其他的用户脚本管理器可能导致**无法正常使用**脚本。_  
> - _如果要重装脚本，请记得在 Tampermonkey 扩展的**回收站中彻底删除**脚本后再去重新安装脚本。_  

> _**不会离线安装 .crx 扩展？[Chrome、Edge 重新开启隐藏的 [拖入安装 .crx 扩展] 功能！](https://zhuanlan.zhihu.com/p/276027099)**_  

****

## Tampermonkey `v5.0.0` 后脚本在 `部分网站` 无法正常运行？

Tampermonkey 为了顺应 Chrome 的 Manifest V3 要求，在 v5.0.0 版本中修改了 CSP 相关选项的默认值。

你只需要去 Tampermonkey 设置中，先把最顶端的第一个选项 `配置模式:` 默认的 `新手` 改为 `高级`。  
然后翻到下面的 `安全` 选项区域，找到 `修改内容安全策略（CSP）头信息:` 把默认的 `自动` 改为 **`全部移除`** 并点击下面一点的 `保存` 按钮即可解决。

****

## Tampermonkey `v5.2.0` 后脚本无法正常运行？

因为其 v5.2.0 版本转为了 Manifest V3，所以需要在浏览器的**扩展管理**界面**启用 `开发者模式`** 才能正常运行脚本！

****

## 新版本 Chrome 系浏览器无法运行任何脚本？

新版本需要在**扩展管理**界面 Tampermonkey(篡改猴) 详情中**启用 `允许运行用户脚本`** 才能正常运行脚本！

****

## 如果脚本帮到你的话就 "打赏" 一下吧~🎉✨

![微信赞赏](https://github.com/XIU2/XIU2/blob/master/img/zs-01.png)![支付宝赞赏](https://github.com/XIU2/XIU2/blob/master/img/zs-02.png)
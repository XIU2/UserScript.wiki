> ***一键复制所有 IP、清理 IP 链接（点击复制而不是跳转）、快捷回到顶部（右键两侧空白处）...***

****

# [`安装此脚本`](https://github.com/XIU2/UserScript/raw/refs/heads/master/Ping.Sx-Enhanced.user.js) / [`备用安装`](https://bitbucket.org/xiu2/userscript/raw/master/Ping.Sx-Enhanced.user.js)

****

## 该脚本有什么用？

[**Ping.Sx**](https://ping.sx/) 网站支持在线网络测试（全球 140 个节点），因为平时及工作时我经常用这个网站的，因此为了方便自己实现了一些小功能。
- **Ping**：测试全球各地与目标之间的延迟
- **Dig/DNS**：获取目标域名的几乎所有解析 IP
- **Port**：测试目标 IP:Port 全球的端口连通性
- **MTR**：测试全球各地与目标之间的路由

> 还可搭配我的另一个开源项目 _[**CloudflareSpeedTest**](https://github.com/XIU2/CloudflareSpeedTest) **18k+**⭐_ 该工具也可以用来测速复制到的 IP，快速得到**延迟最低的 IP**。

### \# 一键复制所有 IP

在网站中右上角添加两个复制按钮，方便一键复制所有 IP [**Copy**]（或复制时 排除国内解析到的 IP [**Copy~~_(CN)_~~**]）。

<img width="40%" height="40%" alt="01" src="https://github.com/user-attachments/assets/f44eace4-3335-4056-b292-65c4409cc024" />

> 默认情况下，复制的 IP 分隔方式为 `一行一个`，如果想要切换为 `逗号分隔`(即 `IP1,IP2,IP3` 这样)，那么请点击浏览器右上角的 Tampermonkey 扩展图标中的 `🔁 当前复制 IP 分隔方式为：[一行一个]` 菜单选项，切换后立即生效（此时再去点击复制所有 IP 按钮，复制出来的 IP 就是逗号分隔的了）。

****

### \# 清理 IP 链接（点击复制而不是跳转）

部分页面点击 IP 信息会自动复制并跳转，本脚本会去掉链接跳转。

****

### \# 快捷回到顶部（右键点击左右两侧空白处）

在浏览该网站时，鼠标右键点击**网页左右两侧空白处**任意位置就会**回到顶部**。

****

## 更新日志：

- _**https://github.com/XIU2/UserScript/commits/master/Ping.Sx-Enhanced.user.js**_
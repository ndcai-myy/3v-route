# 三峡谷6日滑雪路线 · 离线应用

把这个文件夹里的全部文件放到任何 HTTPS 静态网站上即可。联网打开一次后可离线使用。

## 文件
- `index.html` 页面本体，地图数据已内嵌
- `sw.js` 离线缓存（service worker）
- `manifest.webmanifest`、`icons/` 添加到主屏幕用的名称和图标
- `fonts/` Barlow 字体（SIL OFL 许可，见 `fonts/OFL-LICENSE.txt`）
- `.nojekyll`、`robots.txt` 让 GitHub Pages 原样发布，并告诉搜索引擎不要收录

## 用 GitHub Pages 发布
1. 在 GitHub 新建一个公开仓库，例如 `3v-route`。
2. 把本文件夹里的所有文件上传到仓库根目录（包括 `.nojekyll`）。
3. 仓库 Settings → Pages → Source 选 Deploy from a branch，分支选 `main`、目录选 `/ (root)`，保存。
4. 一两分钟后访问 `https://<你的用户名>.github.io/3v-route/`。

## 在手机上安装
- iPhone：用 Safari 打开网址，等页面顶部显示"离线缓存已就绪"，点"分享"→"添加到主屏幕"。之后从主屏幕图标打开。
- 安卓：用 Chrome 打开，菜单里选"安装应用"或"添加到主屏幕"。
- 上山前先开飞行模式试开一次。
- 打勾记录保存在主屏幕应用自己的存储里，和 Safari 里的不是同一份。

## 以后更新
改了 `index.html` 后，把 `sw.js` 第 2 行的版本号 `V` 也改掉再上传。手机联网打开两次即可换成新版，记录不受影响。

## 来源与许可
- “环线”标签页（全景大环线）出自 Méribel 旅游局的 Les plus beaux panoramas des 3 Vallées（meribel.net，2022-02-25 发布），标“推断”的步骤是按官方雪道图和 OSM 补的连接段。
- 6 日路线出自 Rob Smart 的 Meribel Unplugged 6 Day Ski Guide，版权属原作者。本应用仅供个人和朋友间使用；网址是公开的，请不要公开传播。
- 地图数据 © OpenStreetMap 贡献者，ODbL 许可，2026-12-16 导出。

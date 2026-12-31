# GitHub Pages 免费公网部署指南

本项目已配置为纯静态离线 PWA（含 `index.html`、`manifest.webmanifest`、`sw.js`、本地 `vendor/tailwindcss-3.4.17.js` 与 `icons/`），推送到 GitHub Pages 后即可获得**永久免费公网 HTTPS 网址**，手机打开后可添加到桌面全屏离线使用。

---

## 第一步：在 GitHub 新建仓库

1. 打开 [https://github.com/new](https://github.com/new) 登录你的 GitHub 账号。
2. **Repository name** 填一个英文名（例如 `window-hood-calculator`）。
3. 权限选择 **Public**（免费版 GitHub Pages 需公开仓库）。
4. 其他选项保持默认（不要勾选 Add a README），点击 **Create repository**。
5. 复制页面上的仓库地址，形如：`https://github.com/你的用户名/window-hood-calculator.git`。

---

## 第二步：推送代码到 GitHub

在项目目录打开终端执行（或把仓库地址发给助手直接帮你推）：

```powershell
git remote add origin https://github.com/你的用户名/window-hood-calculator.git
git push -u origin main
```

> 首次推送时 Windows 会自动弹出 GitHub 登录窗口，点浏览器授权即可。

---

## 第三步：开启 GitHub Pages（10 秒生成公网网址）

1. 打开刚推完代码的 GitHub 仓库页面，点击顶部 **Settings**。
2. 左侧菜单点击 **Pages**。
3. 在 **Build and deployment → Branch** 下选择 **`main`**、目录选 **`/ (root)`**，点击 **Save**。
4. 等待约 30～60 秒刷新页面，顶部会出现你的永久公网网址：
   `https://你的用户名.github.io/window-hood-calculator/`

---

## 第四步：手机安装为离线 App

- **iPhone / iPad（Safari）**：打开上面的公网网址 → 点底部分享按钮（↑）→ **添加到主屏幕**。
- **Android（Chrome / Edge）**：打开公网网址 → 点右上角「安装App」或「③ 我的订单 → 安装到手机桌面」。

以后每次在本地修改完代码，只要执行 `git add .`、`git commit -m "更新"`、`git push`，公网网址约 1 分钟内就会自动同步更新。

# GTO Ace PWA

这是德州扑克 GTO 教学 App 的 PWA 版本，可以部署到 HTTPS 静态网站后，在 iPhone Safari 中添加到主屏幕使用。

## iPhone 安装方式

1. 将 `PokerGTOPWA` 文件夹部署到支持 HTTPS 的静态托管服务，例如 GitHub Pages、Vercel、Netlify、Cloudflare Pages。
2. 在 iPhone 上用 Safari 打开部署后的网址。
3. 点击 Safari 底部分享按钮。
4. 选择“添加到主屏幕”。
5. 从桌面打开 `GTO Ace`，即可获得类似 App 的全屏体验。

## 本地预览

在 Windows 当前文件夹中可以运行：

```powershell
cd PokerGTOPWA
python -m http.server 8080
```

如果 `python` 不可用，可以用：

```powershell
cd PokerGTOPWA
py -m http.server 8080
```

然后在电脑浏览器访问 `http://127.0.0.1:8080`。

注意：iPhone 上完整 PWA 能力需要 HTTPS。局域网 HTTP 可以预览页面，但 Service Worker 离线缓存通常不会启用。

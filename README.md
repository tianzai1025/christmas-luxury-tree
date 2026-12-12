
# 豪华圣诞树 · 圣诞特别版

> 在线地址：https://tianzai1025.github.io/christmas-luxury-tree/
>
> 本仓库是 `Blue-berry1120/Christmas-luxury-tree` 的**自包含部署版**：three.js、MediaPipe、手部模型、字体全部改为本地文件，不再依赖 jsdelivr / Google Fonts / Google 模型仓库，国内网络可直接打开；并补充了移动端自适应（相机自动按屏幕比例后移、控制栏可横向滚动）。

纯前端实现的圣诞树主题页面，附带一个零依赖的 Node 本地静态服务器，用来在电脑上直接预览效果。

## 运行

**方式一：直接打开页面**

双击 `index.html`，用浏览器打开即可。

**方式二：本地服务器预览**

```bash
node server.js
```

然后访问 http://localhost:8080/

## 目录结构

```
marry/
├─ index.html   # 页面主文件（HTML + CSS + JS 全在里面）
├─ server.js    # 本地静态服务器（Node.js，零依赖，默认端口 8080）
└─ .gitignore
```

## 照片资源

仓库里**没有附带图片**。页面会自动扫描 `./images/` 目录并挂到圣诞树上，把自己的照片放进去就能显示，例如：

```
images/
├─ ky1.jpg
├─ ky2.jpg
└─ ky3.jpg
```

对应代码里的预加载列表在 `index.html` 的 `CONFIG.preload.images`；同时它还会自动尝试 `./images/(1).jpg` ~ `(200).jpg`，找不到就静默跳过。

所以即使没有 `images/` 目录，页面也能正常打开，只是树上不会出现照片。

## 全屏

页面右上角有「全屏」按钮（手机端在右下角），点一下进入全屏，画面会自动收起所有操作面板，只剩树和标题；再点一次、按 `Esc` 或 `F` 退出。

iPhone 的 Safari 不支持网页强制全屏，此时按钮会自动退化为「沉浸模式」（同样收起全部面板），效果一致。

想直接发给别人、让对方打开就是干净的画面，在链接后面加 `?clean=1`：

```
https://tianzai1025.github.io/christmas-luxury-tree/?clean=1
```

## 说明

- `server.js` 中引用的是 `./Index.html`（首字母大写）。在 Windows / macOS 这类大小写不敏感的系统上可以正常工作；如果部署到 Linux 等大小写敏感的环境，需要改成 `./index.html`。
- 使用 VS Code 时，也可以配合 Live Preview / Live Server 插件直接预览页面。
- 纯静态页面，不需要构建，也没有第三方依赖。

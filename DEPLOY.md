# 部署说明（自包含版）

原仓库 `Blue-berry1120/Christmas-luxury-tree` 依赖 jsdelivr / Google Fonts / Google 模型仓库，国内网络下会一直卡在加载。此目录已把全部依赖改成相对路径本地文件：

- `lib/three/`：three.js 0.160.0 + OrbitControls、EffectComposer、RenderPass、UnrealBloomPass、RoomEnvironment 等 addons
- `lib/mediapipe/`：手势识别运行时 + wasm
- `models/hand_landmarker.task`：手部模型
- `fonts/`：Cinzel 400/700 本地字重
- `images/`：放自己的照片（`ky1.jpg`、`(1).jpg` 之类），没有也能正常显示

## GitHub Pages
1. 仓库 Settings → Pages → Source: `Deploy from a branch` → `main` / `(root)` → Save
2. 打开 `https://<用户名>.github.io/<仓库名>/`

## 本地预览
```bash
node server.js          # 自带零依赖服务器，默认 8080
# 或
python3 -m http.server 8080
```
直接双击 index.html 不行：浏览器禁止 file:// 加载 ES module。

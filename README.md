# Christmas Tree · 手势控制粒子圣诞树

用 **Three.js** 粒子系统 + **MediaPipe Hands** 手部追踪做的圣诞树，挥挥手就能转动视角，还能把自己的照片挂到树上。

在线预览：<https://zheng6927.github.io/christmas-tree-v17.6/>

## 交互

| 操作 | 效果 |
| --- | --- |
| 手掌左右移动 | 旋转视角（方位角） |
| 手掌上下移动 | 调整俯仰 |
| 拇指与食指捏合 | 推近 / 拉远 |
| 双手张开 | 进一步缩放 |
| 握拳 | 整棵树炸开成一片火星 |
| 张开五指 | 重新聚拢成树 + 抖落一场雪 |
| 鼠标拖动 / 滚轮 | 无摄像头时的兜底控制 |
| 点击画面 | 小型烟花（点到照片则是放大） |
| 右下角「散开 / 合拢」 | 没有摄像头也能触发炸开 |

## 照片挂饰

点右下角 **加照片**，选一张或多张图，照片会被裁成圆形、镶金边，随机挂到枝条上，随着树一起缓慢旋转。

- 最多 12 张，照片转到树背面时会自动淡出，不会"透视"。
- **点一下挂饰可以放大**，金色圆框铺满屏幕，点任意处或按 Esc 关闭。
- 照片只存在你当前这台浏览器的 `localStorage` 里（最长边压到 640px），刷新页面还在，换设备/清缓存就没了。
- **清空照片** 可以一次全部摘掉。

## 技术

- **Three.js 0.169**：自定义 GLSL 着色器粒子，加法混合（`AdditiveBlending`）。约 2–4.6 万片叶簇、780 颗螺旋彩灯、2600 片雪、2200 个爆散火花，照片用 `Sprite` 贴在树体外缘。
- 炸开效果是顶点着色器里的 `uExplode` 位移：每颗粒子带一个从树心向外的 `aDir`，握拳时整体放大扩散，张手时收回；完全在 GPU 上完成，不重算几何。
- **MediaPipe Tasks Vision 0.10.14**：`HandLandmarker`，`VIDEO` 模式，双手，GPU 优先（失败回退 CPU），检测节流到约 24fps。
- **依赖全部自托管**在 `vendor/`，运行时不依赖任何 CDN。
- 摄像头需要 HTTPS（GitHub Pages 已满足）。

## 目录

```
index.html          Three.js + MediaPipe 版本（当前上线版）
legacy.html         最初的 Canvas 2D 单文件版本（存档）
vendor/             three.module.js / vision_bundle.mjs / wasm / 手部模型
.nojekyll           关闭 GitHub Pages 的 Jekyll 处理
```

## 本地运行

ES Module + importmap 需要 HTTP 环境，直接双击打开会因 CORS 失败：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

`localhost` 属于安全上下文，摄像头可以正常调用。

## 性能说明

手势模型约 17MB（wasm + 手部模型），只在点「开启摄像头 / 开启手势」时按需加载，首屏只加载 Three.js。手机端会自动降低粒子数量。

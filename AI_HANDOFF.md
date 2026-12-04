# AI_HANDOFF.md — 「星愿之树 Christmas Wishes」交接文档

本文档面向接手本仓库继续开发 **V2.0** 的 AI 协作者与维护者，完整记录项目愿景、需求边界、V1.0 架构与关键配置、真实浏览器验证情况以及 V2.0 演进建议。

---

## 1. 项目目标

打造一个免费开源、可直接分享给朋友的数字圣诞礼物网页作品——**「星愿之树 Christmas Wishes」**。

- **V1.0 目标（已完成）**：建立精致、浪漫、有空间纵深与生命力的 3D 圣诞树视觉基底，实现流畅的桌面与移动端交互、手机首屏完整取景以及稳定的移动端性能自适应。
- **V2.0 目标（下一阶段）**：在 V1.0 稳定视觉与零构建单文件基因之上，拓展祝福仪式、背景音乐/交互音效、个性化分享链接与主题氛围体验。

---

## 2. 完整需求清单

### 作品需求（V1.0 已满足）
- 由发光粒子、螺旋星轨、星尘与光晕构成的立体圣诞树，具有电影级冬夜氛围，避免廉价圆锥造型。
- 整体浪漫、精致、有空间层次与生命力。
- 支持鼠标和手机手指旋转、缩放，操作自然流畅（带惯性阻尼与轻柔自动旋转）。
- 手机端首屏即可完整看到全树（含顶星光晕与底部冰湖倒影），无 HUD 遮挡。
- V1.0 聚焦树体、空间氛围、基础动效和轻量交互（轻触点亮星尘与冰面涟漪），将复杂祝福仪式、音乐、个性化分享留给 V2.0。

### 工程要求（V1.0 已满足）
- 单文件 `index.html`，零构建、无后端。
- 自包含实现，不依赖任何易失效的外部图片、字体、音频或第三方 CDN 脚本。
- 优先保障手机浏览器性能，在画质与流畅度之间动态平衡。
- 主要视觉与性能配置集中在代码顶部 `CONFIG` 对象并附清晰注释。

---

## 3. V1.0 当前实现架构

所有代码位于根目录单文件 `index.html`，采用 **纯原生 WebGL 1.0 + 5 套自定义 GLSL 着色器程序**（无需 Three.js / CDN，兼容 iOS Safari、Android Chrome 及主流桌面浏览器）：

### 3.1 6 阶段渲染管线（6-Pass Additive + Depth-Cued Pipeline）
1. **Pass 1 — 冬夜天空与北极光帷幕 (`skyProg`)**：全屏四边形程序化渲染深邃子夜渐变、银河雾带与随镜头水平角 `uYaw` 联动的斜向极光轻纱。
2. **Pass 2 — 冰湖镜面与星愿涟漪 (`floorProg`)**：位于 `y = floorY (-1.88)` 的 3D 冰面圆盘，渲染柔和中心辉光、纤细同心冰纹以及最多 4 道并发扩散的交互星愿涟漪。
3. **Pass 3 — 树心暖光体积柔雾 (`flareProg`, mode=1)**：两层面向镜头的 3D 广告牌，在树体内部提供琥珀暖光内透感。
4. **Pass 4A — 冰湖镜面倒影 (`particleProg`, `uIsReflection = 1`)**：将树体外缘、星轨与光球的高光粒子沿 `floorY` 镜像，叠加水波微颤、虚化放大与指数高度衰减。
5. **Pass 4B — 主 3D 粒子世界 (`particleProg`, `uIsReflection = 0`)**：单次合批渲染 7 类粒子（`kind 0..6`），支持 4 种程序化片元精灵（`shape 0`: 柔光/散景盘，`1`: 四角星芒，`2`: 宝石光球，`3`: 六角雪花），并具备**前后深度立体明暗（Depth-Cueing）**与**近景电影散景（Bokeh）**：
   - **立体松树枝叶（14,200 基准粒子）**：82% 沿 11 层黄金角错落的真实 3D 拱形垂枝与羽状松针骨架排布，18% 作为枝间立体填充微尘，辅以底部柔和星辉树干。
   - **树心暖雾（620 粒子）**：增强冷杉深翠与烛火暖金的层次过渡。
   - **三重螺旋星轨（6,750 粒子）**：鎏金香槟主星轨 + 玫瑰星砂副星轨 + 外层冰蓝星尘环；采用按周长比例的密度分配与顶端收束（`topTaper`），使星轨自下而上流畅汇入顶星并伴随彗星流光脉冲。
   - **枝梢星愿光球（108 粒子）**：精准附着在真实垂枝外廓的 5 色宝石光球，各自独立柔和呼吸。
   - **3D 晶钻顶星与环绕微星（260 粒子）**：缓慢自转的 3D 八芒星粒子骨架 + 环绕萤火微星。
   - **冰湖星尘（1,250 粒子）**、**3D 飘雪与前景散景（860 粒子）**、**穹顶深空繁星（920 粒子）**。
6. **Pass 5 — 交互上升星尘 (`sparkProg`)**：动态 VBO 渲染轻触画布或点击「星愿」后螺旋旋升向顶星收拢的金色星尘。
7. **Pass 6 — 顶星光学衍射光晕 (`flareProg`, mode=0)**：面向镜头的 3D 广告牌绘制锐利炽白星核、圆形香槟辉光与纤细八芒衍射射线（不受移动端 `gl_PointSize` 上限裁剪）。

### 3.2 性能动态平衡机制
- 所有静态粒子在初始化阶段按 `lod` 优先级升序排列（顶星、星愿光球等核心视觉元素锁定在低 `lod` 区间，确保省电档不丢失主体美感）。
- 动态切换画质或帧率自动降档时，仅缩短 `gl.drawArrays(gl.POINTS, 0, activeCount)` 绘制长度并调整 `currentDpr`，**零 CPU 缓冲重建开销**。
- 内置 `fpsSampleWindowMs (1600ms)` 实时帧率采样：自动模式下连续 2 次低于 `41fps` 依次降档（`high -> balanced -> eco`），页面切后台（`visibilitychange`）自动暂停渲染省电。

### 3.3 面向 V2.0 预留的全局扩展接口
`index.html` 已在 `window.ChristmasWishesApp` 暴露以下运行时钩子，V2.0 可直接调用或扩展而无需推翻渲染核心：
- `version`: `'1.0.0'`
- `config`: 顶层 `CONFIG` 对象引用
- `camera`: 实时相机状态（`yaw`, `pitch`, `targetYaw`, `targetPitch`, `zoomScale`, `targetZoomScale`, `autoRotate` 等）
- `quality`: 画质与 FPS 监控状态
- `triggerWishPulse(worldX, worldZ)`: 触发一次星愿涟漪与上升星尘
- `resetCameraView()`: 优雅回正镜头
- `getStats()`: 返回当前 `fps`, `tier`, `dpr`, `activeMainParticles`, `activeRefParticles`

---

## 4. 关键配置说明（位于 `index.html` `<script>` 顶部 `CONFIG`）

| 配置模块 | 关键字段 | 作用说明 |
| --- | --- | --- |
| `CONFIG.palette` | `skyZenith/Mid/Horizon`, `auroraTeal/Blue/Violet`, `pineInner/Mid/TipGold/TipIce`, `warmHeart`, `ribbonGold/Rose/Ice`, `ornaments`, `starCore/Halo` | 全局电影冬夜配色板（RGB 0..1），V2.0 实现「多主题换肤」可直接替换此对象并重新生成/上传粒子缓冲 |
| `CONFIG.tree` | `tiers (11)`, `foliageCount (14200)`, `ornamentCount (108)`, `boughDroop (0.28)`, `baseRadius (1.62)`, `starY (2.24)`, `floorY (-1.88)` | 控制树体造型、垂枝层级、体积与星顶/冰面高度 |
| `CONFIG.ribbons` | `goldParticles/Turns`, `roseParticles/Turns`, `iceParticles/Turns`, `pulseSpeed` | 控制三重螺旋星轨密度、缠绕圈数与流光脉冲速度 |
| `CONFIG.atmosphere` | `skyStarCount`, `snowCount`, `groundDustCount`, `reflectionRatio`, `reflectionOpacity`, `auroraStrength` | 控制冬夜星空、飘雪散景、冰面倒影与极光强度 |
| `CONFIG.camera` | `fovDesktop (41)`, `fovMobile (46)`, `defaultYaw/Pitch`, `minPitch/maxPitch`, `minZoomScale/maxZoomScale`, `damping`, `autoRotateSpeed`, `idleResumeMs` | 控制桌面/移动端首屏构图与拖拽缩放阻尼手感 |
| `CONFIG.performance` | `presets (high / balanced / eco)`, `lowFpsThreshold (41)`, `downgradeStrikes (2)` | 控制三档密度/DPR 与移动端自动帧率保护策略 |

---

## 5. 运行与部署方式

- **本地预览**：
  ```bash
  cd ~/Desktop/创意空间/3d-christmas-tree
  python3 -m http.server 8788 --bind 127.0.0.1
  # 访问 http://127.0.0.1:8788/
  ```
- **直接双击打开**：因无 CORS 外部资源请求，直接用现代浏览器打开 `index.html` 亦可运行。
- **GitHub Pages 部署（待仓库所有者确认）**：仓库为公开仓库，根目录即含 `index.html`，启用 GitHub Pages（`main` 分支根目录）后即可直接生成静态分享链接，无需任何构建工作流。

---

## 6. 测试与验证记录（V1.0）

已通过本地静态服务（`http://127.0.0.1:8788/`）在真实浏览器环境完成两轮视觉调优与多端验证：

1. **控制台与 WebGL 状态**：
   - 桌面端（`1440×900`）与移动端竖屏（`390×844`）均 **0 控制台报错**。
   - WebGL 正常激活，`#fallback` 降级提示保持隐藏。
2. **视觉迭代与确认**：
   - 首版存在枝叶偏稀疏、星轨色彩偏淡、顶星核心略显菱形过曝、冰环过粗的问题；
   - 优化版已重构为 11 层真实拱形垂枝结构、提升冷杉翠绿与琥珀暖心饱和度、精雕八芒星锐利衍射射线、柔化冰湖星环，并加入星轨顶端周长衰减收束，视觉层次与电影感显著提升。
3. **交互功能验证**：
   - 鼠标拖拽旋转、滚轮缩放响应顺滑，首次交互后底部手势引导文字自动渐隐。
   - 点击「星愿」按钮正常释放上升星尘与冰面星环涟漪。
   - 点击「重置」平滑回正至初始视角；「画质」按钮可循环切换 `画质·自动 → 高画质 → 均衡 → 流畅`。
4. **移动端首屏构图验证（`390×844`）**：
   - 顶部标题（`y=14, h=39.5`）居中位于顶星上方，底部控制栏（`y=787, h=41`）位于冰湖倒影下方，全树与冰面倒影在首屏内完整呈现，无遮挡、无裁剪。

---

## 7. 已知限制

1. **未包含真实真机性能压测数据**：当前验证基于桌面浏览器及 390×844 移动端视口仿真，iOS 低端机型（如 iPhone SE / 老款安卓）的真实 GPU 填充率仍建议在真机上复测微调 `eco` 档 `maxDpr` 与 `density`。
2. **尚无 `prefers-reduced-motion` 无障碍降动效开关**：对前庭敏感用户，后续可在 V2.0 中检测媒体查询并默认降低自转与飘雪速度。
3. **无外部音频/字体**：当前使用系统衬线/无衬线字体栈以保证离线稳定与零外链；在不同操作系统上中文衬线体字形会略有差异（macOS/iOS 为 `Songti SC`，Windows 为回退字体）。
4. **单通道加色混合（Additive Blending）**：粒子与光晕全部使用 `gl.ONE, gl.ONE` 加色混合，性能极高且发光通透，但若 V2.0 加入大面积不透明 3D 祝福卡片或实体礼物盒，需引入深度缓冲（`depth: true`）或独立的透明合成通道。

---

## 8. V2.0 待优化与演进方向建议

建议下一位 AI 按以下优先级在独立特性分支推进 V2.0（保留 `v1.0` tag 作为随时可回退的纯净基线）：

1. **「挂上一颗星愿」轻量浪漫祝福仪式**：
   - 允许用户输入简短祝福语与署名，点击发送后触发一颗高亮「星愿流星」沿螺旋轨迹飞入树冠，化作树上一颗专属可点击光球（点击可浮现玻璃态祝福卡片）。
2. **零后端个性化分享链接**：
   - 将收件人昵称、祝福语与主题编码至 URL Hash/Query（如 `#w=...` Base64/UTF-8 压缩），朋友点开链接即可先看到专属祝福开场，再进入互动圣诞树，天然适配 GitHub Pages 静态托管。
3. **自包含 Web Audio 音乐盒与交互音效**：
   - 使用浏览器原生 Web Audio API 合成空灵八音盒 / 钢片琴圣诞旋律（如柔和的《Silent Night》或原创冬夜和弦琶音），零外部音频依赖；在用户首次轻触后淡入播放，并让顶星光晕与星轨流光随音频能量轻柔呼吸联动。
4. **多冬夜氛围主题切换**：
   - 基于顶部 `CONFIG.palette` 扩展 2~3 套精选皮肤（如默认「极光冷杉金」、浪漫「玫瑰冰雪粉」、温暖「壁炉红金夜」），支持平滑插值过渡。
5. **进阶细节与无障碍打磨**：
   - 适配 `prefers-reduced-motion: reduce`。
   - 增加可选的「截屏保存圣诞贺卡」功能（临时开启 `preserveDrawingBuffer` 或离屏 Canvas 合成带标题与祝福语的精美 9:16 分享海报）。
   - 在移动端真机上验证 WebGL 上下文丢失恢复（`webglcontextlost` / `webglcontextrestored`）。

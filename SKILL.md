---
name: webxr-mr
description: "希彼赫的 Quest 3 WebXR / MR 工程与审美基线：单文件 HTML + importmap + Three.js 的固定骨架、passthrough 透明与 stencil portal 的正确写法、手部追踪与捏合判定、instancing + GPU 动画的组织方式，以及手感（阻尼系数、迟滞阈值、生命周期时长）和配色（近黑冷底 + 单一高饱和点缀）的具体实测数值。凡是新建、修改、调试任何 immersive-ar / passthrough / 手势交互作品——撕破现实、藤蔓、MR 下雨、微缩场景、粒子显影——都必须先读本 skill 再写代码，避免每次重讲一遍审美和踩过的坑。Use this whenever the task involves WebXR immersive-ar, Quest 3 passthrough, hand tracking, Three.js shaders, or spatial interaction, even if the user doesn't mention this skill."
---

# WebXR / MR 工程与审美基线

本文从三份已上真机的作品反推固化：`mr-rain`（MR 下雨）、`qilixiang`（七里香藤蔓）、`what_if_the_reality_2`（撕破现实 M2c）。
**所有数值都是真机调出来的，不是推导出来的。** 新项目从这些数开始调，不要从 0.5 开始。

---

## 一、技术栈（不讨论，直接用）

```html
<script type="importmap">
{ "imports": {
  "three": "https://cdn.jsdelivr.net/npm/three@0.178.0/build/three.module.js",
  "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.178.0/examples/jsm/"
}}
</script>
```

- **单文件 HTML**：HTML + CSS + JS 全在一个文件里，源码内按 `// ===== src/xxx.js =====` 分段注释，逻辑上分模块、物理上不分文件。零构建、零 npm。
- **Three.js 0.178.0**。⚠️ `mr-rain` 停在 0.166.0，新项目一律 0.178.0。
- **CDN 用 jsdelivr**（cdnjs 在 Quest 网络上已确认被拦）。演示日版本全量本地打包 `libs/`。
- **调试期可挂 lil-gui**（`mr-rain` 用了 `lil-gui@0.21.0` 做全参数面板 + `rain-config.json` 导出）；交付版删掉。
- **不引入** React、构建工具、包管理器、物理引擎、three-mesh-bvh。

---

## 二、文件骨架（每个作品都一样的那几段，照抄）

### 2.1 顶层结构，顺序固定

```
<style>          →  #app 全屏 + #hud 左上角 + #err 左下角 + 进入按钮居中
<script importmap>
<script type="module">
  CFG   { }      →  全部可调参数，中文注释写「调它改什么手感 · [推荐区间] 单位」
  ASSETS { }     →  素材路径集中，方便整包替换
  ── 渲染器 / 场景 / 相机
  ── GLSL 共享片段（多处复用的 shader 逻辑只写一份字符串）
  ── 场景构建
  ── 桌面交互（鼠标模拟手势）
  ── XR 进入 / 退出
  ── 手部追踪
  ── setAnimationLoop
  ── 启动 IIFE
```

### 2.2 CFG 注释格式（不可协商）

```js
fallSpeed: 2.8845,  // 下落速度 (m/s)。★卡通感核心：别往真实的 8 靠，否则雨是断续虚线
leafDroop: 0.45,    // 向重力方向垂坠的混合比;0=不垂 1=全垂,垂=柔 · [0.2–0.7]
darkWidth: 0.055,   // 暗边从破口边缘向外渗透的宽度(米)
```

每项必须有：**单位** + **调大调小分别变成什么** + **推荐区间**。
`★` 标记「这个调错了整个效果就假了」的核心参数。`⚠️` 标记已知风险。

### 2.3 渲染器（三个文件写法不一，以此为准）

```js
const renderer = new THREE.WebGLRenderer({
  antialias: true,
  alpha: true,       // passthrough 前提
  stencil: true,     // 用到 portal 时必须显式写，见 §六.1
});
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.xr.enabled = true;
scene.background = null;
```

### 2.4 桌面 ⇄ XR 的背景切换（三个文件都有，写法应统一成这个）

桌面模式要不透明底（能看清形状），进 XR 要透明（漏 passthrough），退出再切回来。

```js
renderer.setClearColor(0x0a0d12, 1);        // 桌面：不透明冷底
// 进入 XR：
renderer.setClearAlpha(0);
// session end：
renderer.setClearAlpha(1);
```

### 2.5 错误渲染到 DOM（头显里看不到 console）

```js
const errEl = document.getElementById('err');
const showErr = (m) => { errEl.textContent = String(m); console.error(m); };
```
session 请求失败、feature 缺失、素材 404，全部 `showErr`。HUD 常驻显示当前参考空间类型 / 生效 provider。

### 2.6 进入 XR 的标准流程

```js
if (!navigator.xr) { showErr('未检测到 WebXR，请在 Quest 3 浏览器打开'); return; }
const ok = await navigator.xr.isSessionSupported('immersive-ar').catch(() => false);
if (!ok) { showErr('此浏览器不支持 immersive-ar'); return; }

const session = await navigator.xr.requestSession('immersive-ar', {
  requiredFeatures: [],                    // 不强制任何有界空间
  optionalFeatures: ['unbounded', 'local-floor', 'hand-tracking', 'dom-overlay'],
  domOverlay: overlay ? { root: overlay } : undefined,
});
refSpaceType = await pickReferenceSpace(session);   // 见下
await renderer.xr.setSession(session);
```

**参考空间按优先级探测降级**（`qilixiang` 的写法，最完整）：

```js
async function pickReferenceSpace(session) {
  for (const type of ['unbounded', 'local-floor', 'local']) {
    try {
      await session.requestReferenceSpace(type);
      renderer.xr.setReferenceSpaceType(type);
      return type;
    } catch (e) { /* 试下一个 */ }
  }
  throw new Error('无可用参考空间');
}
```
`unbounded` 让人走出 guardian 圈还能继续追踪。HUD 要显示当前拿到的是哪一种——这是「为什么我走两步就飘了」的唯一排查手段。

⚠️ 顺序有硬约束：
- `setFramebufferScaleFactor()` 必须在 `setSession()` **之前**
- `setFoveation()` 必须在 `setSession()` **之后**

### 2.7 关节读取

```js
function jointVec(frame, refSpace, hand, name, out) {
  const j = hand.get(name); if (!j) return false;
  const pose = frame.getJointPose && frame.getJointPose(j, refSpace);
  if (!pose) return false;
  out.set(pose.transform.position.x, pose.transform.position.y, pose.transform.position.z);
  return true;
}
```
遍历 `session.inputSources`，用 `src.hand` 判有无手追、`src.handedness` 判左右。
手柄兜底：`src.gripSpace` → 沿 `-Z` 前伸 0.08m 当笔尖；再兜底 `src.targetRaySpace`。

### 2.8 主循环

```js
const clock = new THREE.Clock();
let simTime = 0;                  // 自累加时间源
renderer.setAnimationLoop((_t, frame) => {
  const dt = Math.min(clock.getDelta(), 0.05);   // 夹住，防切标签回来炸掉
  simTime += dt;
  if (frame) { /* 手部 / 命中 / 事件 */ }
  system.update(dt);
  renderer.render(scene, camera);
});
```
**`clock.getDelta()` 与 `getElapsedTime()` 绝不混用**，需要绝对时间就自己累加 `simTime`。

---

## 三、手感数值（实测基线）

| 项 | 值 | 出处 / 说明 |
|---|---|---|
| 撕口张开阻尼 | `openDamp 0.16` | reality_2，跟手感强的量 |
| 桌面视差阻尼 | `parallaxDamp 0.06` | reality_2，有重量的量 |
| 捏合进入阈值 | `pinchEnter 0.0295` m | mr-rain 实测 |
| 捏合退出阈值 | `pinchExit 0.045` m | 迟滞比 ≈ 1.5×，防抖 |
| 单阈值捏合 | `handPinchDist 0.035` m | reality_2，无迟滞版 |
| 抓取生效距离 | `grabReach 0.22` m | 手离交互面多远还算「抓住」 |
| 抓角判定半径 | `handleRadius 0.16` m | 超出＝什么也不做，平时锁死 |
| 握拳判定 | `fistCurlRatio 1.25` | 指尖均距/掌长 低于此＝握拳 |
| 触发冷却 | `fistCooldown 0.9` s | 防连触 |
| 停手锁定 | `settleTime 1.0` s / `settleSpeed 0.04` m/s | 手停下就锁死，之后漂移不影响 |
| 追踪丢失判定 | 腕位 0.5s 无变化 | 追踪中的手必有微抖，完全冻结＝丢了 |
| One-Euro 平滑 | `minCutoff 0.8` / `beta 0.5` | 从 MR蝴蝶 沿用，跨项目通用 |
| 叶片展开 | `0.55` s，过冲 `1.06` | 慢一点更柔 |
| 花瓣开放 | `0.9` s，过冲 `1.07` | 比叶更慢更柔 |
| 浆果弹出 | `0.45` s，过冲 `1.15` | 果实要更弹 |
| 水花全程 | `0.35` s | ★长了就「软」，脆感靠短 |
| 齐放错峰 | `bloomWaveTime 0.6` s | 0＝完全同时（假），小值＝涟漪 |
| 风摆幅 | `windAmp 0.014` / 频率 `1.4` | 务必极小，只求活着不求飘 |

**规则：**

1. **连续量一律阻尼逼近** `v += (target - v) * damping`。跟手的量 0.12–0.20，有重量的量 0.05–0.08。
2. **生长/衰减用 `1 - exp(-t/τ)`**，单调无 overshoot。
3. **例外**：一次性的「弹出/展开」末端允许 1.06–1.15 的轻微过冲回弹，这是生命感来源，不是 overshoot 违规。持续量禁止过冲。
4. **所有二值判定必须迟滞**：进入阈值 < 退出阈值，比例约 1.5×。
5. **追踪丢失必须主动松开手势**，否则状态卡在最后一帧。
6. **密度按面积恒定**，不按数量：`启用数 = 密度 × 强度 × 面积`。缩小区域不能让密度暴涨。
7. **随机数不许合并**。已踩：把「相位」和「启用序位」共用一个随机数，结果雨变小的时候看到的是一条上下扫动的雨带，不是雨变小。

---

## 四、配色（三个作品共享同一套结构）

**结构 = 近黑冷底 + 冷灰文字 + 单一高饱和点缀色。**

| 角色 | mr-rain | qilixiang | reality_2 |
|---|---|---|---|
| 页面底 | `#0b0e12` | `#0e1a12` | `#0a0d12` |
| 主文字 | `#dfe7ef` | `#e7f5e6` | `#cfe` |
| 次文字 | — | — | `#a9c0dc` / `#8fa6c2` |
| 强调色 | `#5fd8ff` 青 | `#57d06a` 绿 | `#4fd39a` 青绿 |
| HUD 底 | `rgba(10,14,20,.72)` | `rgba(14,26,18,.66)` | — |

**规则：**

- **底色是「近黑但不是黑」**，明度 4–10%，永远带冷偏移（蓝或绿），从不用 `#000`。
- **一个作品只有一个强调色**，饱和度高、明度高，只用在按钮 / 选中态 / 边框，不铺面积。
- **HUD 一律 `backdrop-filter: blur(6px)` + 半透明同色底**。
- **暗部带暖偏移**：`darkWarm [0.06, 0.045, 0.035]`（撕口断面的纸/布纤维感）。冷底 + 暖暗部是签名。
- **冷光点缀极弱**：`vec3(0.30, 0.42, 0.58) × 0.05` 墨蓝唇边，几乎不可见。宁可关掉也不要看得见的发光框。
- **降饱和收束**：`col = mix(vec3(luma), col, 0.45) * 0.62`（撕口封面），`leafHueJitter 0.05` / `leafBrightJitter 0.12`（逐实例微抖，避免整片死板）。

⚠️ **调配色必须在偏亮的灰底上调，不能在纯黑上调。**
真实 passthrough 是一个偏亮偏灰的房间。桌面预览背景要设 `bgTone 0.42`，否则黑底下看不见暗描边，一定会把亮芯调得过亮。这条是 `mr-rain` 里写了两遍的血泪。

---

## 五、passthrough / MR 专属

### 5.1 三条公理

1. **compositor 最终双眼像素读不到**，任何 Web API 都拿不到。这是架构隐私边界，不是能力缺口。
2. **所以不改现实的图像，只在现实的空间里放事件。**「撕破现实」并没有撕开真实墙——它在真手之间架了一层虚拟面，撕的是那层。不追求像素级欺骗，追求事件级说服。
3. **真实几何是共同作者**。换个房间就该长得不一样，否则本质是 VR 贴在 passthrough 上。

### 5.2 passthrough 漏出来的三件套

```js
new THREE.WebGLRenderer({ alpha: true, stencil: true })
scene.background = null
renderer.setClearAlpha(0)     // 进 XR 时
```
三样缺一不可，缺任何一样都是**静默失效**——不报错，只是黑屏或没洞。

### 5.3 stencil portal 层序

| 层 | renderOrder | colorWrite | depth | stencil |
|---|---|---|---|---|
| mask（洞轮廓） | −10 | `false` | test/write 均 `false` | `Always`, ref=42, ZPass=`Replace` |
| 封面 / 洞壁 | 0 | `true` | 正常 | — |
| 洞后世界 | 1 | `true` | 视情况 | `Equal` ref=42，三个 op 全 `Keep` |
| 唇边高光 | 20 | `true` | 均 `false` | — |

`stencilRef` 用 42 这种非 0 非 1 的值，方便和其他 pass 区分。

### 5.4 全景球（洞后世界）

```js
new THREE.SphereGeometry(15.0, 60, 40)     // panoRadius 15m
side: THREE.BackSide                        // 从内壁看
depthTest: false, depthWrite: false
```
- 素材严格 **2:1 equirect**，地平线落在 v=0.5。源图比例不对**只补边不裁宽**，裁宽破坏 360° 环绕。
- 纹理：`SRGBColorSpace` + `LinearFilter` + **`generateMipmaps = false`**（NPOT 全景图必须关）+ `ClampToEdgeWrapping`。
- **yaw 用旋转 mesh 实现，不要在 shader 里 `fract(uv.x + yaw)`**——接缝处导数跳变，mipmap 选级失控，出一条竖向糊带。
- 球心进入时锚定到头位置一次，之后固定。头平移 → 相对球心偏移 → 近壁远壁位移差 → 绕行视差，这是伪立体感的唯一来源。
- `SphereGeometry + BackSide` 从内壁看 equirect 朝向本来就对，**不需要 `scale.x = -1`**。

### 5.5 相机铁律

**相机全程由 WebXR pose 驱动，任何情况下不手动改。**
物体一旦放下就世界静止，视差全部来自观察者移动。桌面预览模式可以动相机（模拟视差），进 XR 后一行都不许碰。

### 5.6 亮背景兜底

passthrough 偏亮偏灰，纯亮色元素在白墙前会直接消失。
淡色描边靠**色相差**被看见，遇到偏蓝的亮面（带天空的窗户、蓝墙）色相差也没了。
所以最外圈要留一道极细的暗边（`outlineDark 0.35`，半宽 0.14）提供**明暗差**兜底。真机上必须专门对着白墙 / 窗户看一眼。

---

## 六、重复踩过的坑（不报错但结果错，排查成本最高）

1. **`stencil: true` 不显式写** → WebXRManager 把 context attributes 传给 XRWebGLLayer，stencil 没开则整套 portal 静默失效。
2. **`clock.getDelta()` 与 `getElapsedTime()` 混用** → 时间源打架。需要绝对时间自己累加。
3. **NPOT 全景图不关 mipmap** → 采样糊。
4. **shader 里 `fract(uv.x + yaw)` 做全景旋转** → 接缝竖向糊带。
5. **两处 shader 各写一份同样的场公式** → 水花对不上雨滴。必须提成共享 GLSL 字符串，两边拼接进去，逐字一致。同理 CPU 侧的镜像实现要有对齐断言。
6. **随机数复用**（相位 ↔ 启用序位）→ 减少数量时看到的是「一条扫动的带」而非「变稀疏」。
7. **锯齿数不取整** → uv 接缝断开（`Math.round(crownScallops)`）。
8. **quad 半边长没容下过冲后的最大半径** → 环被自己的 quad 切掉。
9. **AudioContext 出生即 suspended**，且**进入沉浸式会话时 Quest 会再挂起一次**。按钮点击那次 `resume()` 会被会话切换清掉，必须在 session 建立后再 resume 一次，否则「进 MR 后没声音」。
10. **透明实例排序无解** → 薄片一律 `alphaTest: 0.5` + `transparent: false` + `depthWrite: true`，走不透明管线。
11. **DOM 更新写在主循环里** → 每帧碰布局。改成每 6 帧一次。
12. **追踪丢失不主动松手** → 状态卡在最后一帧的拖拽姿态。
13. **`depth-sensing` 缺 init 字典直接抛错**，用不到就别放进 `optionalFeatures`。
14. **别依赖 `mesh-detection`**，不在 Meta 官方 MR 文档里。

---

## 七、instancing 与 GPU 动画

- 每种资产一张 `InstancedMesh`，`instanceMatrix.setUsage(THREE.DynamicDrawUsage)`。
- 逐实例数据走 `InstancedBufferAttribute`（`aSeed` / `aVar`，vec4 打包），CPU 只在生成那一帧写一次，之后不再碰。
- 用 `geo.instanceCount` 控制实际绘制数量，不要销毁重建。
- 需要 CPU 逐帧更新的（骨节生长）才 `setMatrixAt` + `instanceMatrix.needsUpdate = true`。
- 容量在 CFG 里写死并注明算式：`berryCapacity: 40, // 3藤×3簇×4=36 · [24–56]`。
- **纹理程序化生成**：`canvas` 画剪影 + 渐变 + 脉络 → `CanvasTexture` + `colorSpace = SRGBColorSpace`。不依赖外部图片。

---

## 八、部署与验证

- `npx serve` + `adb reverse`，端口池 8446–8451。**严禁任何隧道 / 公网穿透。**
- 走 `adb reverse` 后 Quest 访问 `http://localhost:<port>`，localhost 是 secure origin，WebXR 全部可用，**不需要 HTTPS 和自签证书**。
- 不能跑无头浏览器：`node --check` 静态语法 + Python(numpy) 验数学（四元数对齐、曲线无 overshoot、间距分布、角度单调性）。
- 交付前跑一次验证脚本，这是纪律不是可选项。

---

## 九、待确认（本文从代码反推，这几处需要真机或本人确认）

1. `openDamp 0.16` 与「阻尼 0.03–0.08」的既有说法不一致。推测撕口是「要跟手」的量、视差是「要有重量」的量，两类适用不同区间——是否成立？
2. `mr-rain` 停在 three 0.166.0，是刻意的还是没升？升 0.178 有已知障碍吗？
3. `leafUnfurlOvershoot 1.06` 这类末端回弹，是「审美红线的例外」还是「当时还没定红线」？
4. `mr-rain` 的描边色被调成近白（`#d2e1f4`），文件头自己标了警告说等于放弃了暗描边——真机上对着白墙看过了吗，结论是什么？

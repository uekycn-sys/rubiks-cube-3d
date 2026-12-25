---
digest_commit: 42694cc
project: rubiks-cube-3d
---

## 1. 系统心智模型与主链路

`rubiks-cube-3d` 是一个基于 **React 18 + TypeScript + Vite + Tailwind CSS + Three.js** 的纯前端 3D 魔方应用（零后端依赖），包含五大工作模式：**层先法学院 (`learn`)**、**实景录入 (`paint`)**、**AI 分步教学 (`tutor`)**、**20 关固定闯关 (`level`)** 与 **随机竞速 (`free`)**。

**核心数据流与状态流转：**
1. **统一 54 贴片表示 (`U/R/F/D/L/B` + 未涂色 `X`)**：全局采用标准手持基准坐标系——**白顶(`U`) · 绿前(`F`) · 红右(`R`) · 黄底(`D`) · 橙左(`L`) · 蓝背(`B`)**；所有 2D/3D 录入、物理校验、求解器与动画均以该 54 字符状态串为单一事实源。
2. **双引擎求解链路**：
   - **层先法教学引擎 (`src/core/lblSolver.ts`)**：纯 TypeScript 确定性 7 阶段教学求解（底十字 → 底角块 → 中层棱 → 顶十字 → 顶全白 → 顶四角 → 顶四棱），产出带口诀、节奏拍点、观察提示与推荐视角的 `LblChunk[]`。
   - **最优解引擎 (`src/core/solverService.ts`)**：`<= 8` 步浅层状态优先走 `src/core/exactSolver.ts` 双向 Meet-in-the-Middle 精确求最短解；更深状态在浏览器端委托 `src/core/solverWorker.ts`（Web Worker 封装 `cubejs` Kociemba 两阶段算法，主线程零卡顿），在 Node/Vitest 端直接原生调用 `cubejs`。
3. **录入 → 校验 → 教学闭环**：
   - 用户通过 3D 射线拾取、2D 十字展开图 (`NetEditor.tsx`) 或摄像头扫描 (`CameraScannerModal.tsx` + `colorClassifier.ts` CIELAB 动态中心色校准与负环消除全局最优 9×6 分配) 修改 `paintFacelets`。
   - `cubeStore.ts` 每次变更即时触发 `validateCubeState()` 5 重物理合法性校验（完整度、各色严格 9 块、角/棱物理存在与唯一性、朝向守恒、置换奇偶校验）。
   - 校验通过后调用 `store.setupTutor()` 生成每一步的确定性快照 `historyFacelets[]` 与中文手法指南 `instructions[]`，交由 `TutorControlPanel.tsx` 驱动 `CubeEngine` 执行 3D 高亮盒与发光弧形箭头指引。
4. **3D 渲染与交互闭环 (`src/engine/CubeEngine.ts`)**：
   - 26 个物理小块 + 54 贴片基于 `RoundedBoxGeometry` 与 `RoomEnvironment` PBR 渲染。
   - 每次转动通过临时 `pivot` 节点挂接目标层 9 个小块执行 `easeInOutCubic` 插值，落地后重新挂回 `cubeRoot`、坐标 `Math.round` 并四元数正交吸附（零浮点漂移）。
   - 玩法模式下点击贴片即锁定 `OrbitControls`，通过贴片当前世界法线与屏幕投影切向叉乘计算物理力矩（`N × D`）判定拖拽方向，确保任意视角下转层直观。
5. **音频与持久化**：`SoundManager.ts` 基于 Web Audio API 纯代码合成音效（零静态音频文件）；关卡解锁、三星评定、竞速 PB 与历史记录、静音偏好均持久化至 `localStorage`。

---

## 2. 文件-符号路由索引表

| 路径 | 核心职责 | 关键导出符号 | 上下游依赖 |
| :--- | :--- | :--- | :--- |
| `src/main.tsx` | React 应用入口挂载 | 默认挂载 `App` | 依赖 `src/App.tsx`, `src/index.css` |
| `src/App.tsx` | 顶层双栏布局、5 模式切换、全局键盘监听(`U/D/L/R/F/B`)与 `CubeEngine` 生命周期管理 | `App` (default) | 调度 `CubeEngine`, `store`/`useCubeStore`, `soundManager`, `LEVELS`, 各模式面板 |
| `src/index.css` | Tailwind 指令、毛玻璃工具类、滚动条与触控样式 | `.glass-panel`, `.glass-pill`, `.glass-button`, `.no-scrollbar` | 被 `src/main.tsx` 引入 |
| `src/core/types.ts` | 核心类型、Singmaster 动作表、面偏移与中心块常量 | `Face`, `FaceletColor`, `Move`, `ALL_MOVES`, `INVERSE_MOVES`, `FACE_OFFSETS`, `CENTER_INDICES`, `SOLVED_FACELETS`, `ValidationResult`, `LblStageId`, `LblSolution`, `StepInstruction`, `AppMode`, `ColorTheme` | 零内部依赖，全项目基础类型源 |
| `src/core/cubeState.ts` | 54 贴片状态机、预计算 18 种动作置换与随机打乱生成 | `CORNER_FACELETS`, `EDGE_FACELETS`, `CORNER_COLORS`, `EDGE_COLORS`, `CENTER_FACELETS`, `MOVE_PERMUTATIONS`, `CubeState` | 依赖 `types.ts`, `cubejs` |
| `src/core/cubeValidator.ts` | 5 重物理合法性严格校验器 | `validateCubeState` | 依赖 `types.ts`, `cubeState.ts` |
| `src/core/colorClassifier.ts` | sRGB→CIELAB 转换、抗阴影加权 ΔE 与基于 6 中心块的负环消除全局最优配色求解 | `RgbColor`, `LabColor`, `ALL_FACES`, `SCAN_ORDER`, `DEFAULT_LAB_CENTROIDS`, `rgbToLab`, `deltaELabWeighted`, `classifyLabAgainstCentroids`, `calibrateAndSolveColors`, `sampleGrid3x3FromCanvas` | 依赖 `types.ts`；服务 `CameraScannerModal.tsx` |
| `src/core/exactSolver.ts` | `<= 8` 步浅层状态的双向 Meet-in-the-Middle 精确最短解求解器 | `findExactShortSolution` | 依赖 `types.ts`, `cubeState.ts`；被 `solverService.ts` / `solverWorker.ts` 调用 |
| `src/core/lblSolver.ts` | 纯 TS 7 阶段层先法教学求解器、进度评估与分阶段练习生成 | `LBL_STAGES`, `conjugateFace`, `conjugateMove`, `conjugateMoves`, `evaluateLblProgress`, `solveLBL`, `generateStagePracticeState`, `getInverseMovesSequence` | 依赖 `types.ts`, `cubeState.ts` |
| `src/core/moveTranslator.ts` | Singmaster 记法→中文大白话手法指南及 LBL 分块元信息增强 | `MOVE_METADATA_TABLE`, `translateMove`, `translateSolution`, `translateLblSolution` | 依赖 `types.ts`, `lblSolver.ts` |
| `src/core/solverService.ts` | 统一求解门面（浏览器 Worker / Node 原生双环境） | `initSolver`, `solveCube` | 依赖 `types.ts`, `exactSolver.ts`, `solverWorker.ts`, `cubejs` |
| `src/core/solverWorker.ts` | 独立线程运行 Kociemba 两阶段算法与浅层精确解 | Worker `onmessage` (`INIT`, `SOLVE`) | 依赖 `exactSolver.ts`, `cubejs` |
| `src/data/levels.ts` | 20 关 4 章节闯关配置与 7 大世界级艺术花式图案库 | `LevelConfig`, `PatternConfig`, `LEVELS`, `PATTERNS` | 依赖 `types.ts` |
| `src/engine/CubeEngine.ts` | Three.js 3D 魔方引擎（建模、拾取、队列动画、正交吸附、相机预设、力矩拖拽判定与教学高亮） | `CameraViewPreset`, `CubeEngineCallbacks`, `CubeEngine` | 依赖 `three`, `types.ts`, `cubeState.ts`, `themes.ts`, `arrowHelper.ts` |
| `src/engine/arrowHelper.ts` | 3D 目标层发光线框与双向对称弧形方向箭头生成器 | `createLayerHighlight`, `createCurvedArrow` | 依赖 `three`, `types.ts` |
| `src/engine/themes.ts` | 4 套配色主题与面-色名-十六进制映射 | `CubePalette`, `THEME_PALETTES`, `FACE_TO_COLOR_NAME`, `COLOR_TO_HEX_STRING` | 依赖 `types.ts` |
| `src/audio/SoundManager.ts` | Web Audio API 纯代码合成音效单例（磁吸/点击/涂色/胜利/错误） | `soundManager` | 零内部依赖，使用 `localStorage` |
| `src/store/cubeStore.ts` | 轻量发布-订阅全局状态机（涂色、校验、教学快照、闯关、学院跳转） | `BLANK_PAINT_FACELETS`, `AppState`, `store` | 依赖 `types.ts`, `cubeValidator.ts`, `moveTranslator.ts`, `cubeState.ts` |
| `src/store/useCubeStore.ts` | `cubeStore` 的 React Hook 订阅封装 | `useCubeStore` | 依赖 `cubeStore.ts` |
| `src/components/common/QuickTurnBar.tsx` | 底部可折叠快捷转动盘（支持 180° 建议 `×2` 高亮） | `QuickTurnBar` | 依赖 `types.ts`, `CubeEngine` |
| `src/components/learn/LblLearnPanel.tsx` | 层先法学院主交互面板（手把手/看公式/盲打实战、纠错撤销、分段示范） | `LblLearnPanel` | 依赖 `CubeEngine`, `cubeState.ts`, `lblSolver.ts`, `moveTranslator.ts`, `store`, `soundManager`, `LblCheatSheetModal.tsx` |
| `src/components/learn/LblCheatSheetModal.tsx` | 层先法 7 步通关秘籍图谱弹窗（支持一键切入专项练习） | `LblCheatSheetModal` | 依赖 `lblSolver.ts`, `types.ts` |
| `src/components/levels/LevelPlayOverlay.tsx` | 闯关进行中面板（步数/倒计时、AI 提示/全自动演示、三星结算与存档） | `LevelPlayOverlay` | 依赖 `levels.ts`, `CubeEngine`, `solverService.ts`, `moveTranslator.ts`, `soundManager`, `store`, `canvas-confetti` |
| `src/components/levels/LevelSelectModal.tsx` | 4 章节 20 关选择弹窗与星级展示 | `LevelSelectModal` | 依赖 `levels.ts`；读写 `localStorage` |
| `src/components/paint/RealCubePaintPanel.tsx` | 实景录入主面板（方位基准、视角对齐、2D/3D 联动、校验条与求解入口） | `RealCubePaintPanel` | 依赖 `useCubeStore`, `store`, `NetEditor`, `PaintPalette`, `CameraScannerModal`, `solverService`, `lblSolver`, `soundManager` |
| `src/components/paint/NetEditor.tsx` | 2D `U / L-F-R-B / D` 十字展开图编辑器（中心锁定、异常红框闪烁） | `NetEditor` | 依赖 `types.ts`, `cubeState.ts`, `themes.ts` |
| `src/components/paint/PaintPalette.tsx` | 6 色调色板+橡皮擦+快捷键(`1-6`, `0/E`)+实时 `n/9` 计数 | `PaintPalette` | 依赖 `types.ts`, `themes.ts` |
| `src/components/paint/CameraScannerModal.tsx` | 实时摄像头 6 面扫描模态框（自动稳定连拍、前后/外接镜头切换、中心色校准） | `CameraScannerModal` | 依赖 `types.ts`, `colorClassifier.ts`, `themes.ts`, `soundManager` |
| `src/components/speedrun/SpeedrunPanel.tsx` | 自由竞速面板（WCA 空格计时、TPS、PB/历史存档、打乱与花式图案、实时 LBL 进度） | `SpeedrunPanel` | 依赖 `CubeEngine`, `cubeState.ts`, `levels.ts`, `soundManager`, `store`, `solverService`, `lblSolver` |
| `src/components/tutor/TutorControlPanel.tsx` | AI 教学控制台（连播/跟练、4 档倍速、单步/重播/回退、LBL/Kociemba 切换、步骤胶囊轴） | `TutorControlPanel` | 依赖 `useCubeStore`, `store`, `CubeEngine`, `cubeState.ts`, `solverService`, `lblSolver`, `TutorCompletionModal` |
| `src/components/tutor/TutorCompletionModal.tsx` | 教学完成礼花庆祝弹窗 | `TutorCompletionModal` | 依赖 `canvas-confetti` |
| `tests/colorClassifier.test.ts` | CIELAB 转换、冷暖偏色恢复与 9×6 约束单测 | Vitest 用例 | 被测 `colorClassifier.ts`, `cubeState.ts`, `cubeValidator.ts` |
| `tests/cubeEngine.test.ts` | 配色主题、3D 箭头/高亮层与世界法线拖拽判定单测 | Vitest 用例 | 被测 `themes.ts`, `arrowHelper.ts`, `CubeEngine.ts` |
| `tests/cubeState.test.ts` | 18 种动作与 `cubejs` 对齐、逆元/周期封闭性与打乱合法性单测 | Vitest 用例 | 被测 `cubeState.ts`, `cubejs` |
| `tests/cubeValidator.test.ts` | 正例与 6 类物理违规（未填/数量/中心/非法块/重复块/角棱朝向/奇偶）单测 | Vitest 用例 | 被测 `cubeValidator.ts` |
| `tests/lblSolver.test.ts` | 层先法 7 阶段求解与课程生成单测（附件源码末尾被截断） | Vitest 用例 | 被测 `lblSolver.ts`, `moveTranslator.ts`, `levels.ts` |
| `tests/levels.test.ts` | 关卡配置测试（附件目录树存在，源码未展开） | Vitest 用例 | 对应 `src/data/levels.ts` |
| `tests/moveTranslator.test.ts` | 手法翻译测试（附件目录树存在，源码未展开） | Vitest 用例 | 对应 `src/core/moveTranslator.ts` |
| `tests/solver.test.ts` | 求解器测试（附件目录树存在，源码未展开） | Vitest 用例 | 对应 `src/core/solverService.ts` / `exactSolver.ts` |
| `tests/tutorStore.test.ts` | 教学状态机测试（附件目录树存在，源码未展开） | Vitest 用例 | 对应 `src/store/cubeStore.ts` |
| `package.json` | 依赖与脚本（`dev`/`build`/`preview`/`test`） | npm scripts | 核心运行时: `three`, `react`, `cubejs`, `canvas-confetti`, `lucide-react` |
| `.github/workflows/deploy.yml` | GitHub Actions 自动测试、构建与 Pages 部署流水线 | CI job `build`, `deploy` | `main` 分支触发，`npm ci` → `npm run test` → `npm run build` |
| `index.html`, `public/manifest.webmanifest`, `tailwind.config.js`, `postcss.config.js`, `tsconfig.json`, `vite.config.ts` | 入口页面、PWA 清单与构建/样式/TS 配置（后两项源码未在附件展开） | 配置项 | 构建基础设施 |

---

## 3. 硬性约束与历史踩坑备忘

1. **手持坐标系绝对统一**：全局锁定 **U=白(顶)、F=绿(前)、R=红(右)、D=黄(底)、L=橙(左)、B=蓝(背)**，6 个中心块索引 `[4, 13, 22, 31, 40, 49]` 在录入与校验中严格锁定不可修改。
2. **零外部音频资源依赖**：所有音效必须通过 `SoundManager.ts` 的 Web Audio API 纯代码合成，严禁引入 `.mp3`/`.wav` 静态资产。
3. **3D 引擎防漂移与防泄漏红线**：
   - `CubeEngine.executeMoveAnimation()` 与 `cancelAnimations()` 结束时，必须把 `pivot` 内子块重新 `attach` 回 `cubeRoot`，并对 `position` 执行 `Math.round`、`quaternion` 正交吸附至 `π/2` 整数倍；确保无孤儿块残留在 `pivot`。
   - 拖拽转层必须使用贴片**当前世界法线** (`transformDirection(sticker.matrixWorld)`)，严禁依赖过时的 `userData.initialFace`。
   - `destroy()` 必须断开 `ResizeObserver`、移除 `window` 事件监听、取消 RAF 并释放 geometry/material/controls/renderer。
4. **求解线程隔离与浅层加速**：浏览器端 `cubejs` Kociemba 求解必须在 `solverWorker.ts` 中运行，避免阻塞主线程；`<= 8` 步状态先经 `exactSolver.ts` 精确求最短解（注意 `reverseTableDepth4` 为懒加载单例）。
5. **异步演示竞态防护**：`LblLearnPanel`、`LevelPlayOverlay`、`SpeedrunPanel`、`TutorControlPanel` 均通过递增的 `sessionIdRef` + `isProgrammaticRef` / `isAiDemoRef` 防止暂停、卸载或切关后旧循环继续修改魔方状态或误计步数。
6. **层先法 `local` 视角约定**：`lblSolver.ts` 固定底黄(`D`)顶白(`U`)，全程不翻魔方；所有阶段均通过 `conjugateMove(s)` 做 Y 轴共轭变换，确保与 `QuickTurnBar` 和 3D 箭头坐标系一致。
7. **摄像头采样坐标换算**：`CameraScannerModal.tsx` 对 `<video>` 使用了 `object-cover`，采样时必须显式计算缩放比与裁剪偏移后再 `drawImage` 到 `90×90` 离屏 canvas；退出/完成时必须 `track.stop()` 释放摄像头；弹窗通过 `createPortal(..., document.body)` 避免层级裁切。
8. **CI 与相对路径**：`index.html` 与 `manifest.webmanifest` 使用 `./` 相对路径以兼容 GitHub Pages 子路径；`npm run build` 会先执行 `tsc && vite build`，类型错误会直接阻断构建与部署。
9. **无障碍/移动端触控**：3D 画布显式设置 `touchAction: 'none'` 防止手机拖拽转层时触发页面滚动；`App.tsx` 使用 `h-[100dvh]` 适配移动端动态视口高度。

---

## 4. 常用手动验证命令清单

**Windows PowerShell**
```powershell
npm ci
npm run test
npm run build
npm run dev
npm run preview
```

**macOS & Linux**
```bash
npm ci
npm run test
npm run build
npm run dev
npm run preview
```
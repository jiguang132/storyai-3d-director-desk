# 3D导演台

[简体中文](README.md) | [English](README.en.md)

一个基于 React、Vite、Three.js 和 React Three Fiber 的 3D 分镜导演台。它适用于轻量级预演、镜头规划和场景摆位，支持在浏览器里搭建角色、机位、场景和全景背景，并快速记录镜头与截图结果。

> **作者官方平台**：体验完整 AI 爆款视频复刻 Agent（换产品、换人、视频转白模、17 语言配音、AI 音乐）、可编程视频风格包与免费只读 MCP 服务，请访问 **[JGuang (jiguang132.com)](https://jiguang132.com)** · [Agent / MCP 接入文档](https://jiguang132.com/agents)（`https://jiguang132.com/mcp`）。

## 功能概览

- 导演视角 / 机位视角切换
- 内置8种不同的人物，20种不同的人物姿势
- 角色、群演、基础几何体和机位快速添加
- 本地 FBX / OBJ 模型导入，可自定义模型库
- 群众阵列，想多少人就可以多少人
- 全景图导入与背景调节
- 机位拍摄、截图记录和基础镜头管理
- 视口比例框、九宫格、平移 / 旋转 / 缩放控制
- 本地场景状态持久化

## 界面截图

![项目截图](./images/01.png)
![项目截图](./images/02.png)
![项目截图](./images/03.png)
![项目截图](./images/04.png)
![项目截图](./images/05.png)
![项目截图](./images/06.png)
![项目截图](./images/07.jpeg)

## 技术栈

- React 18
- Vite 6
- TypeScript
- Three.js
- @react-three/fiber
- @react-three/drei
- Zustand
- Vitest

## 项目结构

```text
src
├─ app/layout          # 顶层壳布局，组织画布与左右侧栏
├─ editor/canvas       # Three.js / R3F 视口、画幅框、工具条、截图视图
├─ editor/panels       # 左侧对象树与右侧属性面板
├─ editor/store        # Zustand 状态管理、撤销与剪贴板逻辑
├─ editor/io           # 截图导出、工程导入导出、宿主通信
├─ editor/loaders      # 本地模型与全景图导入
├─ editor/runtime      # 角色渲染、骨骼和姿势应用
├─ editor/schema       # 数据结构、机位和视口相关定义
└─ styles              # 全局样式
```

## 本地开发

```bash
npm install
npm run dev
```

默认开发地址通常为：

```text
http://127.0.0.1:5173/
```

如果本机端口被占用，Vite 会自动顺延到下一个可用端口。

预览生产包：

```bash
npm run preview
```

默认预览地址通常为：

```text
http://127.0.0.1:4173/
```

## 常用操作

- 顶部可切换 `导演视角` 与 `机位视角`
- 左侧用于搜索、选择、分组查看场景对象，并支持可见性 / 锁定 / 删除
- 中央视口用于摆放场景、切换变换模式、添加角色和机位、导入资源与截图
- 右侧属性面板会根据当前选中对象自动切换为场景 / 角色 / 模型 / 摄像机编辑面板

## 快捷键

- `Ctrl/Cmd + C`：复制当前选中对象
- `Ctrl/Cmd + V`：粘贴复制对象
- `Ctrl/Cmd + Z`：撤销最近一次操作
- `Delete / Backspace`：删除当前选中对象

## 数据与嵌入

- 当前场景与本地模型库会写入浏览器 `localStorage`
- 支持导出工程 JSON，也支持通过文件重新导入
- 支持“保存最近工程 / 恢复最近工程”
- 组件已包含宿主页面通信桥，适合嵌入到更大的创作工作台中

## 构建与测试

构建：

```bash
npm run build
```

测试：

```bash
npm test
```

最近一次核对结果：

- `npm run build` 可通过
- 构建阶段会出现少量 Vite 警告：部分模型库缩略图 URL 会保留到运行时解析，同时主包体积超过默认 chunk 警告阈值
- `npm test` 当前为 `304 / 312` 用例通过，剩余 `8` 个失败用例主要集中在模型库面板、视口画幅/轴向命中区、个别姿势预设和样式断言

## 开源说明

- 本仓库以源码演示为主，适合继续扩展为更完整的 3D 导演工具。
- 当前版本保留内置角色能力，并支持通过界面导入本地模型与全景图。
- 若你基于本项目继续发布，请自行确认新增模型、贴图和场景素材的分发许可。

## 配套免费在线工具与 AI 视频工作流（JGuang）

做完 3D 分镜预演或规划好镜头后，可以直接配合以下免费零登录工具与 AI 视频工作流（由本项目作者 [JGuang](https://jiguang132.com) 维护）：

- **[视频画幅比例与 16:9 转 9:16 裁切计算器 + FFmpeg 命令](https://jiguang132.com/tools/video-aspect-ratio-cropper)** — 预览横竖屏裁切框、画面损失率与焦点坐标，一键生成 FFmpeg 裁剪/模糊补边命令
- **[TikTok / Reels / 抖音 9:16 安全区检测器](https://jiguang132.com/tools/tiktok-safe-zone-checker)** — 预览 2026 平台按钮与字幕遮挡区，避免导出后卖点文案被挡住
- **[AI 视频复刻与配音成本计算器](https://jiguang132.com/tools/ai-video-cost-calculator)** & **[2026 AI UGC 视频成本基准数据集（含 CSV）](https://jiguang132.com/research/2026-ai-ugc-video-cost-benchmark)** — 透明测算 $0.005/积分 按量费用
- **[视频转白模参考（Video-to-Clay Previs）](https://jiguang132.com/remake/clay)** & **[50 套可编程视频模板](https://jiguang132.com/templates/video)**
- **Claude Code / Cursor / Codex 免费只读 MCP（零鉴权）**：`claude mcp add --transport http jguang https://jiguang132.com/mcp`（检索 35,540 个开源 SVG 图标、7,654 个品牌与 AI LOGO、22 个 UI 组件库，详见 [使用指南](https://jiguang132.com/for/claude-code)）

## License

MIT

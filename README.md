# YSM Mesh Deform (`ysm_mesh_deform`)

<p align="center">
  <img src="logo.png" alt="YSM Mesh Deform Logo" width="144" />
</p>

**Author / 作者**: `LQ丶` (`lq.wylqpd`) · **License / 协议**: Apache-2.0  
**Target / 适用环境**: Minecraft `1.20.1` · Forge `>= 47`（兼容 NeoForge 1.20.1）· **Yes Steve Model `3.0-snap2`**（纯客户端）

---

## 中文简介

**YSM Mesh Deform** 是专为 [**光（Zero）(`hikari_zero`) YSM 3.0 模型**](https://github.com/lq-wylqpd/hikari-zero-ysm) 开发的纯客户端扩展模组，旨在为 **Yes Steve Model (YSM) 3.0** 补充一项原版 YSM 尚不具备的能力：**运行时网格细分与柔性顶点形变（Real-Time Mesh Subdivision & Soft-Body Vertex Draping）**。

原版 YSM 3.0 仅支持刚体方块骨骼旋转，长裙与布料在坐姿、跪姿、奔跑或大跨步时很容易僵硬折断或穿模；本模组在渲染阶段将裙摆网格实时细分为连续曲面，并随双腿与骨盆姿态平滑弯曲贴合。虽然架构上支持通过 `deform.json` 扩展到其他 YSM 3.0 模型，但**本模组未提供面向人类的图形配置界面或 Blockbench 插件**——建议直接交由 AI Coding Agent 阅读仓库内的 [**`AGENTS.md`**](AGENTS.md) 自动适配（我们在 **Ubuntu** 环境下使用 **Antigravity** 与 **Codex** 均验证可正常自动测量骨骼并生成配置）。

### 核心特性

- **实时网格细分与柔性裙摆形变**：在加载时将目标裙摆骨骼的方块面片预烘焙并细分（默认 `5×5`，支持 `1~12`），逐帧依据躯干（`anchor_bone`）、骨盆（`pelvis_bone`）与双腿骨骼向量解算平滑垂坠、抬腿偏转、弯腰褶皱缩短与地面防穿模约束。
- **专配光（Zero）模型 + 通用扩展**：开箱完美适配 `hikari_zero` 模型包内的 `deform.json`（参见 [`examples/hikari_zero_deform.json`](examples/hikari_zero_deform.json)）；未配置 `deform.json` 的其他 YSM 3.0 模型会自动零开销直通原版渲染，互不干扰。
- **Agent-Friendly（附带 `AGENTS.md`）**：手工测量骨骼参数编写 `deform.json` 门槛较高，因此本仓库附带了完整的字节码级规范文档 [**`AGENTS.md`**](AGENTS.md)。普通模型作者只需将本仓库与自己的 YSM 3.0 模型交给 AI Coding Agent，即可自动测量骨骼坐标并生成可用的 `deform.json`。
- **光影与 UI 友好**：在 YSM 3.0 原版不透明与半透明渲染通道之间进行视图深度从远到近排序注入，兼容 Iris / Oculus 光影（含阴影 Pass）与模型选择/背包 GUI 预览。
- **纯客户端无联机阻碍**：声明 `clientSideOnly=true` 与 `displayTest="IGNORE_ALL_VERSION"`，不含任何自定义方块、物品、实体或指令，联机时服务端无需安装。

### 前置与安装（必读）

> **重要提示（Beta 版本依赖）**  
> 本模组依赖 **Yes Steve Model `3.0-snap2`**（测试版快照，**不支持 YSM 2.6.x**）。因 YSM 3.0 内部原生渲染缓冲区布局可能在后续快照变动，模组已严格声明依赖范围 `[3.0-snap2,3.0-snap3)` 以避免不兼容闪退。

1. 安装 Minecraft `1.20.1` + Forge `>= 47`（或 1.20.1 NeoForge）以及 **Yes Steve Model `3.0-snap2`**。
2. 将 `ysm-mesh-deform-0.1.0.jar` 放入 `.minecraft/mods/`（或对应版本隔离目录的 `mods/`）。
3. **加载模型配置（二选一）**：
   - **侧车模式（推荐，适用于 `hikari_zero` 等文件夹模型）**：将模型**解压为文件夹**放入 `ysm/model/<模型文件夹>/`，确保其根目录下存在 `deform.json`（注意：`.zip` / `.ysm` 压缩包不会触发侧车扫描）。
   - **外部配置模式（支持未解压的 `.ysm` / `.zip` 模型）**：将配置文件放入 `config/ysm_mesh_deform/models/<任意名称>.json`，并在顶层添加 `"match": ["*模型名*"]`。

### 配套推荐

- **光（Zero）YSM 3.0 模型 (`hikari_zero`)**：[github.com/lq-wylqpd/hikari-zero-ysm](https://github.com/lq-wylqpd/hikari-zero-ysm) — 原生附带调优完成的 `deform.json`，开箱体验动态裙摆。
- **《圣光与碎片》（Holy Light & Shards）**：[github.com/lq-wylqpd/holy-light-and-shards](https://github.com/lq-wylqpd/holy-light-and-shards) — 可选配套魔法模组，支持与光（Zero）的徒手施法动作联动。

---

## English Overview

**YSM Mesh Deform** is a client-only addon built specifically for the [**Hikari (Zero) (`hikari_zero`) YSM 3.0 model**](https://github.com/lq-wylqpd/hikari-zero-ysm), adding a capability that stock **Yes Steve Model (YSM) 3.0** does not natively provide: **real-time mesh subdivision and soft-body vertex draping** (solving rigid-box skirt stiffness and clipping during sitting, running, and large limb movements).

While data-driven via `deform.json`, **no human-facing GUI or Blockbench editor is provided** — we recommend delegating model adaptation to an AI coding agent using [**`AGENTS.md`**](AGENTS.md) (verified working on **Ubuntu** with **Antigravity** and **Codex**).

### Key Features

- **Real-Time Subdivided Skirt/Cloth Draping**: Pre-bakes and subdivides target skirt bone quads (default `5×5`, configurable `1–12`), deforming vertices every frame from torso (`anchor_bone`), pelvis (`pelvis_bone`), and leg bone vectors with smooth limb deflection, fold shortening, and ground-clearance clamping.
- **Zero-Overhead Pass-Through**: Models without a `deform.json` bypass deformation completely with zero impact on other YSM 3.0 models.
- **Agent-Friendly (`AGENTS.md`)**: Authoring `deform.json` by hand can be tedious for non-programmers. Hand this repository's [**`AGENTS.md`**](AGENTS.md) and your YSM 3.0 model folder to an AI coding agent to automatically measure bone geometry and generate a working `deform.json` (complete with [`examples/hikari_zero_deform.json`](examples/hikari_zero_deform.json)).
- **Shader & GUI Compatible**: Depth-sorts deformed quads back-to-front between YSM's opaque and translucent passes; supports Iris/Oculus (including shadow passes) and GUI model previews.
- **Pure Client-Side**: Marked `clientSideOnly=true` with `displayTest="IGNORE_ALL_VERSION"` — adds no blocks, items, entities, or commands, and lets clients join servers freely without server-side installation.

### Requirements & Installation

> **Important Beta Dependency**  
> Requires **Yes Steve Model `3.0-snap2`** (MC `1.20.1` Forge `>= 47` / NeoForge 1.20.1). **Not compatible with YSM 2.6.x.** Version range is pinned to `[3.0-snap2,3.0-snap3)` to protect against snapshot ABI changes.

1. Install **Yes Steve Model `3.0-snap2`** on Minecraft `1.20.1` (Forge `>= 47`).
2. Drop `ysm-mesh-deform-0.1.0.jar` into your `mods/` folder.
3. Provide a `deform.json` via either:
   - **Extracted model folder sidecar**: `ysm/model/<model_dir>/deform.json` (must be an extracted directory, e.g. `ysm/model/hikari_zero/deform.json`); OR
   - **External config (supports packed `.ysm`/`.zip` models)**: `config/ysm_mesh_deform/models/<name>.json` with `"match": ["*model_name*"]`.

---

## Repository Contents

- `ysm-mesh-deform-0.1.0.jar` — Ready-to-install client mod jar (`MC 1.20.1` / `Forge >= 47` / `YSM 3.0-snap2`).
- `AGENTS.md` — Complete bytecode-verified `deform.json` schema, rigging rules, and AI agent authoring workflow.
- `examples/hikari_zero_deform.json` — Production-tested reference config from the Hikari (Zero) YSM 3.0 model.
- `logo.png` — Mod icon (`256×256`).
- `LICENSE` — Apache License 2.0.

---

## 免责声明与维护说明 / Disclaimer & Maintenance

- **Vibe Coding 说明**：本项目为 **Vibe Coding（AI 辅助编程）** 产物，作者本人编程能力相当有限。
- **光影测试范围**：仅在 **Oculus + VanillaPlus** 光影下实测过，未测试其他光影加载器或其他光影包。
- **免责声明**：本作品按「现状（AS IS）」免费开源提供，安装或更新前请务必备份游戏存档；作者不对因版本冲突、模组组合或使用本作品造成的任何存档损坏或其他损失承担责任。
- **维护说明**：本项目为个人兴趣作品，**随缘维护**，不保证回复或修复所有 Issue，也不承诺跟进后续 Minecraft / Forge / YSM 快照版本迁移；欢迎在遵守 Apache-2.0 协议的前提下自行 Fork 修改与二次开发。

*Disclaimer & Maintenance: This project was built via **vibe coding** (AI-assisted development); the author's own programming skills are quite limited. Tested only with **Oculus + VanillaPlus** shaders — other shader loaders and shader packs are untested. Provided "AS IS" under Apache-2.0; maintained casually on a best-effort basis with no guarantee of future version ports.*

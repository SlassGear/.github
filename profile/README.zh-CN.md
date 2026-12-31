<div align="center">

<p>
  <img src="assets/slassgear-logo.svg" width="88" height="88" alt="SLASSGEAR 动态母徽" />
</p>

# SLASSGEAR

<p>
  <strong>独立游戏与像素创作者的本地 AI 工具箱</strong><br />
  <sub>Local AI Toolkit for Indie Game &amp; Pixel Creators · <a href="https://slassgear.com/">slassgear.com</a></sub>
</p>

<p>
  <a href="https://slassgear.com/"><img src="https://img.shields.io/badge/官网-slassgear.com-F59E0B?style=flat-square&labelColor=14171D" alt="官网: slassgear.com" /></a>
  <a href="https://slassgear.com/downloads/"><img src="https://img.shields.io/badge/下载中心-Windows%20%7C%20Linux%20%7C%20Web-252A34?style=flat-square&labelColor=14171D" alt="下载中心" /></a>
  <a href="https://slassgear.com/apps/matting/"><img src="https://img.shields.io/badge/在线打开-SG--02%20序列帧抠图工坊-22D3EE?style=flat-square&labelColor=14171D" alt="SG-02 Null Matte" /></a>
  <a href="https://slassgear.com/apps/cadence/"><img src="https://img.shields.io/badge/在线打开-SG--06%20像素动画节拍台-F472B6?style=flat-square&labelColor=14171D" alt="SG-06 Beat Cel" /></a>
  <img src="https://img.shields.io/badge/模式-本地优先%20%C2%B7%20免费商用-252A34?style=flat-square&labelColor=14171D" alt="本地优先" />
</p>

<p>
  <a href="README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="#sg-系列工具">SG 系列工具</a> ·
  <a href="#sg-00-magi-dock-代理指挥台">SG-00 代理指挥台</a> ·
  <a href="#一条流水线">一条流水线</a> ·
  <a href="#godot-demos--labs">Godot 示例</a> ·
  <a href="https://slassgear.com/downloads/">下载中心</a>
</p>

<img src="assets/hangar.webp" width="100%" alt="SlassGear 裂谷船坞格纳库：SG-00 总机塔与 SG-01 至 SG-04 作业机" />

> *玻璃海尽头的裂谷船坞。黑玻璃废墟里，非标遗物作业机被逐一唤醒，每一台对应一款工具——全部在你的本机运行。*

</div>

---

## SG 系列工具

出概念图和四视图，把一张设定图做成八向行走的像素角色和透明序列帧，调出传统像素动画的停顿节奏，再配上游戏音乐——全在本机跑，免费使用。

<table>
  <thead>
    <tr>
      <th width="64" align="center">机体</th>
      <th align="left">工具</th>
      <th align="left">能做什么</th>
      <th align="left">状态与入口</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="assets/sg-01-logo.svg" width="48" height="48" alt="SG-01 Rift Frame" /></td>
      <td><b>SG-01 Rift Frame</b><br /><sub>像素角色工坊 · 桌面应用</sub></td>
      <td>离线优先的无限画布像素角色动画工坊：八向走跑、待机与独立动作生成，ToonOut / 宿主抠图，真像素采样（<code>64</code>/<code>128</code>/<code>256</code>/高清 2D），色板后处理、抽帧与 Godot 图集导出。自带 5 套零显卡离线示例、CLI 与 AI Agent Skill。</td>
      <td><b>已发布</b> · <code>FSL-1.1-MIT</code><br /><a href="https://github.com/SlassGear/rift-frame">GitHub</a> · <a href="https://slassgear.com/downloads/#h3-character-studio">下载</a> · <a href="https://slassgear.com/tools/h3-character-studio/">使用说明</a></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/sg-02-logo.svg" width="48" height="48" alt="SG-02 Null Matte" /></td>
      <td><b>SG-02 Null Matte</b><br /><sub>序列帧抠图工坊 · 网页工具</sub></td>
      <td>在浏览器里给绿幕、洋红幕逐帧抠图，支持半透明纱/烟/特效保留与单帧覆盖调参，导出透明 PNG 序列 ZIP 或无损 WebP，素材不上传。</td>
      <td><b>已发布</b> · <code>FSL-1.1-MIT</code><br /><a href="https://slassgear.com/apps/matting/">在线打开</a> · <a href="https://slassgear.com/tools/matting/">使用说明</a></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/sg-03-logo.svg" width="48" height="48" alt="SG-03 Tape Deck" /></td>
      <td><b>SG-03 Tape Deck</b><br /><sub>本地作曲工坊 · 桌面应用</sub></td>
      <td>基于 ACE-Music-V1-Flash 的本地优先 AI 游戏音乐与影视音效工坊（48 kHz 立体声）：支持快速创作、音乐家模式与歌曲逆向，内置 81 套实测配方与 52 首在线案例、纯 CPU 真 5 通道 NES 2A03 芯片合成、三域可插拔 QA，提供格纳库一键部署与 Windows 离线包。</td>
      <td><b>已发布</b> · <code>FSL-1.1-MIT</code><br /><a href="https://github.com/SlassGear/tape-deck">GitHub</a> · <a href="https://github.com/SlassGear/tape-deck/releases">Releases</a> · <a href="https://slassgear.com/downloads/#ace-music-studio">下载</a> · <a href="https://slassgear.com/tools/tape-deck/">说明与试听</a> · <a href="https://slassgear.com/tools/tape-deck/manual/">交互手册</a></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/sg-06-logo.svg" width="48" height="48" alt="SG-06 Beat Cel" /></td>
      <td><b>SG-06 Beat Cel</b><br /><sub>像素动画节拍台 · 网页工具</sub></td>
      <td>在浏览器里给像素动画抽帧、停帧、修像素，对照差异分数与经典节奏让动作更有传统像素重量；只用已有帧，不上传素材。</td>
      <td><b>已发布</b> · <code>FSL-1.1-MIT</code><br /><a href="https://slassgear.com/apps/cadence/">在线打开</a> · <a href="https://slassgear.com/tools/beat-cel/">使用说明</a></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/sg-04-logo.svg" width="48" height="48" alt="SG-04 Shot Rail" /></td>
      <td><b>SG-04 Shot Rail</b><br /><sub>视频导演台 · 桌面应用</sub></td>
      <td>在一条时间轴上本地重生成参考视频、骨骼控制、去水印和超分，四种模式可前后串联。</td>
      <td><i>监修中...</i><br /><a href="https://slassgear.com/tools/shot-rail/">使用说明</a></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/sg-05-logo.svg" width="48" height="48" alt="SG-05 The Silent Cartographer" /></td>
      <td><b>SG-05 The Silent Cartographer</b><br /><sub>安静制图机 · 桌面应用</sub></td>
      <td>集成 Krea 2、MOSS-Image、Z-Image 的 9 模式本地游戏美术工坊：概念图、风格迁移、角色四视图、局部重绘、像素精灵、游戏 UI 与 4K/6K 超分。</td>
      <td><i>监修中...</i><br /><a href="https://slassgear.com/tools/silent-cartographer/">使用说明</a></td>
    </tr>
  </tbody>
</table>

---

## SG-00 Magi Dock 代理指挥台

*另有一台不出图的：*

<table>
  <tr>
    <td width="72" align="center"><img src="assets/sg-00-logo.svg" width="56" height="56" alt="SG-00 Magi Dock" /></td>
    <td>
      <b>SG-00 Magi Dock</b> — <i>代理指挥台</i>（<code>MIT</code> · Windows / macOS / Linux）<br />
      在浏览器里统一管理本机的 <code>claude</code>、<code>codex</code>、<code>agy</code> 与 DeepSeek Harness 命令行会话：沿用各 CLI 自己的登录、设置与记录，按项目分组，审批与提问卡片化集中处理，支持定时任务、个人 Wiki 和手机端接入，单个 Go 程序日常仅约 50 MiB 内存。<br />
      <a href="https://github.com/SlassGear/magi-dock"><b>GitHub 仓库</b></a> ·
      <a href="https://github.com/SlassGear/magi-dock/releases/latest">最新 Release</a> ·
      <a href="https://slassgear.com/tools/magi-dock/">使用说明</a> ·
      <a href="https://github.com/SlassGear/magi-dock-assistants">官方助手目录</a>
    </td>
  </tr>
</table>

---

## 一条流水线

| 步骤 | 环节 | 做法 | 工具 |
| :---: | :--- | :--- | :--- |
| **01** | **设计角色** | 套模板、导 PNG，或用 ImageGen 起稿，在画布上确认好各方向母版。 | [SG-01 Rift Frame](https://github.com/SlassGear/rift-frame) |
| **02** | **生成动作** | 排队生成八向行走、跑步、待机和独立动作，逐帧预览并保留原始帧。 | [SG-01 Rift Frame](https://github.com/SlassGear/rift-frame) |
| **03** | **清理与调节奏** | 用内置 ToonOut 或 [SG-02 Null Matte](https://slassgear.com/apps/matting/) 逐帧抠图，在 [SG-06 Beat Cel](https://slassgear.com/apps/cadence/) 调出复古像素停顿感。 | [Null Matte](https://slassgear.com/apps/matting/) · [Beat Cel](https://slassgear.com/apps/cadence/) |
| **04** | **放进游戏** | 导出透明序列帧、图集、无损 WebP 和帧时序，对照 Godot 示例接上特效、光照与场景。 | [Godot Demos / Labs](#godot-demos--labs) |

<p align="center">
  <img src="assets/showcase-8dir-walk.webp" width="100%" alt="SG-01 Rift Frame 八向行走效果展示" />
</p>

---

## Godot Demos / Labs

独立于 SG 编号的完整 Godot 4 开源示例与实验项目（`MIT`），均附完整源码、实时调参界面与运行步骤：

| 示例项目 | 内容 | 入口 |
| :--- | :--- | :--- |
| **PixelFX for Godot** | 244 个像素特效与动作演示（GDScript + 原生 GPU 粒子双版本） | [GitHub](https://github.com/winkidney/pixelfx-godot) · [详情页](https://slassgear.com/examples/pixelfx/) |
| **像素水面特效** | 参考《星之海》的通透像素水体、焦散、岸线泡沫与 158 项实时美术参数 | [GitHub](https://github.com/winkidney/pixel-art-water-vfx-demo) · [详情页](https://slassgear.com/examples/pixel-water/) |
| **Godot 光照实验室** | 5 个交互学习模块，覆盖法线、光照、阴影、GI、后处理与“故障演示” | [GitHub](https://github.com/winkidney/godot-lighting-lab) · [详情页](https://slassgear.com/examples/lighting-lab/) |
| **Ink 高斯泼溅像素场景** | 21 个 Godot 4.7 像素 3DGS 盆景场景，叠加雨雪、雾与体积光 | [GitHub](https://github.com/winkidney/inkstudio-gs-godot-lab) · [详情页](https://slassgear.com/examples/ink-splat/) |

### 更多开源工具

- **[ai-pose-gallery-zh](https://github.com/SlassGear/ai-pose-gallery-zh)** — 开源 AI 角色参考工作台（姿势、服装、头像三合一 + ComfyUI 自定义节点）
- **[baiduwangpan-cli](https://github.com/SlassGear/baiduwangpan-cli)** — Agent 友好的百度网盘全盘读写命令行工具

---

## 许可说明

SlassGear 工具均**支持个人与商业免费使用**，我们对你的创作产出不主张任何权利或分成：

- **MIT 开源**：`SG-00 Magi Dock` 与 `Godot Demos / Labs`（个别示例素材另有许可，详见各仓库说明）。
- **FSL-1.1-MIT（功能源许可）**：`SG-01 Rift Frame`（源码可见）、`SG-02 Null Matte`、`SG-03 Tape Deck`（源码可见）与 `SG-06 Beat Cel` 的新版本。个人与商业免费使用，禁止收费倒卖、套壳竞品与收费托管，每个版本发布满 2 年后自动转为 MIT。

<div align="center">
  <sub>
    <a href="https://slassgear.com/">slassgear.com（简体中文）</a> ·
    <a href="https://slassgear.com/en/">slassgear.com（English）</a> ·
    <a href="https://slassgear.com/downloads/">下载中心与校验值</a> ·
    Made by <b>winkidney</b>
  </sub>
</div>

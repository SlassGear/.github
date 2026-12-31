<div align="center">

<p>
  <img src="assets/slassgear-logo.svg" width="88" height="88" alt="SLASSGEAR Animated Mother Emblem" />
</p>

# SLASSGEAR

<p>
  <strong>Local AI Toolkit for Indie Game &amp; Pixel Creators</strong><br />
  <sub>独立游戏与像素创作者的本地 AI 工具箱 · <a href="https://slassgear.com/en/">slassgear.com</a></sub>
</p>

<p>
  <a href="https://slassgear.com/en/"><img src="https://img.shields.io/badge/Website-slassgear.com-F59E0B?style=flat-square&labelColor=14171D" alt="Website: slassgear.com" /></a>
  <a href="https://slassgear.com/en/downloads/"><img src="https://img.shields.io/badge/Downloads-Windows%20%7C%20Linux%20%7C%20Web-252A34?style=flat-square&labelColor=14171D" alt="Downloads" /></a>
  <a href="https://slassgear.com/apps/matting/"><img src="https://img.shields.io/badge/Try%20Online-SG--02%20Null%20Matte-22D3EE?style=flat-square&labelColor=14171D" alt="SG-02 Null Matte" /></a>
  <a href="https://slassgear.com/apps/cadence/"><img src="https://img.shields.io/badge/Try%20Online-SG--06%20Beat%20Cel-F472B6?style=flat-square&labelColor=14171D" alt="SG-06 Beat Cel" /></a>
  <img src="https://img.shields.io/badge/Mode-Local--First%20%C2%B7%20Free%20to%20Use-252A34?style=flat-square&labelColor=14171D" alt="Local-First" />
</p>

<p>
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="#sg-series-tools">SG Series Tools</a> ·
  <a href="#sg-00-magi-dock">SG-00 Magi Dock</a> ·
  <a href="#one-pipeline">Pipeline</a> ·
  <a href="#godot-demos--labs">Godot Demos</a> ·
  <a href="https://slassgear.com/en/downloads/">Downloads</a>
</p>

<img src="assets/hangar.webp" width="100%" alt="SlassGear Rift Drydock — SG-00 through SG-04 utility frames" />

> *At the edge of the glass sea, non-standard relic utility frames are awakened one by one from the black-glass ruins—one machine per craft, all running locally on your own hardware.*

</div>

---

## SG Series Tools

Draft concept art and four-view sheets, turn a character sheet into eight-direction pixel walks and transparent sprite frames, shape classic pixel animation timing, and score your game—all running locally, free to use.

<table>
  <thead>
    <tr>
      <th width="64" align="center">Unit</th>
      <th align="left">Tool</th>
      <th align="left">What It Does</th>
      <th align="left">Status &amp; Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="assets/sg-01-logo.svg" width="48" height="48" alt="SG-01 Rift Frame" /></td>
      <td><b>SG-01 Rift Frame</b><br /><sub>Pixel Character Workshop · Desktop</sub></td>
      <td>Offline-first infinite canvas for 8-direction walks, runs, idles &amp; standalone actions, ToonOut/host matting, true pixel sampling (<code>64</code>/<code>128</code>/<code>256</code>/HD 2D), palette post-processing, and Godot-ready sprite export. Ships with 5 zero-GPU samples &amp; CLI/Agent Skill.</td>
      <td><b>Active</b> · <code>FSL-1.1-MIT</code><br /><a href="https://github.com/SlassGear/rift-frame">GitHub</a> · <a href="https://slassgear.com/en/downloads/#h3-character-studio">Download</a> · <a href="https://slassgear.com/en/tools/h3-character-studio/">Guide</a></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/sg-02-logo.svg" width="48" height="48" alt="SG-02 Null Matte" /></td>
      <td><b>SG-02 Null Matte</b><br /><sub>Sprite Matting Workshop · Web App</sub></td>
      <td>Browser-local frame-by-frame chroma-key &amp; semi-transparent alpha matting (veils, smoke, glowing trails) with per-frame overrides, exportable recipes, and PNG ZIP / lossless WebP output. Zero uploads.</td>
      <td><b>Active</b> · <code>FSL-1.1-MIT</code><br /><a href="https://slassgear.com/apps/matting/">Launch Online</a> · <a href="https://slassgear.com/en/tools/matting/">Guide</a></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/sg-03-logo.svg" width="48" height="48" alt="SG-03 Tape Deck" /></td>
      <td><b>SG-03 Tape Deck</b><br /><sub>Local Music Workshop · Desktop</sub></td>
      <td>Local-first 48 kHz stereo AI music &amp; film SFX workshop powered by ACE-Music-V1-Flash: Quick Create, Musician Mode &amp; Song Reverse, 81 verified recipes &amp; 52 online showcases, true 5-ch NES 2A03 CPU synth, 3-domain pluggable QA, kakunouko one-click setup &amp; Windows offline bundles.</td>
      <td><b>Active</b> · <code>FSL-1.1-MIT</code><br /><a href="https://github.com/SlassGear/tape-deck">GitHub</a> · <a href="https://github.com/SlassGear/tape-deck/releases">Releases</a> · <a href="https://slassgear.com/en/downloads/#ace-music-studio">Download</a> · <a href="https://slassgear.com/en/tools/tape-deck/">Guide &amp; Audition</a> · <a href="https://slassgear.com/en/tools/tape-deck/manual/">Manual</a></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/sg-06-logo.svg" width="48" height="48" alt="SG-06 Beat Cel" /></td>
      <td><b>SG-06 Beat Cel</b><br /><sub>Pixel Animation Beat Bench · Web App</sub></td>
      <td>Browser-local timing editor to drop frames, stretch key pose holds, inspect frame-diff scores &amp; arcade rhythms, and touch up pixels—reusing only your existing frames, zero uploads.</td>
      <td><b>Active</b> · <code>FSL-1.1-MIT</code><br /><a href="https://slassgear.com/apps/cadence/">Launch Online</a> · <a href="https://slassgear.com/en/tools/beat-cel/">Guide</a></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/sg-04-logo.svg" width="48" height="48" alt="SG-04 Shot Rail" /></td>
      <td><b>SG-04 Shot Rail</b><br /><sub>Video Director's Desk · Desktop</sub></td>
      <td>Unified local AI video timeline combining reference-video re-generation, skeleton control, watermark removal, and super-resolution into chainable passes.</td>
      <td><i>Under Review</i><br /><a href="https://slassgear.com/en/tools/shot-rail/">Guide</a></td>
    </tr>
    <tr>
      <td align="center"><img src="assets/sg-05-logo.svg" width="48" height="48" alt="SG-05 The Silent Cartographer" /></td>
      <td><b>SG-05 The Silent Cartographer</b><br /><sub>Local Image Workshop · Desktop</sub></td>
      <td>9-mode local game &amp; concept art studio (Krea 2, MOSS-Image, Z-Image): concept art, style transfer, 4-view sheets, inpaint, pixel sprites, game UI kits, and 4K/6K upscale.</td>
      <td><i>Under Review</i><br /><a href="https://slassgear.com/en/tools/silent-cartographer/">Guide</a></td>
    </tr>
  </tbody>
</table>

---

## SG-00 Magi Dock

*And one utility that doesn't draw:*

<table>
  <tr>
    <td width="72" align="center"><img src="assets/sg-00-logo.svg" width="56" height="56" alt="SG-00 Magi Dock" /></td>
    <td>
      <b>SG-00 Magi Dock</b> — <i>Agent Command Deck</i> (<code>MIT</code> · Windows / macOS / Linux)<br />
      Local-first web command dock for <code>claude</code>, <code>codex</code>, <code>agy</code>, and DeepSeek Harness CLIs. Keeps each CLI's native logins, settings, MCP servers, and history intact; groups sessions by project; supports card-based approvals, scheduled routines, a personal wiki, and mobile access in a single ~50 MiB Go binary.<br />
      <a href="https://github.com/SlassGear/magi-dock"><b>GitHub Repo</b></a> ·
      <a href="https://github.com/SlassGear/magi-dock/releases/latest">Latest Release</a> ·
      <a href="https://slassgear.com/en/tools/magi-dock/">Tool Guide</a> ·
      <a href="https://github.com/SlassGear/magi-dock-assistants">Assistants Catalog</a>
    </td>
  </tr>
</table>

---

## One Pipeline

| Step | Stage | Workflow | Tool |
| :---: | :--- | :--- | :--- |
| **01** | **Design Character** | Start from a template, import PNGs, or draft via ImageGen and confirm directional masters on the canvas. | [SG-01 Rift Frame](https://github.com/SlassGear/rift-frame) |
| **02** | **Generate Motion** | Queue 8-direction walks, runs, idles, and standalone actions with frame-by-frame preview. | [SG-01 Rift Frame](https://github.com/SlassGear/rift-frame) |
| **03** | **Clean &amp; Time** | Use built-in ToonOut or [SG-02 Null Matte](https://slassgear.com/apps/matting/) for cutouts; shape retro pixel holds in [SG-06 Beat Cel](https://slassgear.com/apps/cadence/). | [Null Matte](https://slassgear.com/apps/matting/) · [Beat Cel](https://slassgear.com/apps/cadence/) |
| **04** | **Drop Into Game** | Export transparent PNGs, sprite sheets, lossless WebPs, and timing JSON into Godot with runnable VFX &amp; lighting demos. | [Godot Demos / Labs](#godot-demos--labs) |

<p align="center">
  <img src="assets/showcase-8dir-walk.webp" width="100%" alt="SG-01 Rift Frame eight-direction locomotion showcase" />
</p>

---

## Godot Demos / Labs

Complete, runnable Godot 4 open-source projects (`MIT`) outside the SG numbering—with full source code, parameter controls, and setup guides:

| Demo | Focus | Links |
| :--- | :--- | :--- |
| **PixelFX for Godot** | 244 pixel VFX &amp; action demos (GDScript + native GPU particle port) | [GitHub](https://github.com/winkidney/pixelfx-godot) · [Guide](https://slassgear.com/en/examples/pixelfx/) |
| **Pixel Art Water VFX** | Translucent *Sea of Stars*–inspired pixel water, caustics, foam &amp; 158 live parameters | [GitHub](https://github.com/winkidney/pixel-art-water-vfx-demo) · [Guide](https://slassgear.com/en/examples/pixel-water/) |
| **Godot Lighting Lab** | 5 interactive study modules covering normals, shadows, GI, post-FX &amp; broken demos | [GitHub](https://github.com/winkidney/godot-lighting-lab) · [Guide](https://slassgear.com/en/examples/lighting-lab/) |
| **Ink Gaussian Splatting Pixel Scenes** | 21 pixel 3DGS dioramas in Godot 4.7 with weather, fog, and volumetric lighting | [GitHub](https://github.com/winkidney/inkstudio-gs-godot-lab) · [Guide](https://slassgear.com/en/examples/ink-splat/) |

### More Open-Source Utilities

- **[ai-pose-gallery-zh](https://github.com/SlassGear/ai-pose-gallery-zh)** — Open-source AI Character Reference Workbench (Pose, Costume &amp; Portrait 3-in-1 studio + ComfyUI custom node)
- **[baiduwangpan-cli](https://github.com/SlassGear/baiduwangpan-cli)** — Agent-friendly Baidu Netdisk CLI with full read/write &amp; streaming file reads

---

## Licensing

Every SlassGear tool is **free for personal and commercial use**—we claim zero rights or royalties over what you create:

- **MIT Open Source**: `SG-00 Magi Dock` and `Godot Demos / Labs` (individual demo assets may carry separate licenses noted per repo).
- **FSL-1.1-MIT (Fair Source)**: Current versions of `SG-01 Rift Frame` (source-available), `SG-02 Null Matte`, `SG-03 Tape Deck` (source-available), and `SG-06 Beat Cel`. Free for personal and commercial use; no paid reselling, competing commercial repackaging, or paid hosted substitutes; converts automatically to MIT 2 years after release.

<div align="center">
  <sub>
    <a href="https://slassgear.com/en/">slassgear.com (English)</a> ·
    <a href="https://slassgear.com/">slassgear.com (简体中文)</a> ·
    <a href="https://slassgear.com/en/downloads/">Downloads &amp; Checksums</a> ·
    Made by <b>winkidney</b>
  </sub>
</div>

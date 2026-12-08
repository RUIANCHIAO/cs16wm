# CS16WM — Counter-Strike 1.6 Port for Windows Mobile (QVGA / VGA, portrait & landscape)
# CS16WM —— 《反恐精英 1.6》Windows Mobile 移植（QVGA/VGA，横竖屏）

> A software-rendered Counter-Strike 1.6 port running on Windows Mobile 6.x / Windows CE 5.0 handhelds.
> 纯软件渲染的 CS 1.6 移植版，运行在 Windows Mobile 6.x / Windows CE 5.0 老设备上。
> Internal baseline renders landscape 320×240; adapts to portrait QVGA 240×320 and VGA 480×640 (2× nearest-neighbor upscale). The 3D scene can drop to 256×192 / 160×120 for speed.
> 内部按横屏 320×240 渲染；自动适配竖屏 QVGA 240×320 与竖屏 VGA 480×640（2× 最近邻放大）。3D 画面可降档到 256×192 / 160×120 提升帧率。

---

## 中文说明

### 项目简介
本项目是把 CS 1.6 移植到老式 Windows Mobile 掌上设备的尝试。**游戏引擎为重新开发的 C 代码（软件光栅、碰撞、移动、AI、HUD、菜单）**；人物模型、枪械模型、部分音效与贴图资源沿用自公开的诺基亚 J2ME 移植版 [CS16-NOKIA](https://github.com/tazhibramazanov/cs16-NOKIA)（作者 tazhibramazanov，E52/E72 等塞班 S60 机型）；大部分对战地图由本人从原版 BSP 导入、裁剪并按 QVGA 低机性能要求重新优化适配。

> 当前为冻结基线版本。后续帧率深度优化与 GPU 后端由接手人继续。

### 目标设备与版本
| 版本 exe / Build | 说明 | 适用机器 |
|---|---|---|
| `cs16wm.exe` | 标准版（软浮点 / 软光栅） | 带 VFP 的 ARM（XScale 后期、ARM11 等） |
| `cs16wm_low.exe` | 低特效版（4 像素块填充、AI 节流） | 528MHz 高通 VGA 等**无 VFP** 的机器，主力测试版 |
| `cs16wm-f.exe` / `cs16wm_lf.exe` | 硬浮点版 | 仅确认有 VFP 才能运行；无 VFP 机器打不开 |
| `cs16wm-x.exe` / `cs16wm-xd.exe` | XScale（PXA270）优化分支 | 戴尔 X51v、惠普 2700G 等 PXA 机器 |
| `cs16wm_gles.exe` | OpenGL ES 1.1 后端 | Adreno 130 / PowerVR MBX 一类带 GPU 的机器 |
| `cs16wm_cov.exe` / `cs16wm_prof.exe` | 覆盖率统计 / 分段计时调试版 | 仅开发用 |

> 528MHz 高通机型没有浮点单元，只能使用 `cs16wm_low.exe`，这是硬约束。

### 屏幕与分辨率适配
| 设备屏幕 | 方向 | 适配方式 |
|---|---|---|
| 320×240（QVGA） | 横屏 | 内部基准分辨率，直出 |
| 240×320（QVGA 竖屏机） | 竖屏 | 内部仍按 320×240 横屏渲染，旋转 90° 后原尺寸贴入竖屏帧缓冲 |
| 480×640（VGA 竖屏机） | 竖屏 | 同上旋转后，2× 最近邻放大到 480×640 |
| 256×192 / 160×120 | — | 3D 画面降分辨率档（HUD/菜单仍按 320×240 绘制），用于低帧率机型提速 |

> 菜单与 HUD 始终在 320×240 独立层上绘制，不随 3D 分辨率缩放，保证字号清晰。

### 目录结构
```
src/
  render.c          引擎主体（世界渲染 / 碰撞 / AI / 移动 / HUD / 菜单）
  cse.c             地图 .cse 读写（BSP、面、贴图、hull0/hull1）
  mdl.c             人物模型 .m3 解析与蒙皮
  touchui.c         触摸按键层
  tunables.h        所有手感常量的唯一出处
  main_linux.c      PC 版入口 + 无头调试钩子（跑图 / 截图 / dump）
  ce/               WM 版入口、音频（waveOut）、CE 兼容层、探针工具
  wm/               早期 Windows 小实验程序
tools/              PC 端资源转换工具（bsp→cse、音效包、字库、模型导出）
docs/               移植 / 优化流程文档
build_ce.sh         CE 交叉编译脚本（产出多个 exe）
```

### 如何编译
**PC 版（调试用，无头跑图 / 截图）**
```bash
gcc -O2 -w -Isrc -o menu_t src/main_linux.c src/render.c src/cse.c src/mdl.c tools/pc_shim.c -lm
./menu_t maps/cs_bloodstrike.cse
```
无头钩子（环境变量）：`VIEWSHOT=a.bmp` 存一帧 BMP；`BENCH=1 NB=.. BD=..` 跑分；`ZDUMP=1` 列地图朝上面；`MENUCHK=a.bmp MTAB=2` 截设置菜单。

**WM 版（交叉编译）**
需要 `arm-mingw32ce-gcc`（cegcc 工具链）：
```bash
bash build_ce.sh /tmp/ceNNN      # 产物在 /tmp/ceNNN/src/*.exe
```

### 改代码前必读约定
1. 手感数值只改 `src/tunables.h`，不要在函数里就地写字面量。
2. 人物比例按地图走（`ce/main_ce.c` 的 `g_pkmap[]`），加载地图自动生效，不要改成全局。
3. 碰撞、移动、跳跃、AI 交战是冻结层：新需求从外面加派生逻辑，不动这四块。
4. 调试模式永久保留，所有版本都要支持。
5. 音效包不能整包重生成，只能“读旧包 → 保留已有采样 → 尾部追加 → 重写头”。
6. 新地图必须先按《新图手机移植优化清单》优化再入站，不许原样导入。

### 遗留事项（交给接手人）
- **GPU 后端适配（主要待办）**：`cs16wm_gles.exe` 已能出图，但部分机器驱动兼容性不稳定，尚未做深度适配，是后续主要优化方向。
- **低配机型帧率**：索爱 M1i（320×240）大部分场景接近 20fps，表现良好；528MHz 高通等无 VFP 机型帧率仍偏低，AI 交战与纯世界面绘制是主要成本，留待后续优化。
- **切图内存**：v0.12 已加加载前内存预检、分配判空与延迟加载；内存吃紧时仍建议避免连续切图。

### 资源与版权（发布前必读）
详见 **[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)**。
- 引擎 C 代码、转换工具、自制字库 / UI 图为本项目原创，可按本仓库 LICENSE 发布。
- 人物 / 枪械模型、部分音效、贴图沿用自公开诺基亚 J2ME 版 CS16-NOKIA（tazhibramazanov），版权归原作者，见署名清单。
- 游戏原版资源（地图、模型、音效、贴图）原始版权归 **Valve**。**本仓库仅公开引擎源码与工具，不附带 Valve 商业资源；如运行成品，请自备合法取得的正版资源。**

---

## English

### Introduction
This project is a Counter-Strike 1.6 port targeting legacy Windows Mobile handheld devices.
**The game engine is a rewritten C codebase (software rasterizer, collision, movement, AI, HUD, menu).**
Player models, weapon models, some sound effects and textures are reused from the public Nokia J2ME port [CS16-NOKIA](https://github.com/tazhibramazanov/cs16-NOKIA) (author tazhibramazanov, E52/E72 Symbian S60 devices). Most multiplayer maps were imported by the author from original BSP files, trimmed, and re-optimized for low-end QVGA devices.

> This is a frozen baseline. Further framerate optimization and the GPU backend are left to follow-up maintainers.

### Target Devices & Builds
| Build | Description | Target device |
|---|---|---|
| `cs16wm.exe` | Standard (soft-float / software raster) | ARM with VFP (late XScale, ARM11, etc.) |
| `cs16wm_low.exe` | Low-effects (4-pixel block fill, AI throttle) | 528MHz Qualcomm VGA and other **no-VFP** devices; primary test build |
| `cs16wm-f.exe` / `cs16wm_lf.exe` | Hard-float build | Only runs where a VFP is confirmed; will not open on no-VFP devices |
| `cs16wm-x.exe` / `cs16wm-xd.exe` | XScale (PXA270) optimized branch | Dell X51v, HP 2700G and other PXA machines |
| `cs16wm_gles.exe` | OpenGL ES 1.1 backend | GPUs such as Adreno 130 / PowerVR MBX |
| `cs16wm_cov.exe` / `cs16wm_prof.exe` | Coverage / timed profiling debug builds | Development only |

> The 528MHz Qualcomm device has no floating-point unit and must run `cs16wm_low.exe`; this is a hard constraint.

### Screen & resolution adaptation
| Device screen | Orientation | Adaptation |
|---|---|---|
| 320×240 (QVGA) | Landscape | Internal baseline resolution, direct output |
| 240×320 (QVGA portrait) | Portrait | Still rendered landscape at 320×240, rotated 90° and pasted at native size into the portrait framebuffer |
| 480×640 (VGA portrait) | Portrait | Same rotation, then 2× nearest-neighbor upscale to 480×640 |
| 256×192 / 160×120 | — | Lower 3D resolution tiers (HUD/menu still drawn at 320×240) for speed on slow devices |

> Menus and HUD are always drawn on a separate 320×240 layer and do not scale with the 3D resolution, keeping text sharp.

### Layout
```
src/
  render.c          Engine core (world render / collision / AI / movement / HUD / menu)
  cse.c              Map .cse I/O (BSP, faces, textures, hull0/hull1)
  mdl.c              Player model .m3 parsing & skinning
  touchui.c         Touch button layer
  tunables.h         Single source of all gameplay tuning constants
  main_linux.c       PC entry + headless debug hooks (map run / screenshot / dump)
  ce/                WM entry, audio (waveOut), CE compat layer, probes
  wm/                Early Windows experiment programs
tools/              PC-side conversion tools (bsp→cse, sound bank, font, model export)
docs/               Porting / optimization docs
build_ce.sh        CE cross-compile script (produces multiple exes)
```

### Building
**PC build (debug, headless map run / screenshot)**
```bash
gcc -O2 -w -Isrc -o menu_t src/main_linux.c src/render.c src/cse.c src/mdl.c tools/pc_shim.c -lm
./menu_t maps/cs_bloodstrike.cse
```
Headless hooks (env vars): `VIEWSHOT=a.bmp` save one frame; `BENCH=1 NB=.. BD=..` benchmark; `ZDUMP=1` list upward-facing map faces; `MENUCHK=a.bmp MTAB=2` screenshot settings menu.

**WM build (cross-compile)**
Requires `arm-mingw32ce-gcc` (cegcc toolchain):
```bash
bash build_ce.sh /tmp/ceNNN      # outputs to /tmp/ceNNN/src/*.exe
```

### Conventions before editing
1. Tune constants only in `src/tunables.h`; do not hardcode literals inside functions.
2. Player proportions are per-map (`g_pkmap[]` in `ce/main_ce.c`) and apply on map load; do not make it global.
3. Collision, movement, jumping and AI combat are frozen layers: add derived logic on the outside; do not touch these four.
4. Debug mode is kept permanently and supported by every build.
5. The sound bank must not be regenerated wholesale; read the old bank → keep existing samples → append at tail → rewrite header.
6. New maps must pass the QVGA low-end optimization checklist before being added; do not import them raw.

### Remaining work (for maintainers)
- **GPU backend adaptation (main TODO)**: `cs16wm_gles.exe` renders, but driver compatibility is unstable on some devices and not yet deeply adapted; this is the main direction for further optimization.
- **Low-end framerate**: on the Sony Ericsson M1i (320×240) most scenes reach close to 20fps and run well; no-VFP devices such as the 528MHz Qualcomm are still slower. AI combat and world-face drawing are the main costs, left for later optimization.
- **Map-switch memory**: v0.12 adds pre-load memory checks, allocation null checks and delayed loading; still avoid rapid map switching under memory pressure.

### Assets & Copyright (read before release)
See **[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)** for the full attribution list.
- Engine C code, conversion tools, self-made font bitmaps and UI images are original to this project and released under the LICENSE in this repo.
- Player / weapon models, some sound effects and textures are reused from the public Nokia J2ME port CS16-NOKIA (tazhibramazanov); copyright belongs to the original authors, as listed.
- Original game assets (maps, models, sounds, textures) are copyright **Valve**. **This repository publishes engine source and tools only; no Valve commercial assets are bundled. To run the built product, supply legitimately owned original assets yourself.**

---

## License / 许可
The original engine source and tools in this repository are released under the terms in [LICENSE](LICENSE).
本仓库内原创引擎源码与工具的使用条款见 [LICENSE](LICENSE)。
Third-party assets are NOT covered by this license; see THIRD_PARTY_NOTICES.md.
第三方素材不受本许可覆盖，详见 THIRD_PARTY_NOTICES.md。

> （注：部分内容由豆包 AI 生成）
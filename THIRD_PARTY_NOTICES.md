# 第三方素材声明 / THIRD-PARTY NOTICES

> 本文件列明本项目中**不属于原创**的素材来源、用途与版权归属。
> This file lists assets in this project that are NOT original, their source, use, and copyright holder.
> 原创代码与工具见仓库 LICENSE；第三方素材**不随本项目许可授权**，使用时须遵守原作者与版权方条款。
> Original code and tools are covered by the repository LICENSE; third-party assets are NOT licensed hereby and must comply with their own terms.

---

## 一、沿用自诺基亚公开 J2ME 移植版 CS16-NOKIA
## 1. Reused from the public Nokia J2ME port CS16-NOKIA

- 原项目 / Upstream project：**CS16-NOKIA**
- 原作者 / Author：**tazhibramazanov**
- 原仓库 / Upstream repo：https://github.com/tazhibramazanov/cs16-NOKIA
- 运行平台 / Target：诺基亚 E52 / E72 等 Symbian S60 第三版按键机（J2ME / Java 与 Symbian C++ 双版本）
- 说明 / Note：该上游仓库本身也只公开引擎代码、转换器与服务器，游戏资源（地图、模型、音效、贴图）版权归 Valve，需自备正版 CS 1.6。

下列资源在本 WM 移植中沿用自该公开版本（模型网格、动画、贴图与采样整理格式），相关版权归原作者与 Valve 所有：
The following assets are reused from that public port (meshes, animations, textures and sample packaging); copyright belongs to the original author and to Valve.

### 1.1 人物模型 / Player models
| 文件 / File | 内容 / Content | 来源 / Source |
|---|---|---|
| `sprites/pl_ct.m3` | 反恐精英（CT）人物网格 / CT player mesh | CS16-NOKIA（tazhibramazanov） |
| `sprites/pl_t.m3` | 恐怖分子（T）人物网格 / T player mesh | CS16-NOKIA（tazhibramazanov） |
| `sprites/pl_ct.a3`、`sprites/pl_t.a3` | 人物动画数据 / Player animation data | CS16-NOKIA（tazhibramazanov） |
| `sprites/mdltex.bin` | 人物模型贴图集 / Player model texture atlas | CS16-NOKIA（tazhibramazanov） |
| `sprites/bot_ct.raw`、`sprites/bot_t.raw` | 机器人阵营贴图 / Bot faction sprites | CS16-NOKIA（tazhibramazanov） |

### 1.2 武器与投掷物模型 / Weapon & grenade models
| 文件 / File | 内容 / Content | 来源 / Source |
|---|---|---|
| `sprites/w_c4.m3` | C4 炸药模型 / C4 bomb model | CS16-NOKIA（tazhibramazanov） |
| `sprites/w_flashbang.m3` | 闪光弹模型 / Flashbang model | CS16-NOKIA（tazhibramazanov） |
| `sprites/w_hegrenade.m3` | 高爆手雷模型 / HE grenade model | CS16-NOKIA（tazhibramazanov） |
| `sprites/vm.raw`、`sprites/vm_anim.raw`、`sprites/guns.raw` | 第一人称手持枪模型 / 动画 / 枪械剪影 | CS16-NOKIA（tazhibramazanov） |

### 1.3 音效 / Sound effects
| 文件 / File | 内容 / Content | 来源 / Source |
|---|---|---|
| `sprites/snd.raw` | 枪声、脚步、换弹、受伤、阵亡、弹着点等采样包 / Gunfire, footsteps, reload, hurt, death, impact samples | 自原版 CS 音源提取，经 `tools/mk_snd.py` 重新打包；采样原始版权归 Valve，采样整理与打包格式参照 CS16-NOKIA |

### 1.4 备注 / Notes
- 本项目**未复制** CS16-NOKIA 的引擎代码；WM 版引擎（光栅、碰撞、移动、AI、HUD、菜单）为本项目用 C 语言重新编写。
- No engine code from CS16-NOKIA is copied; the WM engine (rasterizer, collision, movement, AI, HUD, menu) is rewritten in C for this project.
- 如原作者对模型 / 贴图 / 音效的二次分发有明确限制，公开打包前应先取得授权；未获授权时，仓库只公开源码，成品素材由使用者自备。
- If the original author restricts redistribution of models / textures / sounds, obtain permission before bundling; otherwise publish source only and let users supply assets themselves.

---

## 二、原版游戏资源（Valve 版权）
## 2. Original game assets (Copyright Valve)

| 类别 / Category | 内容 / Content | 版权 / Copyright |
|---|---|---|
| 地图 / Maps | `de_dust2`、`de_dust`、`de_train`、`cs_bloodstrike`、`fy_iceworld`、`awp_map` 等 BSP 转换产物（`.cse` / `.nav` / `.pwf`） | 原始地图版权归 **Valve**，《反恐精英 1.6》/《半条命》 |
| 贴图 / Textures | WAD 贴图包、环境贴图、天空贴图（`sky.raw` 等） | 版权归 **Valve** |
| 音效 / Sounds | 枪械、角色、环境采样 | 版权归 **Valve** |
| 模型 / Models | 人物、武器原始美术资源 | 版权归 **Valve** |

> **重要：本仓库不附带任何 Valve 商业资源。** 仓库内可公开的只有引擎源码、转换工具与自制素材；`.cse` 地图、WAD、模型、音效等成品资源需运行者自备合法取得的正版文件。
> **Important: no Valve commercial assets are bundled in this repository.** Only engine source, conversion tools and self-made material are public; map `.cse`, WADs, models and sounds must be supplied by the user from a legitimately owned copy.

---

## 三、本项目原创内容（可随源码发布）
## 3. Original content by this project (releasable with source)

| 类别 / Category | 内容 / Content |
|---|---|
| 引擎代码 / Engine code | `src/` 下全部 C / 头文件：光栅、碰撞、移动、AI、HUD、菜单、触摸层、CE 兼容层 |
| 转换工具 / Tools | `tools/` 下 PC 端 bsp→cse、音效打包、字库生成、模型导出脚本 |
| 自制字库 / Self-made font | `sprites/cjk.raw`、`sprites/font.raw`（由工具离线生成点阵，不含商业字体文件 / generated bitmaps, no commercial font file embedded） |
| 自制 UI / Self-made UI | `sprites/ui_w.raw`、`sprites/intro.raw`、`sprites/menu.raw`、`sprites/menu_loop.raw`、`sprites/splash*.raw` 等 |
| 地图适配 / Map adaptation | 由原版 BSP 导入后做的裁剪、优化、导航文件处理流程与脚本（**不含**原版贴图 / 模型美术资源） |

---

## 四、待补充项（发布前请核对）
## 4. To fill in before release

- [x] 上游诺基亚版署名与仓库链接（见第 1 节：tazhibramazanov / cs16-NOKIA）
- [ ] 核对 CS16-NOKIA 仓库当前 LICENSE（MIT / GPL / 保留所有权利），按其条款确认模型与格式可否二次分发
- [ ] 如使用了其他作者的贴图、图标、音效，逐条补到上方对应表格
- [ ] 确认成品包内是否实际附带了第三方模型；未获授权则从 Release 包中移除

---

## 五、核对清单 / Checklist
## 5. Checklist before going public

1. 仓库只放源码、工具、文档与自制素材；商业 / 第三方模型音效不进仓库。
   Repo holds source, tools, docs and self-made material only; commercial / third-party models and sounds are not committed.
2. 成品完整包与补丁包放在 GitHub **Release** 附件，不塞进 Git 仓库主体。
   Full and patch builds are attached to a GitHub **Release**, not committed into the repo body.
3. 对外说明里写清：引擎原创，模型 / 音效部分沿用 CS16-NOKIA，原版资源版权归 Valve。
   State clearly: original engine; models/sounds partly from CS16-NOKIA; original assets © Valve.

> （注：部分内容由豆包 AI 生成）
# HOI4核心圈教程

> 一份以「核心圈（领袖位 + 顾问槽）」为主题的《钢铁雄心4》模组开发速成教程，附一套可直接对照的苏联（SOV）完整实践工程。
>
> **本仓库是教程 / 代码整合参考，不是开箱即用的成品 Mod。** 主文档是根目录的 [`核心圈速成教程（默认启用领袖为顾问槽）.txt`](./核心圈速成教程（默认启用领袖为顾问槽）.txt)；[`SOV-GUI/`](./SOV-GUI/) 是配套的实践示例（一个完整的 Mod 文件夹）。

作者：**海藻怡（Haizaoyi）** · QQ：**1297517540** · 钢4代码交流群：**霜泽图书馆（翰林院）786250677**

---

## 一、这是什么 / 不是什么

- ✅ **是教程**：把「核心圈」整套必要代码——GUI 布局、国策内嵌窗口、动态本地化、隐藏民族精神、变量触发、本地化文本、立绘 GFX——整合在一个 txt 里，可直接复制对应代码到自己的 Mod。
- ✅ **是实践**：[`SOV-GUI/`](./SOV-GUI/) 是把同一套写法落到苏联 tag（SOV）的**完整可运行工程**，包含「解锁顾问的决议改为任务」等优化，可作为对照和二次修改的起点。
- ❌ **不是成品 Mod**：教程 txt 自己也注明——**请勿放入会被游戏读取的 mod 文件夹或游戏文件夹**；它只是代码整合，使用时请把代码复制到对应文件夹中。
- 核心圈界面在游戏内可正常显示（作者实测）。
- **想加东西可以自己加**：更多领袖 / 顾问 / 特质 / 立绘，照教程复制槽位、变量、`defined_text` 与隐藏精神即可。
- **移植到其他国家本质上要写的东西差不多**：把示例 tag `YYI`（实践工程里是 `SOV_gko` / `SOV_second` 前缀）、本地化键、立绘路径换成你自己国家的即可，主要工作量在换 id、文本、立绘与触发条件。

## 二、主教程：核心圈速成教程（默认启用领袖为顾问槽）.txt

教程以 `YYI` 为示例 tag，按游戏目录分块给出可复制代码，覆盖以下 8 个部分：

| 教程段落 | 放到游戏目录 | 作用 |
|---|---|---|
| GUI（`.gui`） | `interface/xx.gui` | 核心圈窗口布局：领袖位 + 3 个顾问槽，含边框、立绘、姓名、特质框 |
| 核心圈定义 | `common/focus_inlay_windows/xx.txt` | 窗口 id、可见条件、`scripted_images` 立绘 / 边框的变量判定 |
| 国策内嵌 | 国策 `national_focus` 内的 `inlay_window` | 把核心圈窗口嵌进国策界面并设置位置 |
| 动态本地化 | `common/scripted_localisation/xx.txt` | `defined_text` 按变量显示姓名、特质名、特质效果描述 |
| 隐藏民族精神 | `common/ideas/xx.txt` | 顾问 / 领袖特质的实际效果载体（由 `idea_desc|` 读取） |
| 触发动作 | 历史档 / `on_actions` / 决议 / 国策 | `set_variable` 初始化、`if/else_if` 上顾问、`add_ideas` |
| 本地化 | `localisation/simp_chinese/xx.yml` | 标题、姓名、特质、tooltip（UTF-8 带 BOM） |
| 立绘 GFX | `interface/xx.gfx` + `gfx/leaders/GUI/` | 注册 156×210 立绘 sprite |

> 文件名中的「默认启用领袖为顾问槽」指：领袖位默认采用**顾问槽组件**（`GFX_ascended_advisors_unappointed_frame` + 普通 156×210 立绘），不强制制作圆形头像；教程中也保留了圆形领袖立绘组件的注释写法。

## 三、实践工程：SOV-GUI/（苏联国防委员会 GKO）

> 当前 [`SOV-GUI/`](./SOV-GUI/) 已更新为本地最新进度；更新前的初版完整保留在 [`旧版本/SOV-GUI/`](./旧版本/SOV-GUI/)，未删除，仅作旧版本对照归档。

[`SOV-GUI/`](./SOV-GUI/) 是一个**完整 Mod 文件夹**（根目录有 `descriptor.mod`，`supported_version = "1.20.*"`），把教程的 YYI 示例落地为苏联（SOV）版本：

- **3 名领袖**：斯大林、托洛茨基、布哈林（含各自称号与背景描述）；
- **3 名顾问**：朱可夫、伏罗希洛夫、贝利亚（对应隐藏特质「胜利元帅 / 骑兵元帅 / 内务人民委员」）；
- **决议改任务**：旧的串行任命决议设为 `visible = always = no`（仍可被 `complete_decision` 脚本调用），解锁顾问的流程改为任务 / 事件驱动；
- **自动同步钩子**：`common/on_actions/SOV_gko_on_actions.txt` 用 `on_daily_SOV` 在苏联内战 / 政变结束后按当前实际领袖同步核心圈变量、精神与立绘，并幂等弹出就任事件；
- 完整简体中文本地化、5 张领袖 / 顾问立绘 DDS、决议分类图。

### 安装方法

1. 把整个 [`SOV-GUI/`](./SOV-GUI/) 文件夹复制到 HOI4 的 `mod/` 目录（保证 `descriptor.mod` 与 `common/`、`interface/` 等文件夹同级）；
2. 在启动器中启用该 Mod（名称：**苏联国防委员会（GKO）GUI**）；
3. 进入苏联（SOV）开局 / 国策即可看到核心圈界面。

> 该工程是**对照参考**，不是必须原样使用的成品；建议先跑通它，再按自己国家的 tag 与人物替换。

## 四、目录结构

```text
hoi4-core-circle-tutorial/
├── README.md                                         # 本说明（先读我）
├── 核心圈速成教程（默认启用领袖为顾问槽）.txt          # ★ 主教程：整合好的全套代码，复制使用
├── LICENSE                                           # MIT（原创脚本 / 代码）
├── LICENSE-CC-BY-SA-4.0.txt                          # CC BY-SA 4.0（教程文档 / 原创数据）
├── NOTICE.md                                         # 第三方来源与版权声明
└── SOV-GUI/                                          # 实践工程：苏联 GKO 核心圈（完整 Mod 文件夹）
    ├── descriptor.mod                                # Mod 描述（supported_version 1.20.*）
    ├── common/
    │   ├── decisions/                               # 解锁顾问决议（旧串行决议隐藏，改为任务）
    │   ├── focus_inlay_windows/                     # 核心圈内嵌窗口定义
    │   ├── ideas/                                   # 隐藏占模民族精神（领袖 / 顾问特质）
    │   ├── national_focus/soviet.txt                 # 苏联国策树（在原版基础上接入核心圈）
    │   ├── on_actions/                               # on_daily_SOV 自动同步钩子
    │   ├── scripted_localisation/                   # 动态本地化 defined_text
    │   └── 国策改了啥.txt                             # 国策修改备注
    ├── events/                                      # 就任事件
    ├── gfx/                                         # 领袖 / 顾问立绘与决议分类图
    ├── interface/                                   # SOVGKOGUI.gui / SOVGKOGUI.gfx
    ├── localisation/simp_chinese/                   # 简体中文本地化（UTF-8 BOM）
    └── 核心圈速成教程（默认启用领袖为顾问槽）.txt     # 模组内附教程副本
旧版本/
└── SOV-GUI/                                         # 旧版实践工程归档（2026-12-17 初版，原样保留）
```

## 五、移植到其他国家（速查）

1. **换 tag 与前缀**：全局把 `YYI`（实践工程为 `SOV_gko` / `SOV_second`）替换成你的国家 tag 与自定义前缀，避免与原版 / 其他 Mod 冲突。
2. **改 GUI**：`interface/*.gui` 里的窗口 / 控件 `name`、`context_aware_text`、`context_aware_tooltip` 引用同步改名。
3. **改核心圈定义**：`common/focus_inlay_windows/*.txt` 里的 `window_name`、`scripted_images` 变量名与立绘 GFX。
4. **改动态本地化**：`common/scripted_localisation/*.txt` 里的 `defined_text` 名与 `localization_key`。
5. **改隐藏精神**：`common/ideas/*.txt` 里的特质 id 与 `modifier` 效果。
6. **改变量触发**：历史档 / `on_actions` / 决议 / 国策里的 `set_variable`、`if/else_if`、`add_ideas`。
7. **补本地化**：`localisation/simp_chinese/*.yml`，UTF-8 带 BOM、LF、`l_simp_chinese:` 头。
8. **补立绘**：准备 156×210 图片（png / jpg / dds 均可，推荐 png），在 `interface/*.gfx` 用 `spriteType` 注册，并把 GFX 名写进核心圈定义。

> 每个国家要写的东西都差不多：核心圈窗口、槽位变量、动态本地化、隐藏精神、触发与本地化。人物越多，就照教程多复制几组槽位 / 变量 / `defined_text` / 精神即可。

## 六、编码与格式约定

- **脚本**：UTF-8 无 BOM、LF 换行、Tab 缩进（实践包内个别文件原为 CRLF，入库时已统一为 LF，内容不变；BOM 按原文件保留）。
- **本地化 yml**：UTF-8 带 BOM、LF、`l_simp_chinese:` 头。
- **立绘**：建议 156×210，优先 png。

## 七、许可与第三方声明

- **原创脚本 / 代码**（教程中的代码片段、`SOV-GUI` 内由海藻怡原创的 `SOV_gko_*` 脚本）：[MIT License](./LICENSE)。
- **教程文档与原创数据 / 说明**（含本 README、教程 txt 的编排与讲解）：[CC BY-SA 4.0](./LICENSE-CC-BY-SA-4.0.txt)，署名「海藻怡」，相同方式共享。
- **第三方 / 原版衍生内容不随本仓库许可转授**：`SOV-GUI` 中包含源自《Hearts of Iron IV》原版的文件（如 `common/national_focus/soviet.txt`、`history/countries/SOV - Soviet union.txt`）以及领袖 / 顾问立绘等美术资源，版权归 Paradox Interactive 及相应权利人所有，仅作学习与对照之用。详见 [NOTICE.md](./NOTICE.md)。
- 《Hearts of Iron IV》、HOI4、钢铁雄心 4 及相关名称、标志、游戏内容的版权与商标均归 **Paradox Interactive** 所有。本仓库为非官方玩家社区教程，不代表 Paradox Interactive 立场，亦未获得其背书或授权。

## 八、作者与反馈

海藻怡（Haizaoyi） · QQ：1297517540 · GitHub：[@COOOER](https://github.com/COOOER)

欢迎提交 Issue / PR 补充更多国家的移植示例、修正代码或补充说明。

# 维护台账（MAINTENANCE）

angela-cinematic 月度维护记录，逐期追加，不改旧期。
口径：候选先入台账（名称、来源链接、证据、适配点），
收编须自有化落地并过基线复测（check_setup 自检＋中英双示例冒烟渲染＋
中文字幕切分回归）才算完成；没验过的只记候选，不合入。

## 2026-12-22（首期）

### 现状对账

- 本地正本：v1.3（d908cf6，2026-11-25），路线图三批已全部落地，
  后续按真实选题驱动（docs/ROADMAP.md）。
- 本地工作区有一批未提交改动（README、engine/engine.py、
  engine/prep_assets.py、engine/stylepacks.py、styles/README.md、
  templates/tutorial、templates/verify，及新增 engine/diagrams.py、
  engine/evidence.py、styles/archive.md、styles/blueprint.md、
  styles/newsprint.md、templates/vertical/、docs/lemo-opuscar-comparison.md），
  属在途工作，本期未触碰、未提交。
- GitHub 远端 dukangalex/angela-cinematic 仍停在首版
  （00740ab，2026-11-28 推送），本地 v1.1–v1.3 与在途改动均未上远端。
  本例行任务不对外发布，推送与否留待主聊天/用户拍板。
- 命名口径不一致：仓内 README 中文别名为「烛龙」，
  维护任务口径为「幕墙映画」。本期只记录，不擅自改名。

### 上游巡查

- Moh4696/cinematic-skill：最近推送 2026-11-09（bf43556），
  早于本仓 2026-11-25 收编基线，此后无新动态，无可收编项。
  https://github.com/Moh4696/cinematic-skill
- motalim-ai/motion-starter-kit：最近推送 2026-10-17（4f71f89），
  此后无新动态。维持只读文本参考口径，未搬代码与媒体。
  https://github.com/motalim-ai/motion-starter-kit

### 候选（只记不合入）

1. **motion-starter-kit 的 logo 动画与 26 种风格画廊**
   （2026-10-16/17 上线，早于收编但当时未收）。
   来源：https://github.com/motalim-ai/motion-starter-kit
   证据：上游提交 2e68255（styles gallery: 26 motion styles）、
   165a413 起的 logo animation 系列。
   适配点：本仓已收 10 种风格说明并自有 14 种预设；
   logo 动画与解说纪录片主线关系弱，优先级低，
   待真实选题需要片头/标识动画时再按只读文本口径评估。
2. **HyperFrames（HeyGen 开源，Apache-2.0）**
   来源：https://getkeyframes.com/blogs/guides/remotion-alternatives
   证据：该页 2026-12-09 核查称其为 HTML/CSS/JS 可寻址动画、
   headless Chrome 逐帧捕获、版本 0.10.27（2026-12-09）。
   适配点：与本引擎纯 Python＋Skia 路线不同栈，
   可借鉴点仅在「动画可寻址/逐帧确定性」这一做法层面；
   本引擎已是逐帧确定性渲染，暂无收编动作，只观察。
   同期对照：Motion Canvas 最新稳定版仍为 3.17.2（2024-12-14），
   Revideo 0.11.0（2026-07）后无提交，Remotion 活跃但为
   source-available 许可——均无可直接收编的实证长处。

### 依赖核对（2026-12-22 查 PyPI）

- skia-python 最新 144.1，与 requirements.txt「tested with 144.1」一致；
  下限 >=87.6 偏宽，138 起 Linux 需系统库 libEGL（见下）。
- edge-tts 最新 7.4.2；本仓以外部命令方式调用（engine/tts_takes.py
  的 --edge-bin），未写入 requirements.txt，属文档缺口，记候选小修，
  待与在途改动一并提交时补注释。
- numpy 最新 2.5.5、pillow 13.0.0、scipy 1.18.1；
  requirements 下限均可满足，venv 内 numpy 2.5.5＋pillow 13.0.0
  导入正常。scipy 为可选依赖，本期 venv 未装，check_setup 正确降级提示。

### 常规维护与回归

- check_setup 自检：系统 Python 缺 skia-python；新建 /tmp venv 装
  skia-python 144.1 后导入失败，根因为本机缺 libEGL.so.1
  （skia-python 138+ 在 Linux 即使 CPU 渲染也需要，PyPI 说明有载：
  https://pypi.org/project/skia-python/ ）。
  小修已落地：engine/check_setup.py 对 libEGL 缺失单独给出
  `apt-get install libegl1 libgl1 libfontconfig1` 提示，
  不再误导为 pip 重装；已实测提示正确输出、退出码 1。
- 中文补丁回归（不依赖 Skia 的部分）：split_takes.weight 对
  「你好，世界。这是一个测试！」=16、纯中文句=11、英文句=41，
  中文权重非零、choose_cuts 中文两句切分正常。
- 语法对账：engine/、examples/、templates/ 全部 .py compileall 通过；
  中英示例 script.json 均可解析。styles/ 现有 14 种风格预设文件，
  与 README「14 种」一致。
- 冒烟渲染（libEGL 装好后补跑）：check_setup 全绿（skia-python 144.1、
  numpy 2.5.5、pillow 13.0.0，退出码 0）。中英示例本体缺
  audio/timing.json 与 assets/prep（地图/照片未取），无法直接渲示例；
  改用最小合成场景（BigText＋Counter＋Stamp、合成 timing）中英各渲
  640x360 两帧探针，4 帧 PNG 均正常产出。中文三处补丁回归：
  逐词对齐 W(2,'十二')=7.04s（行区间 4–8s，未塌到行首）；
  字幕分块中文逐字切分、按标点断块正常；台词切分见上。
  无项目字体时中文为豆腐块，拷入 examples/wright-zh/fonts 后
  「十二秒」正常渲染——字体随项目走的口径成立。

- 2026-12-21 用户拍板：中文别名统一为「幕墙映画」，仓内「烛龙」已改毕（README 与对照文档）；「烛龙」留作版本代号候选。

<div align="center">

# 封面设计 Skill

**定好标题，出 6 套封面方案；挑中一张，自动适配全套尺寸。**

非哥长期做视频封面、反复抽卡和返工后，整理出的一套四步中文封面工作流。

<sub>Feige Cover Design Skill　·　Codex · Claude Code　·　MIT 开源　·　基于 gbro-cover-design 继续创作</sub>

[看案例](#真实-34-封面) · [四步工作流](#四步工作流) · [快速开始](#快速开始) · [默认输出](#默认输出) · [和上游有什么不同](#和上游有什么不同)

<br>

<img src="./examples/approved-covers/minimax-h3-local-deployment-3x4.png" width="24%" alt="MiniMax H3 本地部署喂饭级教学 3:4 封面">
<img src="./examples/approved-covers/workbuddy-beginner-tutorial-3x4.png" width="24%" alt="WorkBuddy 新手入门教学 3:4 封面">
<img src="./examples/approved-covers/workbuddy-seven-office-skills-3x4.png" width="24%" alt="WorkBuddy 7 个神仙办公 Skill 3:4 封面">
<img src="./examples/approved-covers/opensquilla-topic-radar-3x4.png" width="24%" alt="OpenSquilla 搭建 AI 选题雷达 3:4 封面">

</div>

## 它解决什么问题

让 AI “改个尺寸”，经常会坏在两头：

- **普通比例被改过头**：原本成熟的标题、人物和 Logo 关系被拆散；
- **超宽比例被硬压**：直接重绘或压扁，人物、文字、色彩和构图都走样。

这个 Skill 把两类任务分开：`3:4 / 4:3 / 1:1 / 5:2 / 16:9 / 2.35:1` 默认保持原构图，只做必要微调；只有精确 `2000×400` 的 `5:1` 才允许重新排版，而且优先复用满意母版里的原像素。每张结果都要过文字、空间、人物、手、Logo、尺寸和色彩这几关，哪个比例不行只重做哪个。

## 真实 3:4 封面

上面四张不是四套固定模板，而是同一套流程围着不同标题，重新设计人物动作、核心物、标题和品牌色：

- **MiniMax H3 本地部署**：人物托举两个产品核心，品牌色从左右向中间汇合；缩成小图时，大标题、真人和两个产品的关系仍然看得清。
- **WorkBuddy 新手入门教学**：把应用图标做成一个巨大的实体工具，人物一托一指，就把“入门”讲明白了，没有退回普通的人物站桩。
- **WorkBuddy 7 个神仙办公 Skill**：用七层办公抽屉装下数字和功能，人物正拉出结果那一层，这个画面只属于这个标题。
- **OpenSquilla 搭建 AI 选题雷达**：品牌核心改造成一台近距离的雷达，人物一边操作一边交付结果，黑橙材质把标题、动作和产品统一起来。

以上图片由作者明确授权在本仓库公开展示。案例图片、人物肖像和第三方商标不随根目录的 MIT 许可证开放再利用，详见[案例素材许可边界](./examples/LICENSE.md)。

## 四步工作流

**一、先确认封面标题。** 已经想好标题，就原文锁定，不擅自改写；没想好，把 Obsidian 里的脚本、正文或内容直接发给 Agent，它提炼 5 个短标题并给出主推。标题没确认之前，不写完整的画面提示词。

**二、按标题判断涉及哪些平台。** 标题确认后，Agent 判断这期涉及几个明确的平台、产品或模型，它们是并列、对比还是流程关系。比如“MiniMax H3 本地部署教学”同时涉及 ComfyUI 和 MiniMax，可以放两个平台图标；普通单产品教程只放一个准确的图标和一个内容核心物，不为凑数堆 Logo。

**三、出六套提示词，抽出满意母版。**

- 默认给 6 套造型和视觉事件都不一样的完整提示词。
- 同时准备标题真正需要的官方平台图标：本地有核验过的就复用，没有再从官方来源取。
- 你准备一张清楚的正面照片，只用来认人，不继承自拍的姿势、衣服、背景和光线。
- 非哥自己目前把提示词、人物图和平台图标交给 ChatGPT 网页端的 ChatGPT Images 2.0 抽卡，这是多轮实测后的选择；公开的 Skill 也兼容其他支持参考图的图像模型。
- 只有你明确说满意、采用或定稿的那张，才会成为后面适配尺寸的唯一母版。

**四、一张母版适配全套尺寸。** 默认从 `3:4` 母版生成 `4:3`、`1:1`、`5:2`、`16:9`、`2.35:1` 和 `5:1`：

- 普通比例保持原构图和元素组合，只做必要的等比缩放、轻微挪动、间距和背景延展。
- `5:2` 可以做工具箱网站的滚屏海报，也适合 X 的文章封面。
- `1:1` 和 `2.35:1` 通过检查后，再拼一张公众号文章用的组合图（左边方图 + 右边宽图）。
- `5:1` 用在飞书云文档这类超宽背景，固定 `2000×400`：先生成空背景，再把母版里的标题、人物、Logo 和核心物拆开重排；不许整图压扁、整图重绘或全局调色。
- 每张都按原尺寸检查错字、空间、人物、手、Logo、构图、尺寸和色彩，只重做不合格的比例。

## 快速开始

**1. 克隆到一个独立目录**

```bash
mkdir -p "$HOME/.local/share/agent-skills"
git clone https://github.com/s840207702/feige-cover-design-skill.git \
  "$HOME/.local/share/agent-skills/feige-cover-design-skill"
python3 -m pip install -r \
  "$HOME/.local/share/agent-skills/feige-cover-design-skill/requirements.txt"
```

**2. 装进要用它的项目**

进入实际要用这个 Skill 的项目再建链接，不要在 `feige-cover-design-skill` 仓库里面执行。把第一行换成你项目的绝对路径。

Codex 项目：

```bash
cd /absolute/path/to/your-codex-project
mkdir -p .agents/skills
ln -s "$HOME/.local/share/agent-skills/feige-cover-design-skill" \
  .agents/skills/feige-cover-design
```

Claude Code 项目：

```bash
cd /absolute/path/to/your-claude-project
mkdir -p .claude/skills
ln -s "$HOME/.local/share/agent-skills/feige-cover-design-skill" \
  .claude/skills/feige-cover-design
```

不想用软链接，也可以把整个仓库复制进目标项目对应的 Skill 目录。装好后重启或刷新 Agent，用 `$feige-cover-design` 调用。

**3. 直接说**

从主题开始：

```text
使用 $feige-cover-design，为“本地部署大模型的新手教程”设计封面。先帮我确认标题。
```

标题已经定了：

```text
使用 $feige-cover-design。标题固定为“本地部署大模型”，输出 6 套真正不同的封面提示词。
```

母版已经选好：

```text
使用 $feige-cover-design，把这张满意母版生成完整尺寸包，包括 5:1 和公众号组合图。
```

## 默认输出

| 内容 | 规格 |
| :--- | :--- |
| 母版 | 默认 `3:4` |
| 完整尺寸包 | `3:4`、`4:3`、`1:1`、`5:2`、`16:9`、`2.35:1`、`5:1` |
| `5:1` 超宽图 | 精确 `2000×400` |
| 公众号组合图 | 通过检查的 `1:1 + 2.35:1` |

<details>
<summary><b>仓库里有什么，哪些要靠你的 Agent</b></summary>
<br>

| 能力 | 仓库自带 | 由 Agent 或图像工具完成 |
| :--- | :--- | :--- |
| 标题确认与视觉判断 | 是 | Agent 执行 |
| 六套提示词的差异检查 | 是 | Agent 执行 |
| 普通比例与 5:1 的策略 | 是 | Agent 读规则后调用图像工具 |
| 图像生成与编辑模型 | 否 | 需要宿主有图像生成或编辑能力 |
| 官方 Logo 获取 | 规则自带 | 需要联网，或由你提供文件 |
| 确定性的 PNG 分层合成 | 是 | Python + Pillow |
| 公众号组合图 | 是 | Python + Pillow |
| 人物照片 | 否 | 只用你在当前任务里主动给的附件 |

它不是一个在线生图服务。如果你的 Agent 不能生图，它仍会交出可复制的提示词和完整的检查标准，你可以拿到自己选的图像工具里去生成。

</details>

<details>
<summary><b>本地脚本</b></summary>
<br>

```bash
python3 scripts/render-ratio-pack.py --self-test
python3 scripts/build-wechat-cover-stitch.py --help
python3 scripts/audit_public.py
python3 -m unittest discover -s tests
```

`render-ratio-pack.py` 只在需要按原像素重排图层时用，尤其是 `5:1`；普通比例第一轮不用先抠图。

</details>

## 和上游有什么不同

本项目基于 [pyang5166/gbro-cover-design](https://github.com/pyang5166/gbro-cover-design) 的 MIT 开源工作继续创作，它又是从 [feitangyuan/oh-my-cover-design](https://github.com/feitangyuan/oh-my-cover-design) 演进来的。上游提供了重要的起点：从文章内容生成真人封面提示词、默认 3:4 竖版、使用人物和产品参考图。非哥在长期的实际生产里，重新设计了主要的工作流：

| 上游的起点 | 这一版的做法 |
| :--- | :--- |
| 固定 3:4、三轮提问、10 种风格模板 | 标题确认后自动判断视觉方向，默认出 6 个只属于这期内容的视觉事件，不要求你先懂风格分类 |
| 人脸图 + 额外的产品素材 | 人物参考只用来认人；平台图标按标题自动核验和准备，头像型图标不会被放大成第二张巨脸 |
| 输出一份生图提示词 | 输出 6 份真正不同的完整提示词，由你抽卡并确认满意的母版 |
| 只管 3:4 提示词 | 母版确认后适配 `4:3 / 1:1 / 5:2 / 16:9 / 2.35:1 / 5:1`，并生成公众号组合图 |
| 提醒检查中文 | 建立必须对的文字清单，每个比例按原尺寸检查，只重做错字、留白或构图不行的比例 |
| 没有极限横幅的专门做法 | 给精确 `2000×400` 的 `5:1` 加上空背景补全和原像素主体重排，不整图压扁、不重绘 |

完整的上游版权和差异说明见 [NOTICE.md](./NOTICE.md)。

## 隐私与品牌边界

- 除了 `examples/approved-covers/` 里明确授权公开的成品，仓库不含人物原始照片、私有案例、历史输出或本机素材目录。
- 人物照片只该由你在当前任务里主动提供，不该被默认归档或提交到 Git。
- 产品名、Logo 和商标归各自的权利方，只从官方来源取得并按其规则使用。
- 没有明确授权，不要把客户案例、人物肖像或生成的成品提交到公开的 `examples/`。
- 示例目录另有[案例素材说明](./examples/LICENSE.md)，更多安全边界见 [SECURITY.md](./SECURITY.md)。

<details>
<summary><b>仓库结构</b></summary>
<br>

```text
.
├── SKILL.md
├── agents/openai.yaml
├── references/
├── scripts/
├── tests/
├── examples/
├── licenses/
├── CONTRIBUTING.md
├── SECURITY.md
├── NOTICE.md
└── LICENSE
```

</details>

## 参与贡献

欢迎提交跨平台脚本、比例适配测试、公开授权的案例和检查规则的改进，请先读 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 许可证

Skill 的文字和代码用 [MIT 许可证](./LICENSE)。[gbro-cover-design](https://github.com/pyang5166/gbro-cover-design) 的完整 MIT 版权文本保存在 [licenses/gbro-cover-design-LICENSE](./licenses/gbro-cover-design-LICENSE)，其中也保留了 `oh-my-cover-design` 的上游声明。案例图片、人物肖像、商标和第三方素材不会因为根目录的 MIT 许可证自动获得授权。

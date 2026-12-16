# 翔宇力仁学校 VIS 专属顾问 · Skill 包

把 `skill/` 整个目录放进 agent 的 skills 目录，即获得两项能力：**物料提示词生成**、**成品合规审查**。本文件说明包内结构；品牌规范本身不在这里，全部在 SKILL.md 及其 references。

## 目录结构

```
skill/
├── README.md                        本文件：包结构与使用说明
├── SKILL.md                         主入口：品牌基准、模式路由、生成七要素、审查四段式
└── references/
    ├── brand-baseline.md            别称映射、素材技术档案、常见误用与正确替代
    ├── prompt-templates.md          四类物料（帆布包 / 海报 / 礼盒 / 展板）七要素范例
    └── review-report-template.md    四段式报告模板 + 合规、不合规各一份样例 + 取色量距要点
```

## 四个文件各自解决什么

| 文件 | 何时被读到 | 内容边界 |
| --- | --- | --- |
| `SKILL.md` | 技能被触发时必读 | 只放不可篡改的基准（全称、HEX、X 比例、三条红线）、模式路由、两项能力的执行骨架、素材库索引。约 120 行，保持精简 |
| `references/brand-baseline.md` | 用户用别名提问、需要核对素材规格、或要解释“为什么不能改色”时 | 别称 → HEX 映射表；四份素材的尺寸、画面构成、实测主色、可用边界；六类常见误用与正确替代 |
| `references/prompt-templates.md` | 进入生成模式、需要示范写法时 | 通用骨架 + 帆布包 / 招生海报 / 节庆礼盒 / 校园展板四套完整提示词，均写全七要素 |
| `references/review-report-template.md` | 进入审查模式、需要出报告时 | 四段式骨架、合规样例、红线命中样例、取色与量距的判定阈值 |

分层原则：`SKILL.md` 只放每次都要用的硬规则，细节和范例下沉到 references，按需加载，不占上下文。

## 图形资产怎么配

仓库只提交文本，二进制素材仍在原目录，使用时复制进 `skill/assets/`：

| 复制到 skill/assets/ | 来源 | 尺寸 | 标识 |
| --- | --- | --- | --- |
| `logo-horizontal.png` | [01-logo/logo-horizontal.png](../01-logo/logo-horizontal.png) | 1326 × 320 | 横版中英组合标 / 主标志 |
| `emblem-round.jpg` | [01-logo/emblem-round.jpg](../01-logo/emblem-round.jpg) | 493 × 493 | 圆形校徽 / 徽章 |
| `seal.png` | [02-wordmark/seal.png](../02-wordmark/seal.png) | 1536 × 1536 | 篆书「翔宇」 |
| `calligraphy.png` | [02-wordmark/calligraphy.png](../02-wordmark/calligraphy.png) | 3072 × 768 | 书法校名「翔宇力仁學校」 |

SKILL.md 中所有 `assets/xxx` 路径均指上述四个文件。

## 装法

1. 取本目录下 `skill/` 整个文件夹（含 references）。
2. 按上表补入 `assets/`，与 SKILL.md 同级。
3. 放进 agent 的 user skills 目录，例如 Windows：`%LOCALAPPDATA%\Doubao\User Data\Default\.doubao\agent_mode\workspace\.user_skills\`，保持目录名 `翔宇力仁学校品牌视觉设计`。
4. 重新载入技能列表即可。

## 触发方式

- 说「翔宇力仁」「力仁紫」「弘德紫」「校徽规范」「校名标准字」「书法校名」「篆书翔宇」「品牌色」；
- 要求做该校帆布包、海报、礼盒、周边、展板、活动主视觉、招生物料；
- 上传设计稿、效果图、视频截图要求检查 / 审核 / 复核 / 定稿前把关。

## 口径提醒

- 品牌基准色以 VIS 文档为准：主色 `#881876`（PANTONE 2355 C）、辅助深紫 `#4C2F86`、对立浅米白 `#F9F9F2`。
- 仓库根 README 中写的 `#822C78` 是从 `logo-horizontal.png` 实测所得，与本仓库位图同源（实测 `#832B77`），属压缩偏移，不构成第二套标准；两份文档并存时以 `#881876` 为准。
- 四份素材均为白底不透明位图，只作形态参考与浅底占位；深底反白、烫金、印刷落地须另取矢量源文件。

# Peach PPT Skills

**黄桃 Kew** · 适用于 Claude、Claude Code 和 Codex 的中文 PPT 技能

过去六年，从世界 500 强企业的内部汇报到日常学习，我在不同场景中反复制作和修改 PPT。改稿时，我常问自己，观众看完这一页，能多理解什么？又凭什么相信这个结论？

我把这些经验融入了 Peach PPT Skills，在 [Deckary 开源的咨询演示技能 consulting-slides](https://deckary.com/blog/claude-powerpoint-skills) 基础上，重点改进了三个方面。

- **视觉表达**　让图表讲清数据和关系，随你提供的模板调整大小、间距、字体与配色。
- **故事线的连贯性**　把每页标题连起来读，能顺着同一个问题从证据走到结论。逐页展开框架时，观众也能看出当前讲到哪里。
- **信息效率**　删掉重复结论和无意义的小字，保留读懂数据、判断结论所需的依据和条件。

欢迎大家[提建议、分享使用体验](https://github.com/qoqo794263-byte/peach-ppt-skills/issues/new)。如果哪一页让你读得费劲，也欢迎告诉我你原本希望它怎么讲。公开分享截图前，请先隐去敏感信息。

**[下载最新版安装包](https://github.com/qoqo794263-byte/peach-ppt-skills/releases/latest/download/peach-ppt-skills.zip)**　·　[安装教程](#安装教程)　·　[查看 18 个图文示例](docs/images/visual-gallery.png)　·　[版本记录](https://github.com/qoqo794263-byte/peach-ppt-skills/releases)

## 同一组信息，放进两套模板

![两套模板中，72% 的点阵和缺席原因问题树采用不同的字体、间距、形状和配色](docs/images/template-match.png)

假设 100 人报名，72 人到场。点阵图让观众直观看到比例。至于另外 28 人为什么没来，材料还没有证据。问题树把时间、地点和提醒列为**待验证**的方向。

换模板时，图形按新页面的内容区重排，保留数据比例和推理关系。上图为示意数据和排版样例。

## 安装教程

先下载上方的 **peach-ppt-skills.zip**。请选发布页 Assets 下的同名文件。GitHub 自动生成的 Source code 压缩包包含整个仓库，目录结构不同。

### Claude 网页或桌面应用

1. 在设置中确认已启用代码执行和文件创建。团队账号还需管理员开放自定义技能。
2. 打开 [Plugins](https://claude.ai/plugins)，选择 Add → Upload plugin。如果侧栏显示 Customize，选择 Skills → ＋ → Create skill → Upload a skill。
3. 上传刚下载的 ZIP，无需解压。确认列表里出现并启用了 `peach-ppt-skills`，新建对话试用。

若界面不同，请看 [Claude 官方安装说明](https://support.claude.com/en/articles/12512180-use-skills-in-claude)。

### Codex 或 Claude Code

解压 ZIP，把整个 `peach-ppt-skills` 文件夹放进下表对应目录。保留 references 和 agents 子目录。只需选择你使用的工具和一种安装范围。

| 工具 | 所有项目 | 仅当前项目（相对项目根目录） |
| --- | --- | --- |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |

`~` 表示用户主目录。目录不存在时先创建。安装后应能直接找到例如 `~/.agents/skills/peach-ppt-skills/SKILL.md`，中间不要多套一层同名文件夹。

新开会话，在 Codex 输入 `$peach-ppt-skills`，或在 Claude Code 输入 `/peach-ppt-skills`，再附上需求。也可以把本仓库链接交给有本机文件权限的 AI，要求它只安装 [技能目录](skills/peach-ppt-skills)，并保留已有修改。

官方说明见 [Codex Skills](https://developers.openai.com/codex/skills/) 和 [Claude Code Skills](https://code.claude.com/docs/en/skills)。

## 第一次试用

复制下面这段作为测试，不需要提供私人材料。

> 请使用 peach-ppt-skills 给活动运营团队做两页复盘。示例数据为 100 人报名、72 人到场，缺席原因未知。第一页讲到场率，第二页提出三个后续调查问题。区分事实和假设，优先交付可编辑的 PPTX。

检查结果时，看看第一页能否直接读出 72%，第二页有没有把猜测写成事实。若你上传了模板，再看两页的字体、配色和间距是否与模板一致。

本技能提供制作方法和图示参考。实际生成、修改和预览 PPTX 需要宿主 AI 具备相应文件工具。无法生成文件时，技能会要求 AI 说明限制并提供逐页方案。

## 图库怎么用

先问这一页要让观众看懂什么，再决定是否画图。图形没有帮助时，一句话就够了。

![18 个信息可视化与咨询结构图示例](docs/images/visual-gallery.png)

[按问题查选图指南](skills/peach-ppt-skills/references/visual-guide.md) · [阅读技能正文](skills/peach-ppt-skills/SKILL.md)

## 更新与来源

下载链接始终指向最新正式版。已安装的副本需要重新上传或替换，更新前请先备份自己的修改。

欢迎下载、安装并使用本技能制作演示。方法借鉴 Deckary consulting-slides，详见[方法来源与第三方说明](skills/peach-ppt-skills/references/sources.md)。

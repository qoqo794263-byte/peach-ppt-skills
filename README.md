# Peach PPT Skills

**By 黄桃 Kew** · A PowerPoint skill for Claude, Claude Code, and Codex

Over the past six years, I’ve made and revised slides for everything from my day-to-day studies to internal briefings at Fortune 500 companies.

When I make slides for myself, I can fill in the gaps from memory. An audience has to be able to follow the reasoning on the page. So when I revise a slide, I ask two questions. **What will people understand after seeing it? What gives them reason to believe it?**

I built Peach PPT Skills on [Deckary’s open-source consulting-slides skill](https://deckary.com/blog/claude-powerpoint-skills), focusing on three things.

- **Visual clarity.** Choose a chart that makes the relationship visible. Fit its typography, spacing, and colors to the deck.
- **A coherent story.** Read the slide titles in order. They should take the audience from the question through the evidence to the conclusion.
- **Information efficiency.** Cut captions that repeat the headline. Keep the details that change how people interpret a number or a claim.

**[Download the latest ZIP](https://github.com/qoqo794263-byte/peach-ppt-skills/releases/latest/download/peach-ppt-skills.zip)** · [Installation](#installation) · [18 visual examples](#choosing-a-visual) · [Release notes](https://github.com/qoqo794263-byte/peach-ppt-skills/releases)

The skill instructions and bundled reference gallery are written in Chinese. You can specify the language of your presentation in your prompt.

## One finding, two templates

![Two layouts show the same 72 percent attendance rate and three possible explanations for absences.](docs/images/attendance.svg)

Imagine 100 people registered for an event and 72 attended. A dot grid shows the turnout. But the count alone can’t tell us why the other 28 stayed away. The issue tree gives the team three questions to investigate.

The two layouts use different fonts, spacing, colors, and shapes. Both preserve the numbers and the distinction between **what we know** and **what we still need to ask**.

## Installation

Use **peach-ppt-skills.zip** under Assets on the [latest release](https://github.com/qoqo794263-byte/peach-ppt-skills/releases/latest). GitHub’s automatic source archives contain the entire repository and have a different folder structure.

### Claude on the web or desktop

1. Enable code execution and file creation in Settings. Managed workspaces may also require an administrator to enable custom skills.
2. Open [Plugins](https://claude.ai/plugins) and choose **Add → Upload plugin**. If your sidebar shows **Customize**, choose **Skills → + → Create skill → Upload a skill**.
3. Upload the ZIP without extracting it. Check that `peach-ppt-skills` is enabled, then start a new conversation.

[Claude’s installation guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### Codex or Claude Code

Extract the ZIP. Place the entire `peach-ppt-skills` folder, including `references` and `agents`, in one of these directories.

| Tool | All projects | One project, relative to its root |
| --- | --- | --- |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |

Here, `~` is your home directory. Create the destination if needed. For a user-wide Codex installation, the file should be at `~/.agents/skills/peach-ppt-skills/SKILL.md`. Check for an extra nested folder if the skill doesn’t appear.

Start a new session and type `$peach-ppt-skills` in Codex or `/peach-ppt-skills` in Claude Code, followed by your request. You can also ask an agent with local file access to install just the [skill folder](skills/peach-ppt-skills) and preserve any local edits.

[Codex documentation](https://developers.openai.com/codex/skills/) · [Claude Code documentation](https://code.claude.com/docs/en/skills)

## Try it

> Use peach-ppt-skills to make a two-slide event review in English for the operations team. Of 100 people who registered, 72 attended. We don’t know why the other 28 missed it. Show turnout on slide one. On slide two, propose three questions for a follow-up survey. Keep observations separate from hypotheses. Deliver an editable PowerPoint file if possible.

Check whether you can spot 72% immediately and whether the second slide leaves the causes open. If you supplied a template, compare the typography, colors, and spacing with a neighboring slide.

Creating, editing, and previewing a PPTX depends on the tools available in your AI app. If it can’t generate the file, the skill asks it to explain the limitation and provide a slide-by-slide plan.

## Choosing a visual

Start with the question the audience needs to answer. Sometimes a single sentence does the job.

| Audience question | Visual options |
| --- | --- |
| How much, and what changed? | Dot grid, comparison bars, waterfall chart |
| Where do people drop out or go next? | Funnel, Sankey diagram |
| What shapes competition and priorities? | Porter’s Five Forces, two-axis matrix, value chain |
| Who contributes what? | Ecosystem map, strategy house, McKinsey 7S |
| What should we investigate? | Issue tree, fishbone diagram |
| How does the process work over time? | Swimlane, flywheel, timeline, before-and-after process comparison |
| What should people reflect on? | A single question in plain text |

[View all 18 examples in Chinese](docs/images/visual-gallery.png) · [Visual selection guide in Chinese](skills/peach-ppt-skills/references/visual-guide.md) · [Skill instructions in Chinese](skills/peach-ppt-skills/SKILL.md)

## Feedback and updates

I’d love to hear [what worked and what you’d change](https://github.com/qoqo794263-byte/peach-ppt-skills/issues/new). If a slide was hard to follow, tell me what you wanted the audience to see first. Please remove sensitive information before sharing screenshots.

The download link always points to the latest release. To update an installed copy, back up local changes and replace the folder or upload the new ZIP.

[Sources and third-party acknowledgments](skills/peach-ppt-skills/references/sources.md)

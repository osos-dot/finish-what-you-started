# Finish What You Started (FWYS)

<img src="plugins/finish-what-you-started/assets/fwys-icon-target.png" alt="FWYS logo, a sage path leading to an amber target" width="80" height="80">

By Omri Sigelman

**Skill name:** Finish What You Started. **FWYS** is short for **Finish What You Started**. Once installed, say **Start FWYS** or **Start Finish What You Started** to begin.

**Keep your AI projects on track, from the first prompt to the finish line.**

It’s easy to start a project with AI and look up ten prompts later to find you’re somewhere else. Finish What You Started keeps the original goal visible, makes changes to the plan explicit, and helps you check whether you got the result you wanted. Use FWYS at the start of a new project you’re working on with AI. Early notes are welcome. **Resume FWYS** picks up a project you originally started with the skill.

![Finish What You Started route from Discover to Grow, with direction approval, plan approval, and a learning loop after delivery](assets/fwys-cover.jpg)

**Discover → Focus → Design + Plan → Deliver → Grow / Scale**

Approve the direction after Focus and the execution plan after Design + Plan. After delivery, the **Learning Loop** compares what happened with what you planned and informs whether to refine, repeat, scale, or stop.

Finish What You Started uses the context you already supplied, batches consequential questions, and targets 3–5 interactions to an approved plan. Two material approvals cover the direction and the execution plan. Each stage has its own evidence-based readiness check. Use **Dashboard** for the full view of goals, KPIs, tasks, evidence, and decisions.

## Install

### Codex plugin

Clone or download this repository. With the repository root as your working directory, run:

```sh
codex plugin marketplace add .
```

In the ChatGPT desktop app, restart if needed, open the Plugins Directory, select the **Finish What You Started** source, and install **finish-what-you-started**. Open a new chat and select the bundled skill from the skill picker. Send **Start FWYS — [your project idea]**.

After this repository has a GitHub URL, Codex also supports adding the source directly with `codex plugin marketplace add OWNER/REPO`, replacing `OWNER/REPO` with the published repository path. [OpenAI plugin packaging guide](https://developers.openai.com/plugins/build/plugins)

### Standalone skill

Copy the entire [finish-what-you-started skill folder](plugins/finish-what-you-started/skills/finish-what-you-started/) to `~/.agents/skills/` for user-level Codex access, or to a local project's `.agents/skills/` for that project only. In a new Codex chat, invoke it with `$finish-what-you-started`. If your host accepts skill ZIP uploads, use the standalone skill asset on the release. Assistants that support attachments can use [SKILL.md](plugins/finish-what-you-started/skills/finish-what-you-started/SKILL.md) directly. [OpenAI skills guide](https://learn.chatgpt.com/docs/build-skills)

## Try it

> Start FWYS — Plan a two-week library room-booking pilot for current members. Use existing tools and no paid services. Aim for 8 of 10 test members to reserve a room unassisted within two minutes. Draft only.

Expect a proposed direction, a meaningful alternative, and a test of the booking outcome. The 8-of-10 figure should appear as a target. Ask for **Dashboard** to see the five stages or **Export checkpoint** to carry the plan into another chat.

Other commands include **Status**, **Review**, **Approve direction**, **Approve plan**, **Resume FWYS**, **Grow review**, and **Save learning**. See [the skill](plugins/finish-what-you-started/skills/finish-what-you-started/SKILL.md) for the full workflow and acceptance criteria.

## Project data

The package ships with no project records, connectors, or analytics service. An assistant can maintain structured project state and approved learnings where it has authorized access to a private location. In other environments, use a portable checkpoint. Keep your project records outside this repository when publishing or contributing. File-backed progress requires a host that can both read and write the chosen location.

## Repository layout

- `plugins/finish-what-you-started/skills/finish-what-you-started/SKILL.md` is the canonical workflow.
- `plugins/finish-what-you-started/plugin.json` packages the workflow as a portable plugin.
- `.agents/plugins/marketplace.json` makes the plugin discoverable from this repository.
- [CHANGELOG.md](CHANGELOG.md) records release changes.

See [the self-test](SELF-TEST.md) for a repeatable walkthrough.

## License

The skill instructions, configuration, and documentation are available under the [MIT License](LICENSE). The Finish What You Started and FWYS names, logo, and cover artwork are excluded from that license.

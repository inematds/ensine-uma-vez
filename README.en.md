# Ensine Uma Vez

[![Ensine Uma Vez](guia/assets/banner-en.jpg)](https://inematds.github.io/ensine-uma-vez/guia/en/)

**🇧🇷 [Português](README.md) · 🇬🇧 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

Ensine Uma Vez is a kit for turning a conversation that went well into a procedure AI can repeat. It is for people who still explain the same task every week and want to start delegating it. You save the corrections, test the procedure with a new case, and decide when you can stop reviewing every deliverable. Use it with Claude Code or Codex and a task you have already completed with AI.

[Step-by-step guide](https://inematds.github.io/ensine-uma-vez/guia/en/)

## The autonomy ladder

| Level | What the work looks like |
|---|---|
| AL1 | You do it on your own. |
| AL2 | AI suggests. You execute. |
| AL3 | AI does the task with you, step by step. |
| AL4 | AI follows the saved procedure and gives you the result to review. |
| AL5 | The routine runs with rules, limits, and alerts. You are called in for exceptions. |

Classify the task by what it can do today. Start with a small routine, such as turning meeting notes into next steps. Save only the correction that applies to the next meeting as a rule. Try the procedure in a typical situation and another one that should call a person.

## How much it costs

The guide and the kit are free. You need access to Claude Code or Codex, and each conversation uses up your plan's limit. The kit doesn't call any API or charge for usage. To find out how much the plan costs, check the pricing on the official website.

- **🧠 AI:** Reads the approved conversation, writes the procedure, tests it with new cases, and fixes what failed. Each round uses up your plan's limit.
- **⚙️ Software, no AI:** The rehearsal with fictional meetings runs in Python 3 on your computer, with no internet and no AI. You can repeat it as often as you like.

## What’s in the kit

This kit helps you turn a task that already went well with AI into a procedure it can repeat, with you deciding when to give it more autonomy. Here’s what you get:

**The main pieces**

- **[Instructions for AI (in Portuguese)](skill/ensine-uma-vez/SKILL.md)**: guides AI to pull the steps, the checks, and the moment to call you from the approved conversation.
- **[Testing and improvement script (in Portuguese)](skill/ensine-uma-vez/SKILL.md)**: asks for a test with a new case and an incomplete case, fixes the step that failed, and repeats the round.
- **[Rules for giving autonomy (in Portuguese)](skill/ensine-uma-vez/SKILL.md)**: requires approved rounds, a limit, and a way to notify you before proposing that the routine run without your review of every deliverable.

**What's included for practice**

- **[Example conversation (in Portuguese)](exemplos/conversa-aprovada.md)**: shows a complete fictional case: request, first attempt, correction, approved deliverable, and saved rule.
- **[Practice program](exemplos/reuniao.py)**: builds a meeting's action item table and flags a missing owner or a missing valid deadline.
- **[Three fictional meetings](exemplos)**: includes two complete meetings and one with an action item that has no owner, so you can see when the routine calls a person.

## Technical setup

Open this kit’s folder in Claude Code or Codex. Start by asking it to read `skill/ensine-uma-vez/SKILL.md` and `exemplos/conversa-aprovada.md`, then create a procedure for the example. To use it with your own work, point to the conversation and approved deliverable in your own folder. You can use the skill directly from the file or copy it into the agent’s skills folder.

The deterministic trial uses Python 3 and fictional data. Check the output at each level and confirm that the third command returns code 2 and records a local alert without publishing or sending messages.

```sh
python3 exemplos/reuniao.py exemplos/reuniao-nova.json --nivel 4 --saida /tmp/ensine-al4
python3 exemplos/reuniao.py exemplos/reuniao-normal.json --nivel 5 --saida /tmp/ensine-al5
python3 exemplos/reuniao.py exemplos/reuniao-excecao.json --nivel 5 --saida /tmp/ensine-al5
```

The example reproduces the previously defined verification rule. A real task advances to AL5 when new deliverables pass the agreed criteria and exceptions reach the responsible person. Each team defines the number of rounds, the limit, and the authorized destination.

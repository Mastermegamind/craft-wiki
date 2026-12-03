---
title: Contribute to the Craft Apps
description: Set up a project folder and use a coding assistant to get started on your first Craft Apps pull request.
---

You don't need to know how to code to submit fixes, this guide will get you started.

## 1. Set up your coding assistant

Start with one plan. [Claude Pro](https://claude.com/pricing) includes Claude Code, and [ChatGPT Plus](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus) includes Codex. Each costs US$20 per month on monthly billing.

Install the desktop app for the assistant you chose and sign in. [Claude Desktop](https://code.claude.com/docs/en/desktop-quickstart) · [ChatGPT Desktop](https://chatgpt.com/download/)

### Configure your workspace

Create a dedicated folder such as `Projects/Craft` on a drive with room for downloads and builds. Your assistant will use this folder to check out and build the app.

**Claude Code**

- In the upper left, open **Code**, then select **+ New** in the sidebar.
- Below the prompt box, choose a **Local** environment. Select the folder control, then **Open folder…**, and choose your workspace folder. [Claude Code desktop guide](https://code.claude.com/docs/en/desktop-quickstart#start-your-first-session)

**ChatGPT with Codex**

- Select **Codex** in the desktop app. Click **+** beside **Projects**, keep **Local** selected, then click **Next**.
- Name the project, add your workspace folder under **Source folders**, and click **Create project**. [Codex local project guide](https://learn.chatgpt.com/training/codex-lab/index.html?step=project)

## 2. Give your AI a link to this webpage

Ask it to follow the instructions below. Tell it which app you want to help with and share the issue link if you have one. You can also copy and paste the box below.

```text
Help me make my first contribution to the Craft Apps. Use the app and issue I give you. If I haven't chosen an app or issue, help me find one small change to start with.

Find the app and read its repository's README and AGENTS.md, if present. Use its build instructions for my operating system. Take the contribution rules from the current upstream standards below. Read the shared agent rules first, then open the relevant standard as you reach each step.

Craft Apps directory: https://craft.wiki/#apps
GitHub repositories: https://github.com/orgs/storytold/repositories
Shared rules for coding assistants:
https://github.com/storytold/craft-contrib/blob/main/standards/app-agents.md
Claiming issues and taking over existing pull requests:
https://github.com/storytold/craft-contrib/blob/main/standards/claims.md#before-you-start
Writing tests and reporting what ran:
https://github.com/storytold/craft-contrib/blob/main/standards/testing.md
Sources, assets, and fixtures you can use:
https://github.com/storytold/craft-contrib/blob/main/standards/clean-room.md
Opening a pull request (PR) and following up during review:
https://github.com/storytold/craft-contrib/blob/main/standards/pull-requests.md

1. Pick up the work
Check the issue comments, recent commits, and existing PRs for overlap. Follow the claims standard to claim the issue or ask to take over an existing PR. When building on someone else's work, preserve their authorship and give credit as the standard describes. Draft any GitHub comments for me to review before posting.

2. Set up and prepare the PR
Help me set up my fork and local checkout inside this workspace. Show me how to verify that the app builds and what to do first. Before opening the PR, show me the changes, summarize which checks ran and what still needs checking, and draft the description using the PR standard.

3. Follow the checks and review
Once we open the PR, monitor its GitHub checks. If one fails, read the logs, fix failures caused by our change, run the relevant checks locally, and push the fix to the same PR branch. Watch the new run and repeat as needed. If the failure also happens on main, follow the PR standard for reporting it. Tell me when the checks pass or what is blocking them.

Keep checking the PR until it reads Merged or it is closed. If a reviewer asks for a change, help me address it promptly. Make the change, run the relevant tests, and update the same PR. Show me what changed and draft a reply for me to review. If you can't keep watching, tell me what is pending and give me the PR link so I can pick up where we left off.

4. Free up space when I ask
Show me the largest generated build directories, what can be rebuilt, what would need to be downloaded again, and how much space cleanup could recover. Suggest the project's supported cleanup command if it has one. Leave source files, uncommitted work, and project assets alone. Ask me to approve the exact paths before deleting anything.
```

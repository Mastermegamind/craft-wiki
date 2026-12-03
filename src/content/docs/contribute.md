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

## 2. Give your assistant a starting prompt

Pick an app from the [Craft Apps directory](/#apps) and find its [GitHub repository](https://github.com/orgs/storytold/repositories). Copy this prompt into your assistant and fill in the repository link. You can leave the issue blank and ask for help choosing one.

```text
I'm new to contributing to the Craft Apps.
App repository: [GitHub URL]
Issue: [issue URL, or help me find a small first issue]

Read the repository's README and AGENTS.md, if present. Use the app's build instructions for my operating system and these shared standards:
https://github.com/storytold/craft-contrib/blob/main/standards/claims.md
https://github.com/storytold/craft-contrib/blob/main/standards/pull-requests.md

Check the issue comments, recent commits, and existing pull requests for overlapping work. If there is already an open PR, explain whether offering to take it over makes sense. Walk me through setting up my fork and local checkout inside this workspace, then tell me how to verify the app builds and what to do first. Draft any GitHub comment for me to review before posting.

After we open the PR, monitor its GitHub checks until they finish. If a check fails, read the logs and determine whether our change caused it. Fix failures we caused, run the relevant checks locally, and push the fix to the same PR branch. Keep watching the new run and repeat as needed. If the failure also happens on the main branch, follow the pull request standard for reporting it. Tell me when the checks pass or what is blocking them.
```

If you want to continue someone else's open pull request (PR), ask the author on the PR or linked issue first. If they haven't replied after 24 hours, announce the takeover on the issue. If you build on their work, preserve their commits' authorship and give them co-author credit. See [Taking over in the claims standard](https://github.com/storytold/craft-contrib/blob/main/standards/claims.md#before-you-start).

Before opening a PR, review the changes and have your assistant summarize what you verified and what still needs checking. Use the [pull request standard](https://github.com/storytold/craft-contrib/blob/main/standards/pull-requests.md#description) to write the description.

### Follow your pull request through review

Keep checking the PR on GitHub until its status reads **Merged** or it is closed. If a reviewer asks for a change, give your assistant the review comment and ask it to make the change, run the relevant tests, and update the same PR. Review what changed and reply promptly so the reviewer knows it's ready for another look.

## 3. Free up space after old builds

Build outputs can take up a lot of disk space. Use this prompt when you need to reclaim space.

```text
Check how much space generated build output takes up in this workspace. Show me the largest directories and tell me what can be rebuilt, what would need to be downloaded again, and how much space cleanup could recover. Suggest the project's supported cleanup command if it has one. Leave source files, uncommitted work, and project assets alone. Ask me to approve the exact paths before deleting anything.
```

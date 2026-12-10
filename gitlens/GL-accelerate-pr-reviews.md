---
title: Accelerate PR Reviews with GitLens
description: "Find the pull requests that need you in GitLens Launchpad, then open each in a worktree or branch to review it without leaving VS Code."
post_date: "2025-05-30 15:46:16"
post_excerpt: "Find the pull requests that need you in GitLens Launchpad, then open each in a worktree or branch to review it without leaving VS Code."
product: GitLens
feature: Workflows
content_type: how-to
audience: developer
plan_required: [Pro]
os_support: [Windows, macOS, Linux]
git_hosts: [github, github-enterprise, gitlab, gitlab-self-managed, bitbucket, bitbucket-data-center, azure-devops, azure-devops-server]
integrations: [github, github-enterprise, gitlab, gitlab-self-managed, bitbucket, bitbucket-data-center, azure-devops, azure-devops-server]
hosted_variant: both
status: GA
last_verified: 2026-09
llms_include: true
tags: [pull-requests, code-review, launchpad, start-review, worktrees]
taxonomy:
  category: gitlens
last_updated: 2026-09
custom_fields:
    nav_category: "gl-workflows"
    nav_label: "Accelerate PR Reviews"
    nav_order: 50
    nav_parent: "gl-workflows"
    page_type: "content"
    card_icon: "git-pull-request"
    card_color: "green"
    card_description: "Explore how GitLens helps streamline pull request reviews using Launchpad and Worktrees"
    entry_title: "Accelerate PR Reviews"
    entry_desc: "Explore how GitLens helps streamline pull request reviews using Launchpad and Worktrees"
    entry_order: 40
    rank_math_description: "Find the pull requests that need you in GitLens Launchpad, then open each in a worktree or branch to review it without leaving VS Code."
---

<kbd>Last updated: September 2026</kbd>

<figure class='embed-container embed-container--16-9'>
  <iframe width='560' height='315' src='https://www.youtube.com/embed/FJ_IdTcqBi0?si=PFT5wDTiGs87Eu0-' frameborder='0' allowfullscreen title="Accelerate PR Reviews with GitLens"></iframe>
</figure>

&nbsp;

GitLens brings pull request (PR) reviews into Visual Studio Code, so you spend less time switching browser tabs, checking email notifications, and managing local branches.

With **Launchpad** and **Worktrees**, you can:

- View all relevant PRs grouped by actionable categories.
- Avoid context switching with an integrated experience.
- Work across multiple branches using separate working directories.

## Launchpad <span style="color: #888;">`PRO`</span>

To use Launchpad:

1. Connect a [supported integration](https://gitkraken.dev/settings/integrations?source=help_center&product=gitlens): GitHub, GitHub Enterprise, GitLab, GitLab Self-Hosted, Azure DevOps, Azure DevOps Server, Bitbucket, or Bitbucket Data Center.
2. Open the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`).
3. Run: `GitLens: Open Launchpad`.

Launchpad displays grouped pull requests:

- On your current branch
- Assigned to you for review
- Waiting for follow-up
- Blocked or in draft

To find a pull request that isn't in these groups, select **Search for Pull Request...** and enter a search term. Launchpad searches every connected integration. For Azure DevOps, Azure DevOps Server, and Bitbucket Data Center, the term matches pull request titles and descriptions. Bitbucket Data Center searches only the repositories of the remotes in your open workspace. You can also paste a pull request's URL to open that pull request directly, including URLs from Azure DevOps, Azure DevOps Server, Bitbucket, and Bitbucket Data Center.

To start reviewing:

- Select a PR.
- Choose **Open in Worktree** or **Switch to Branch or Worktree**.

[Open the Launchpad in GitLens](vscode://eamodio.gitlens/link/command/launchpad)

> **Warning:** This feature is available with a GitLens Pro subscription or higher.


## Start Review `PRO`

The **Start Review** command provides a quick-pick wizard for jumping into a pull request review. It walks you through selecting an integration, picking a PR, and choosing how to check it out (as a branch or in a new worktree). You can also optionally open an AI chat with a review prompt to assist your review.

To use Start Review:

1. Open the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`).
2. Run: `GitLens: Start Review`.
3. Select your integration and pull request.
4. When AI features are enabled, choose how to continue: **Open in an agent**, **Continue manually**, or **Open in Kepler** when [Kepler](/gitlens/gl-agents/#start-tasks-and-reviews-in-kepler) supports the pull request's provider. To skip this step next time, select **Always use this choice** before you choose. GitLens saves your choice to the `gitlens.ai.openInAgent` setting.
5. Unless you opened the pull request in Kepler, choose your checkout method.

If GitLens can't find a local copy of the pull request's repository, it asks how to find it. Select **Clone Repository...** to clone it into a folder you choose, or **Choose a Local Folder...** to point GitLens at an existing clone. If the folder you choose doesn't look like a clone of that repository, GitLens asks you to confirm before using it.

> **Warning:** This feature is available with a GitLens Pro subscription or higher.

## Worktrees

Worktrees let you check out multiple branches simultaneously in separate working directories. This means you don’t need to commit or stash in-progress changes before switching to another branch—perfect for reviewing pull requests without disrupting your workflow.

After opening a worktree, use the Pull Request sidebar to:

- Review all commits in the PR
- Explore changed files
- View diffs and inspect updates line by line

[Open the Worktree View in GitLens](vscode://eamodio.gitlens/link/command/worktrees)

> **Warning:** The Community plan supports only public and local repositories.

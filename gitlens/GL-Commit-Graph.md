---
title: GitLens Commit Graph
description: Visualize your repository history, branches, and collaborators with the GitLens Commit Graph in VS Code.
post_date: "2025-05-30 15:46:16"
post_excerpt: "Visualize your repository history, branches, and collaborators with the GitLens Commit Graph in VS Code."
product: GitLens
feature: Commit Graph
content_type: how-to
audience: developer
plan_required: [Community]
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: [claude-code, codex, copilot-cli, opencode]
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [commit-graph, history, branches, worktrees, commit-search, auto-rebase, minimap]
taxonomy:
    category: gitlens
last_updated: 2026-12

custom_fields:
    nav_category: "gl-popular-features"
    nav_label: "Commit Graph"
    nav_order: 10
    nav_parent: "gl-popular-features"
    page_type: "content"
    card_icon: "git-commit"
    card_color: "amber"
    card_description: "Visualize your repository history, branches, and collaborators with the GitLens Commit Graph in VS Code"
    home_group: "features"
    home_order: 10
    rank_math_description: "Visualize your repository history, branches, and collaborators with the GitLens Commit Graph in VS Code."
---

<kbd>Last updated: December 2026</kbd>

## Commit Graph

Start your work in GitLens from the Commit Graph. It shows repository history, branches, collaborators, worktrees, Working Changes, pull requests, and supported agent activity together, so you can see what is happening and move changes toward merge from one place. The graph stays responsive on large repositories.

The Commit Graph is included in **GitLens Community** and available to everyone on public and local repositories &mdash; no account required. A GitLens Pro subscription or trial is required only for private repositories.

<figure>
  <img src="/wp-content/uploads/gl-commit-graph-01-v4@2x.png" class="help-center-img img-bordered" alt="Commit Graph in GitLens showing branches and commits" />
  <figcaption style="text-align: center; color: #888">Commit Graph overview in GitLens</figcaption>
</figure>

---

### Open the Commit Graph

The Commit Graph is the leading view in the GitLens sidebar. Click the GitLens icon in the Activity Bar to open it directly.

You can also open it from the Command Palette:
1. Open the Command Palette (<kbd>Ctrl/⌘ + Shift + P</kbd>).
2. Type **Show Commit Graph** and select it.

The Commit Graph opens in a new tab, where you can scroll through history and resize column widths.

<figure>
  <img src="/wp-content/uploads/show-commit-graph.gif" class="help-center-img img-bordered" alt="GIF showing how to open the Commit Graph from the Command Palette" />
  <figcaption style="text-align: center; color: #888">Opening the Commit Graph from the Command Palette</figcaption>
</figure>

If no repository is open, the Commit Graph shows **No repository open** with two groups of ways to get going:

- **Get started**: **Open a Folder**, **Clone a Repository**, or **Start a New Project**. In VS Code for the Web, this group offers **Open a Remote Repository** instead.
- **Start from your work**: **Start Work on an Issue** picks an issue from your connected integrations and creates a branch for it, and **Start Review on a PR** checks out a pull request for review. This group is not available in VS Code for the Web.

<figure>
  <img src="/wp-content/uploads/gl-graph-no-repo-empty-state-01-v3@2x.png" class="help-center-img img-bordered" alt="The Commit Graph with no repository open: the GitLens logo, No repository open, and two groups of start actions — Get started (Open a Folder, Clone a Repository, Start a New Project) and Start from your work (Start Work on an Issue, Start Review on a PR)." />
  <figcaption style="text-align: center; color: #888">The Commit Graph when no repository is open</figcaption>
</figure>

With no repository open, Start Work lists issues from all of your connected integrations. If GitLens cannot find the repository of the issue you pick, it asks how to find it: select **Clone Repository...** or **Choose a Local Folder...**, then continue to create the branch. Start Review offers the same two options when it cannot find a local copy of the pull request's repository.

---

### Repository Information

At the top of the Commit Graph, you'll see:

- **Repository** — the hosting provider's icon, or a repository icon when GitLens does not recognize the host or the repository has no remote. Hover it for a card with the repository name, **Open on &lt;provider&gt;**, and, for a provider GitLens has an integration for, whether GitLens is connected to it, with **Connect to &lt;provider&gt;** when it is not. With more than one repository open, the card also offers **Switch Repository...**. The editor tab is titled *Commit Graph: &lt;repository&gt;*. If GitLens does not recognize the host of the repository's main remote (its default remote, or `origin`), or of any remote when none is recognized, and you have not marked that host as having no web interface, the icon is marked and its card reads *&lt;remote&gt; · &lt;domain&gt; · Not set up*, with **Set Up Remote...** and **No Web Interface** (see [Set Up an Unrecognized Remote Host](/gitlens/gl-integrations/#set-up-an-unrecognized-remote-host)).
- **Checked-out branch** — click it to focus the graph on the branch, and click it again to unfocus (except on a detached HEAD). Hover it for the branch menu: **Switch Branch...** (**Switch Branch in Worktree...** while the graph is scoped to a worktree), **Focus on Current Branch** (**Unfocus Current Branch** while focused, and not shown on a detached HEAD), **Focus on a Branch...**, and, while the graph is scoped to a worktree, **Unscope Worktree**. When you have working changes, a count beside the branch jumps to the Working Changes row (**Jump to WIP**).
- **Git action** — one button for the next Git step the branch needs, with a menu that repeats that step and holds the branch's other actions
- **Launchpad** — the rocket button opens a menu with a **Needs you** summary of your pull requests from your connected integrations, **Open Launchpad**, and a **Start** group: **Start Work on an Issue…**, **Start Review on a PR…**, **Create Branch…**, **Create Worktree…**, and **Apply / Pop Stash…**
- **Notifications** — when you're signed in, a bell shows how many unread messages from GitKraken you have. Select it to see the newest notifications, select **Mark as Read** or **Mark All as Read**, or select **View All Notifications** to open the Notifications inbox in [GitLens Settings](/gitlens/gitlens-settings/)
- **Account** — the account button opens a popover with your plan, **Send Feedback**, and, when you're signed in, **Synchronize Status**, **Account Settings**, and **Sign Out**, plus sections for AI, your agents (once AI is set up), and your connected integrations

The Git action button shows the step that fits the branch's state:

- The resolve or continue action while a rebase, merge, cherry-pick, or revert is paused, or while files have conflicts
- **Pull** when the branch is behind its upstream, unless it is also ahead and its work has landed
- **Push** when the branch is ahead, except while its pull request is in a merge queue or after its work has landed
- **Publish Branch** when the branch has no upstream and its work has not landed
- **Fetch** otherwise

A repository with no remotes has nothing to fetch, so **Fetch** is not shown. Instead, the button offers **Publish Repository** (see [Next steps](#next-steps)). While the header has room, a **Fetch** button stays beside the Git action button. Hover **Fetch** to see when you last fetched. A diverged branch also keeps **Force Push** there, unless its pull request is in a merge queue or its work has landed.

Select the arrow beside the button to open the Git action menu. The menu holds:

- The branch's status
- The button's own step and the other actions, such as **Push N commits**, **Fetch** with the last fetched time, and **Stash Changes...** when you have working changes and no conflicts or paused operation
- The **Auto-fetch** checkbox, when the repository has a remote
- **Jump to** links for the upstream, the oldest incoming commit (when the branch is behind), the oldest outgoing commit (when it is ahead), and HEAD

You can enable automatic fetching with the **Auto-fetch** checkbox in the Git action menu or the `gitlens.graph.autoFetch.enabled` setting. When it is on, GitLens periodically runs `git fetch` for the repository shown in the Commit Graph while the graph is visible and the VS Code window is focused, so the graph stays up to date without manual refreshes. If VS Code's own Git auto-fetch (`git.autofetch`) is on, the menu reads **Auto-fetch handled by VS Code Git** instead of showing the checkbox.

<figure>
  <img src="/wp-content/uploads/gl-graph-info-01-v4@2x.png" srcset="/wp-content/uploads/gl-graph-info-01-v4@2x.png" class="help-center-img img-bordered" alt="The top of the Commit Graph in the editor area, tab &quot;Commit Graph: Playground2026&quot;: the header shows the GitHub icon and the main branch, a green Push 2 button with its menu open listing &quot;main is 2 commits ahead of origin/main on GitHub&quot;, Push 2 commits, Fetch (Last fetched last week), the Auto-fetch checkbox and Jump to Upstream, Oldest Outgoing and HEAD." />
  <figcaption style="text-align: center; color: #888">The Commit Graph header with the Git action menu open</figcaption>
</figure>

<figure>
  <img src="/wp-content/uploads/gl-graph-notifications-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph header's notifications bell with an unread badge of 4, its Notifications popover open below it: Mark All as Read at the top, four unread notifications tagged Help, Offer, Security and System, each with Mark as Read (two also with Claim Offer and View Status), and View All Notifications at the bottom." />
  <figcaption style="text-align: center; color: #888">GitKraken notifications in the Commit Graph header</figcaption>
</figure>

---

### Availability

- The Commit Graph is included in **GitLens Community** and available to all users on **public** and **local** repositories, with no account required.
- A **GitLens Pro subscription or trial** is required only for use with **private repositories**.
- If you are not signed in, the first time you open the Commit Graph on a privately hosted repository a 3-day preview starts automatically. While it runs, a banner above the graph shows how much time is left (for example, *Previewing the Commit Graph on privately hosted repos — 3 days left.*) with a **Sign In** link. The 3 days run continuously from the first open.
- When the preview ends, the Commit Graph shows **Commit Graph Preview Ended** for privately hosted repositories. Sign in or start a free Pro trial to keep using it there. If your workspace also has public or local repositories, select **Switch Repos** to keep working in one of them.
- The preview applies only while you're signed out. If you're signed in without a Pro trial or paid plan, private repositories show the upgrade prompt instead.

<figure>
  <img src="/wp-content/uploads/gl-graph-preview-banner-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph with the preview banner above the graph reading &quot;Previewing the Commit Graph on privately hosted repos — 3 days left. Public and local repos stay free.&quot; and a Sign In link at its right." />
  <figcaption style="text-align: center; color: #888">The Commit Graph preview banner on a privately hosted repository</figcaption>
</figure>

---

### Feedback

You can send feedback to the GitKraken team without leaving the Commit Graph. Select the **Send Feedback...** (feedback) icon in the title bar of the Commit Graph editor tab or view, or select **Send Feedback** in the account popover. In the **Send Feedback** dialog, choose **General**, **Bug**, or **Feature**, enter your message, and select **Send Feedback**.

When you send a bug report, GitLens also opens a GitHub issue prefilled with your message so you can add more details. After you send a feature request, you can select **File on GitHub** to file it as a GitHub issue as well.

<figure>
  <img src="/wp-content/uploads/gl-graph-send-feedback-dialog-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph's Send Feedback dialog with its General, Bug and Feature choices, an empty Message box, links to the Help Center, Discussions and Issues, and the Cancel and Send Feedback buttons." />
  <figcaption style="text-align: center; color: #888">The Send Feedback dialog</figcaption>
</figure>

You can also share ideas in the [GitLens Commit Graph discussion on GitHub](https://github.com/gitkraken/vscode-gitlens/discussions/2158).

---

### Graph Sidebar

The Commit Graph includes an expandable sidebar panel that lists your repository refs. The sidebar lists branches, remotes, stashes, tags, and worktrees in both list and tree views. Click the sidebar toggle to expand or collapse it, or use the `gitlens.graph.sidebar.pinned` setting to keep it pinned open.

The sidebar contains several panels, including:

- **Overview**: Displays branch cards with Working Changes stats and upstream tracking information.
- **Agents**: Lists agent sessions so you can monitor and manage them. Branches with running agent sessions display status pills directly in the graph, so you can track agent activity. Select **Show Agent Kanban** in the sidebar to see sessions as a Kanban board.
- **Worktrees**: Lists your worktrees. Hover a worktree and select **Scope to Worktree** to work in it from the graph (see [Scope to a Worktree](#scope-to-a-worktree)).
- **Pull Requests**: Lists the repository's pull requests. If the repository has no remotes yet, the panel explains that publishing comes first and offers a **Publish Repository…** button, which opens the same Publish step as **Publish Repository** in [Next steps](#next-steps).

Select **Show Past Sessions** in the **Agents** panel to include sessions that have ended. You can resume a past Claude Code, Codex, OpenCode, or GitHub Copilot CLI session with **Resume in Terminal**, or with **Resume in &lt;agent&gt; Extension** when the agent's VS Code extension can open it. Select **Archive Session** to remove a past session from the list. The `gitlens.agents.resumeTarget` setting controls where a session resumes when both are possible: GitLens asks the first time by default, `terminal` always resumes in a new integrated terminal, and `extension` uses the agent's extension when it can.

<figure>
  <img src="/wp-content/uploads/gl-graph-sidebar-01-v3@2x.png" class="help-center-img img-bordered" alt="The Commit Graph with its sidebar panel expanded on the Branches section, listing the repository's branches beside the graph; the rail also offers remotes, stashes, tags and worktrees" />
  <figcaption style="text-align: center; color: #888">The Commit Graph sidebar with branches, remotes, and worktrees</figcaption>
</figure>

<figure>
  <img src="/wp-content/uploads/gl-graph-prs-panel-publish-01-v3@2x.png" class="help-center-img img-bordered" alt="The Commit Graph sidebar's Pull Requests panel for a repository with no remotes, with the sidebar rail at its left and Pull Requests selected: &quot;Publish this repository to GitHub, GitLab, Azure DevOps, or Bitbucket to see and act on its pull requests here.&quot; above a Publish Repository… button." />
  <figcaption style="text-align: center; color: #888">The Pull Requests panel in a repository with no remotes</figcaption>
</figure>

#### Detail Sheets

Clicking a branch, pull request, comparison, or agent session opens a slide-out detail sheet:

- **Branch sheet**: Shows branch details, tracking status, and recent commits. When the branch's work has landed in its merge target, the merge target card shows how sure GitLens is and offers **Delete Branch** (or **Delete Worktree**):
  - **Merged** and **Safe to delete**: the branch's commits are in the target, or its pull request merged.
  - **Likely Merged** and **Squashed or rebased**: the target has the same changes as different commits.
  - **Merged Locally** and **Not yet pushed to the remote**: the work is only in your local copy of the target. The card also offers **Push** for that local branch, for example **Push main**.
  - If the branch's work has not landed but its pull request merged into a branch other than its merge target, the card notes *Pull request #&lt;number&gt; was merged into &lt;base&gt;*.
- **Pull request sheet**: Displays PR description, reviewers, status checks, and stacked PR information when applicable. For a pull request in a GitHub merge queue, it shows the pull request's place in the queue (see [Pull Request Information](#pull-request-information)). For a merged pull request, when the work of its local branch has landed, the sheet offers **Delete Branch** (or **Delete Worktree** when the branch is in its own worktree). The summary sheet of a whole stack does not offer it.
- **Compare sheet**: Shows file-level comparison between branches or commits, with a pinned mode to keep the comparison visible while navigating.
- **Rebase summary sheet**: Appears after a rebase operation, summarizing what changed.
- **WIP conflict sheet**: Surfaces during conflict resolution to help resolve working changes.
- **Agent session sheet**: Opens when you click an agent session card or row. Shows the session's status, the files the agent read or edited, its first and last prompts, and other worktrees it also worked in. Use the previous and next buttons to move between sessions, and select **Resume** or **Archive** for a session that has ended.

#### Visualizations and Repository Health

Select **Show Visualizations & Health** in the sidebar to replace the graph with a visualization of your repository: **Visual History**, **Files Treemap**, **Commits Treemap**, **Agent Activity Treemap**, or **Repository Health**. You can also run **GitLens: Show Repository Health** from the Command Palette to open the Commit Graph on the Repository Health view.

**Repository Health** checks whether Git can run faster in the current repository. It suggests optimizations (**Untracked cache**, **File system monitor**, **Large-repository index**, **Sparse index**, and **Scheduled maintenance**) that you can enable, disable, or undo one at a time, and it offers **Run Maintenance Now**. When GitLens notices slow Git operations or a very large repository, a banner links to **Show Repository Health**. Nothing changes until you apply an optimization.

If the repository has a remote whose host GitLens does not recognize, and you have not marked that host as having no web interface, Repository Health also shows a **Setup** group. It lists each such remote as **Not set up**, with **Set Up Remote...**. Until a remote is set up, its commit and file links, avatars, and pull requests stay off. The **Welcome to the Commit Graph** screen offers the step for the repository's main remote, or for the first unrecognized remote when no remote is recognized, as **Set up &lt;domain&gt; (&lt;remote&gt;)**.

While VS Code is open, GitLens also runs safe, repository-local Git maintenance in the background: loose-object packing, incremental repack, and the commit-graph cache. It never applies the optimizations listed above automatically. To turn off the background maintenance, disable the `gitlens.gitOptimizations.enabled` setting; Repository Health requires this setting.

---

### Worktree Overview

See branch state, uncommitted changes, and unpushed commits across your worktrees. Each worktree has a pill above the graph; select it to jump to that worktree's Working Changes row.

Each pill shows the branch name, a dirty indicator when there are uncommitted changes, and an unpushed arrow when commits have not been pushed. Hover a pill to see its ahead and behind counts and changed files. The `gitlens.graph.overviewBar.visibility` setting controls when the overview bar is shown: `always`, `worktrees` (when the repository has more than one worktree), `dirtyWorktrees` (the default, when another worktree has working changes or unpushed commits), or `never`.

<figure>
  <img src="/wp-content/uploads/gl-graph-wip-bar-01-v4@2x.png" class="help-center-img img-bordered" alt="The overview bar above the Commit Graph, ringed, with one pill per worktree: main with its upstream legs, and the feature/api-hardening and docs/contributing-refresh worktree pills each showing a dirty dot and an unpushed arrow" />
  <figcaption style="text-align: center; color: #888">Worktree pills above the graph</figcaption>
</figure>

#### Working Changes Rows

Each worktree's uncommitted work appears on a **Working Changes** row, which shows the worktree's branch as an inline pill. Working Changes rows of other worktrees carry a worktree row marker; hover it to see the worktree's name. When a rebase, merge, cherry-pick, or revert is paused in a worktree, its row shows a status pill such as **Rebase Paused** or **Resolve conflicts to continue rebasing**.

To run a VS Code task in a worktree, select the **Run Default Task** (play) button on its Working Changes row. The first time, GitLens asks you to choose the default task. <kbd>Alt/⌥</kbd> + click the button to choose a different task to run. While the task runs, the button reads **Running: &lt;task&gt;**, and clicking it shows the running task.

<figure>
  <img src="/wp-content/uploads/gl-graph-wip-run-default-task-01-v2@2x.png" class="help-center-img img-bordered" alt="The selected Working Changes row in the Commit Graph with its row actions showing; the ringed play button's tooltip reads Run Default Task, with Alt-click offering Choose Task to Run." />
  <figcaption style="text-align: center; color: #888">Running the default task on a Working Changes row</figcaption>
</figure>

You can also right-click a worktree's Working Changes row and select **Run Task on Worktree...** to pick any task. The picker lists recent and workspace tasks first, with **All Tasks...** for the rest. Select a task's checkmark to set it as the default task, or select it again to unset it.

<figure>
  <img src="/wp-content/uploads/gl-worktree-run-task-picker-01-v2@2x.png" class="help-center-img img-bordered" alt="The Run Task on Worktree quick pick for the api-hardening worktree listing the workspace tasks Run unit tests, Lint and Start dev server above All Tasks; the focused row's ringed checkmark sets that task as the default." />
  <figcaption style="text-align: center; color: #888">Choosing a task and setting the default</figcaption>
</figure>

#### Scope to a Worktree

Scope the graph to another worktree to work in it without leaving the Commit Graph. While the graph is scoped, it acts as if you had opened that worktree: you see its branch and its changes, and anything you commit, push, or pull happens there. To scope the graph, do one of the following:

- In the sidebar **Worktrees** panel, hover a worktree and select **Scope to Worktree**. <kbd>Alt/⌥</kbd> + click the action to focus on the worktree's branch instead.
- Right-click a worktree's Working Changes row and select **Scope to Worktree**.
- Double-click another worktree's Working Changes row or its pill in the overview bar.

<figure>
  <img src="/wp-content/uploads/gl-graph-worktree-scope-action-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph side bar on its Worktrees panel, listing main, feature/api-hardening and docs/contributing-refresh; the hovered feature/api-hardening row shows its inline actions with Scope to Worktree ringed." />
  <figcaption style="text-align: center; color: #888">Scope to Worktree in the sidebar Worktrees panel</figcaption>
</figure>

GitLens marks the scope in yellow on the header's branch pill, which names the worktree's branch, and on the worktree's row in the sidebar. To return to your active worktree, select **Unscope Worktree** on the branch pill or on the worktree's sidebar row.

<figure>
  <img src="/wp-content/uploads/gl-graph-worktree-scoped-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph scoped to the feature/api-hardening worktree: the titlebar carries the scoped tint, the branch pill names the worktree's branch and the ringed Unscope Worktree control beside it returns the graph to the main worktree." />
  <figcaption style="text-align: center; color: #888">The Commit Graph scoped to a worktree</figcaption>
</figure>

Two settings control scoping. You can open them from **Worktree Scope Settings...** in the filter dropdown (see [Filter Options](#filter-options)):

- `gitlens.graph.scopeBehavior`: `scopeAndFocus` (default) also focuses the worktree's branch, narrowing the visible rows. `scope` keeps every commit visible.
- `gitlens.graph.doubleClickWorktreeAction`: `scope` (default) scopes the graph when you double-click a worktree's Working Changes row, overview bar pill, or sidebar row. `focus` toggles the branch focus instead.

#### Follow the Active Terminal

When the Commit Graph is visible, it follows your active terminal. Switching to a terminal, or to a Claude Code conversation tab, selects the Working Changes row of the repository or worktree that the terminal is in. If an agent session runs in the terminal, the graph follows the session's worktree. The graph does not open itself to follow a terminal.

- To turn following off, select **Stop Following Active Terminal** in the **More Actions…** (⋯) menu of the Commit Graph editor tab or view. Select **Follow Active Terminal** to turn it back on. Both commands change the `gitlens.graph.followTerminal.enabled` setting, which is on by default.
- By default, the graph ignores terminals in other repositories. Enable `gitlens.graph.followTerminal.allowRepositorySwitching` to let the graph switch to another repository.

<figure>
  <img src="/wp-content/uploads/gl-graph-follow-terminal-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph following the active terminal: with the api-hardening terminal focused in the panel below, the graph has selected that worktree's Working Changes row." />
  <figcaption style="text-align: center; color: #888">The Commit Graph following the active terminal</figcaption>
</figure>

#### Ref Find

Press <kbd>/</kbd> to open the **Find a branch, tag, or worktree** box, a typeahead search that jumps to any branch, tag, or Working Changes row in the graph. The `gitlens.graph.refFindAutoHide` setting controls whether the box closes when it loses focus.

---

### Details Panel

The Commit Graph includes an embedded details panel that shows information about the selected commit or your current working changes.

When you select a commit, the details panel displays the commit message, author, changed files, and diff. When viewing working changes, it shows your uncommitted modifications. The panel can be positioned to the right or bottom of the graph: choose **Auto**, **Right**, or **Bottom** under **Details placement** in the [Layout menu](#layout-options), or use the `gitlens.graph.details.location` setting. **Auto** (`auto`) picks right or bottom placement to fit the shape of the Commit Graph. When the details panel is docked at the bottom, the `gitlens.graph.details.maximizeOnMode` setting maximizes it when you enter compose, review, or resolve mode, and restores it when you leave.

When a recognized AI agent authored, committed, or co-authored a commit, the commit's details show a chip with the agent's icon and name ahead of the autolinks, with **+N** when more than one agent took part. Hover the chip to see each agent's role, such as *Co-authored with Claude*. The author's hover also has an **AI assistance** section that lists each agent and says whether GitLens found it in the commit's author and committer or in its `Co-authored-by` trailers. The chip does not appear for Working Changes or stashes. The `gitlens.graph.showAgentAttribution` setting does not hide it.

The details panel supports multiple modes:

- **Compare mode**: Opens comparisons directly within the graph, showing Ahead, Behind, and All views between branches or commits.
- **Compose mode**: Lets you write commit messages and select files to commit without leaving the graph. You can also access Compose from the graph context menu.
- **Recompose**: Helps clean up existing branch history by reorganizing selected commits into a clearer, more intentional sequence. GitKraken AI can propose the new structure and commit messages for you to review and refine before applying the result. Available from the graph context menu, Recompose can operate on an entire branch, from a specific commit, or on selected commits.
- **Review mode**: Lets you work through the changes in Working Changes, a commit, or a range of commits file by file. Mark each file as viewed with its checkbox, set files aside with **Exclude from Review**, and follow your progress until the review is complete. With GitKraken AI, **Review Diff** adds findings tagged by severity that you can dismiss, comment on, or hand to a coding agent with **Address Findings with Agent**. Reading and checking off files works without AI. See [Review Changes in the Commit Graph](/gitlens/gl-review-changes/).

<figure>
  <img src="/wp-content/uploads/gl-graph-details-panel-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph with the embedded details panel on the right, showing commit message, author, and changed files for the selected commit" />
  <figcaption style="text-align: center; color: #888">Embedded details panel showing commit information</figcaption>
</figure>

#### Next Steps

When you select a Working Changes row that has no uncommitted changes, the details panel suggests **Next steps** for the branch. Depending on the branch, the list offers actions such as publishing the branch, pulling or pushing commits, creating or viewing its pull request, and reviewing or recomposing its changes. If the branch has diverged from its upstream, the list starts with a **Diverged from &lt;remote&gt; — N behind, M ahead** step. Select **Pull** to bring in the remote commits, or select **Force Push** beside it to overwrite the remote branch with your local commits.

<figure>
  <img src="/wp-content/uploads/gl-graph-next-steps-diverged-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph details panel for a clean Working Changes row on fix/settlement-retry, whose Next steps list opens with the ringed &quot;Diverged from origin — 1 behind, 1 ahead&quot; step offering Pull and, as its alternate, Force Push." />
  <figcaption style="text-align: center; color: #888">The diverged-branch step in Next steps</figcaption>
</figure>

When the branch's work has landed in its merge target, cleaning it up becomes the next step. The step says how the work landed:

- **Branch Merged into &lt;target&gt;**, or **Branch Merged into &lt;target&gt; via Pull Request #&lt;number&gt;** when its pull request was merged, with **Delete Branch** (**Delete Worktree** for a branch in its own worktree).
- **Branch Likely Merged into &lt;target&gt;** when the target has the same changes as different commits, for example after a squash or rebase merge. **Delete Branch** is offered, but GitLens does not mark the branch safe to delete, so check its changes first. If you delete it from this step and Git reports the branch as not fully merged, the confirmation says where its changes are, for example *Its changes are in 'origin/main' (likely squash or rebase merged)*.
- **Branch Merged Locally into &lt;target&gt;** (or **Branch Likely Merged Locally into &lt;target&gt;**) when the work is only in your local copy of the target, which has not been pushed. The step offers **Push** for your local target branch first, for example **Push main**, with **Delete Branch** (or **Delete Worktree**) as the alternate action.

The publish, push, rebase, and recompose steps for the branch no longer appear, and **Review Changes** stays beside the cleanup step. If the branch is behind its upstream and has no commits to push, a **Pull N commits from &lt;remote&gt;** step with **Pull** comes first, so you can bring in follow-up work before you clean up. If you delete the branch you have checked out, GitLens first switches you to another branch, usually its merge target.

<figure>
  <img src="/wp-content/uploads/gl-graph-next-steps-merged-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph details panel for a clean Working Changes row on feature/settlement-export, whose Next steps list opens with the ringed &quot;Branch Merged into origin/main&quot; step and its Delete Branch button, followed only by Review Changes." />
  <figcaption style="text-align: center; color: #888">Next steps for a branch whose work has landed</figcaption>
</figure>

Other branch states change the list too:

- If the branch's remote branch was deleted, for example after its pull request merged, the list starts with **&lt;branch&gt; is missing from the remote** and offers **Delete Local Branch** (**Delete Worktree** for a branch in its own worktree), with **Publish** as the alternate action.
- If you added commits after the branch's pull request merged, the pull request step reads **Create a Pull Request for N New Commits**. If the remote branch was also deleted, those commits exist only on your machine, so the list starts with **Publish N New Commits** instead and offers no delete step.
- While the branch's pull request is in a GitHub merge queue, the list holds back push, force push, rebase, merge, and recompose steps and shows *This pull request is in the merge queue, so changes to its branch aren't suggested until it merges or leaves the queue.* (see [Pull Request Information](#pull-request-information)).

If the repository has no remotes yet, the list instead offers **Create a remote repository and publish &lt;branch&gt; to it** with a **Publish Repository** button, and **Add a remote, then publish &lt;branch&gt; to it** with an **Add Remote** button. Both open the Git Command Palette's **Publish** step with your choice already selected (see [Git Command Palette](/gitlens/gl-features-git-commands-and-rebase/#git-command-palette)). **Publish Repository…** creates the repository on a hosting provider, adds it as a remote, and pushes the current branch. **Add Remote…** adds a remote you enter, which suits a host VS Code cannot publish to, and then continues to **Confirm Publish** for the branch. In a repository with no remotes, **Publish Repository** also replaces **Publish Branch** in the Commit Graph header and in a branch's context menu, and **Fetch** is hidden. In a branch's details, **Publish Repository** appears only for the current branch, and in the Working Changes header only for the current worktree.

<figure>
  <img src="/wp-content/uploads/gl-graph-publish-repository-01-v4@2x.png" class="help-center-img img-bordered" alt="The Commit Graph for a repository with no remotes: the header shows Publish Repository with no Fetch button, and the Working Changes details list the Next steps &quot;Create a remote repository and publish main to it&quot; with Publish Repository and &quot;Add a remote, then publish main to it&quot; with Add Remote." />
  <figcaption style="text-align: center; color: #888">Next steps for a repository with no remotes</figcaption>
</figure>

#### Multi-file Selection

File lists in the details panel (Working Changes, commit details, compare, compose, and review panels) support multi-file selection using <kbd>Shift</kbd> + click and <kbd>Ctrl/⌘</kbd> + click. With multiple files selected, you can perform batch operations including stage, unstage, discard changes, and stash. Individual files also show inline action buttons for single-file operations.

To ignore an untracked file, right-click it in the Working Changes file list and select **Add to .gitignore**. With several files selected, the action applies to the untracked ones. GitLens adds each file as a pattern anchored to the repository root, such as `/local-config.json`, to the `.gitignore` file at the root of the repository. If the file does not exist, GitLens creates it, and then opens it so you can see what was added.

<figure>
  <img src="/wp-content/uploads/gl-wip-add-to-gitignore-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph details panel listing the Working Changes files, with the context menu open on the untracked local-config.json and its ringed Add to .gitignore action beneath the stage and discard actions." />
  <figcaption style="text-align: center; color: #888">Adding an untracked file to .gitignore</figcaption>
</figure>

#### Co-authors

When composing a commit in the graph, use the **Add Co-authors** button to append `Co-authored-by` trailers to your commit message.

#### Navigation and Keyboard Shortcuts

The details panel includes back and forward navigation buttons for browsing through previously viewed commits.

Press <kbd>?</kbd> in the Commit Graph to open the **Keyboard Shortcuts** sheet, which lists all graph shortcuts organized by category. Frequently used shortcuts include:

- <kbd>/</kbd>: Find a branch, tag, or worktree.
- <kbd>Ctrl/⌘ + F</kbd>: Search commits.
- Number keys <kbd>1</kbd> through <kbd>0</kbd>: Jump to a recent worktree.
- <kbd>Alt/⌥ + 1</kbd> through <kbd>Alt/⌥ + 8</kbd>: Toggle a sidebar panel.
- <kbd>Alt/⌥ + K</kbd>, <kbd>V</kbd>, <kbd>M</kbd>, <kbd>S</kbd>, or <kbd>D</kbd>: Toggle the Agent Kanban, visualizations, minimap, sidebar, or details panel.
- <kbd>Ctrl/⌘ + ↑ / ↓</kbd>: Follow the branch to the previous or next commit.
- <kbd>Alt/⌥ + ↑ / ↓</kbd>: Jump to the previous or next fork point.
- <kbd>Ctrl/⌘ + ← / →</kbd>: Switch branch at a fork.

Hold <kbd>Ctrl</kbd> or <kbd>Alt/⌥</kbd> while you hover a commit to highlight its lane and the commits in its chain, dimming the rest of the graph.

To change or turn off shortcuts, select **Customize…** in the Keyboard Shortcuts sheet to open the `gitlens.graph.shortcuts` settings. Hover a shortcut in the sheet to see its id. In `gitlens.graph.shortcuts.overrides`, set an id to a different key combination, or to `false` to turn it off. To turn off all customizable shortcuts, disable `gitlens.graph.shortcuts.enabled`. Navigation keys such as the arrow keys, <kbd>Enter</kbd>, and <kbd>Esc</kbd> always work.

<figure>
  <img src="/wp-content/uploads/gl-graph-keyboard-shortcuts-sheet-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph's Keyboard Shortcuts sheet listing the graph's shortcut groups with their key chips; the footer notes that holding Ctrl or Alt highlights the lane and the ringed Customize link opens the shortcut settings." />
  <figcaption style="text-align: center; color: #888">The Commit Graph Keyboard Shortcuts sheet</figcaption>
</figure>

---

### Configuration and Layout

You can configure the Commit Graph to control what information is shown and how it is displayed.

#### Graph Style

The `gitlens.graph.style` setting controls the overall row layout of the graph. Options include `table` (columnar layout with visible borders), `list` (compact list layout), and `auto` (switches based on available width).

#### Columns
- Drag and drop column headers to rearrange columns.
- Right-click a column header to toggle columns on or off.
- The **Changes** column visualizes added and deleted lines per commit. The `gitlens.graph.changesColumn.mode` setting controls the display style: `numbers` (numeric counts), `squares` (colored blocks), `bar` (horizontal bar), or `bipolar` (split additions/deletions bar).
- **Column grouping** is enabled by default, combining the Graph and Branches/Tags columns into a compact layout. To change it, right-click a column header and select **Group Graph Column**, **Ungroup Graph Column**, **Group Branches / Tags Column**, or **Ungroup Branches / Tags Column**. Lanes can be folded to collapse inactive branches and reduce visual clutter.
- To reuse a layout, right-click a column header, or open the [Layout menu](#layout-options), and select **Save as Default Layout**. GitLens saves your columns and panel layout, and new workspaces open with it. Select **Apply Saved Layout** to apply the saved layout to the current workspace, or **Reset Layout** to restore the original layout.
- When a recognized AI agent authored, committed, or co-authored a commit, the **Author** column shows the agent's icon before the author. GitLens recognizes Claude, Codex, Copilot, Cursor, Augment, Amp, Antigravity, Aider, Ona, Kiro, Trae, Windsurf, Jules, Devin, and OpenCode from a commit's author, committer, and `Co-authored-by` trailers. To hide the icons, clear **Show Agent Attribution** in the filter dropdown (see [Filter Options](#filter-options)) or set `gitlens.graph.showAgentAttribution` to `false`.
- By default, a commit row shows the body of a multi-line commit message after its summary. To show only the first line, set `gitlens.graph.showCommitMessageBody` to `false`.

#### Lane Colors and Row Markers

The graph's lane colors are tuned for both dark and high-contrast themes. Row markers indicate important commits:
- **Green marker**: HEAD commit
- **Blue marker**: upstream tracking commit
- **Worktree marker**: Working Changes row of another worktree
- **Colored reference pills**: merge target and other branch roles

By default, each row shows one branch or tag pill and collapses the rest behind a **+N** badge. To show more pills on a row, set `gitlens.graph.refs.maxInline` to a number from 1 to 10, or to `auto` to fit as many pills as the row allows.

<figure>
  <img src="/wp-content/uploads/gl-graph-ref-pills-overflow-01-v2@2x.png" class="help-center-img img-bordered" alt="Commit Graph rows where the commit carrying origin/main and two worktree branches shows a single branch pill with a ringed +2 badge folding the other branches (and a separate +1 tag badge), the default one-pill-per-row layout." />
  <figcaption style="text-align: center; color: #888">The default layout, with extra refs behind a +N badge</figcaption>
</figure>

<figure>
  <img src="/wp-content/uploads/gl-graph-ref-pills-inline-01-v2@2x.png" class="help-center-img img-bordered" alt="The same Commit Graph rows with the branch and tag pill cap set to auto: the commit carrying origin/main and the two worktree branches shows each branch as its own inline pill, with only the commit's tag folded behind a +1 tag badge." />
  <figcaption style="text-align: center; color: #888">Several branch pills per row with the pill cap set to auto</figcaption>
</figure>

To show pills on their own line above the commit, set `gitlens.graph.refs.layout` to `stacked`; rows with pills become taller. The `gitlens.graph.refs.maxStacked` setting (default `auto`) limits the pills on that line. The stacked layout applies when the graph style is `table` and the Branches/Tags column is grouped with the Graph column. You can also change these options in the GitLens settings (**GitLens: Open Settings**).

<figure>
  <img src="/wp-content/uploads/gl-column-gl-settings-01-01-v2@2x.png" class="help-center-img img-bordered" alt="Commit Graph settings menu showing options to hide the Author, Date, SHA, Changes, and other columns, switch the graph layout, and use a compact layout" />
  <figcaption style="text-align: center; color: #888">Commit Graph column settings</figcaption>
</figure>

#### Layout Options

Select **Layout**, next to the search box, to arrange the graph's panels:

- Under **Show**, turn **Side Bar**, **Minimap**, and **Details Panel** on or off. **Side Bar** and **Minimap** appear only while the `gitlens.graph.sidebar.enabled` and `gitlens.graph.minimap.enabled` settings are on.
- Under **Details placement**, choose **Auto**, **Right**, or **Bottom** for the details panel.
- Select **Save as Default Layout**, **Apply Saved Layout** (after you save a default), or **Reset Layout**. These cover the panels and the columns.

When the Commit Graph is too narrow, the separate side bar, minimap, and details panel buttons beside **Layout** are hidden. Use the **Layout** menu instead.

<figure>
  <img src="/wp-content/uploads/gl-graph-layout-popover-01-v2@2x.png" alt="The Commit Graph's Layout button with its menu open: under Show, switches for Side Bar, Minimap (Shows while searching) and Details Panel; under Details placement, Auto, Right and Bottom; then Save as Default Layout and Reset Layout." class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888">The Layout menu in the Commit Graph</figcaption>
</figure>

You can also choose where the Commit Graph itself opens:

- **Panel Layout**: Displays the Commit Graph in the bottom panel (near the Terminal) with a details view alongside it.
- **Editor Layout**: Opens the Commit Graph in an editor tab.
- You can open the Commit Graph in both layouts simultaneously.

To switch layouts:
1. Open the **More Actions…** (⋯) menu in the top-right corner of the Commit Graph editor tab (or of the Commit Graph view in the side bar).
2. Choose **Prefer Commit Graph in Editor** or **Prefer Commit Graph as a View**.

The same menu holds **Follow Active Terminal** and **Stop Following Active Terminal**, which control whether the graph follows your active terminal (see [Follow the Active Terminal](#follow-the-active-terminal)).

The `gitlens.graph.editorOpeningBehavior` setting controls how files open from the graph — either in the active editor group or automatically based on context. You can also open the Commit Graph in a separate VS Code window using the **GitLens: Open Commit Graph in New Window** command.

<figure>
  <img src="/wp-content/uploads/gl-prefer-commit-graph-location-01-v4@2x.png" class="help-center-img img-bordered" alt="The Commit Graph open in the editor area with the tab's More Actions (…) menu expanded, listing Prefer Commit Graph in Editor and Prefer Commit Graph as a View among the editor actions" />
  <figcaption style="text-align: center; color: #888">Switching between the editor and view layouts</figcaption>
</figure>

You can also open the Commit Graph from a terminal. Right-click a terminal tab in the Terminal panel, or open the **More Actions…** (⋯) menu of a terminal editor tab, and choose one of these actions for the worktree the terminal is in:

- **Open in Commit Graph**: Opens the Commit Graph with the worktree's Working Changes row selected.
- **Focus in Commit Graph**: Also scopes the graph to the worktree and keeps the details panel closed. A terminal editor tab shows this action as a button in its title bar.
- **Open in New Window**: Opens the worktree folder in a new VS Code window.

Claude Code conversation tabs offer the same actions in their title bar and tab context menu, for the worktree of the agent session in that tab.

<figure>
  <img src="/wp-content/uploads/gl-terminal-editor-worktree-actions-01-v2@2x.png" class="help-center-img img-bordered" alt="A terminal opened as an editor tab, its Focus in Commit Graph title button ringed and the tab's More Actions menu expanded to show Open in Commit Graph and Open in New Window for the worktree the terminal is in." />
  <figcaption style="text-align: center; color: #888">Commit Graph actions on a terminal editor tab</figcaption>
</figure>

#### Compact Graph Layout
- Select the gear in the **Graph** column header and choose **Use Compact Graph Column** to reduce visual complexity.
- When the **Author** column is resized to minimum width, it shows avatars instead of text.
- Columns that become too narrow automatically switch to icons to preserve information.

<figure>
  <img src="/wp-content/uploads/gl-commit-graph-compact-graph-01-v3@2x.gif" class="help-center-img img-bordered" alt="Compact Commit Graph layout toggle showing the graph switching from normal to compact view with icons and avatars" />
  <figcaption style="text-align: center; color: #888">Compact Graph and Author column with avatars</figcaption>
</figure>

#### Scroll Markers
Scroll markers highlight key points in the Commit Graph, including:
- Checked-out branches
- Selected rows
- Search results
- Working Changes rows

Use scroll markers to jump to important points such as `HEAD` or refs. You can toggle this feature in the [Commit Graph settings](/gitlens/gl-features-commit-graph-and-history/#settings).

The `gitlens.graph.showWorktreeWipStats` setting displays file add/change/delete statistics on worktree Working Changes rows. The `gitlens.graph.minimap.reversed` setting reverses the minimap direction.

<figure>
  <img src="/wp-content/uploads/gl-scroll-markers.png" class="help-center-img img-bordered" alt="Commit Graph scroll markers indicating branch and search results" />
  <figcaption style="text-align: center; color: #888">Scroll markers in the Commit Graph</figcaption>
</figure>

---

### Settings

To adjust Commit Graph settings, open the Command Palette (<kbd>Ctrl/⌘ + Shift + P</kbd>) and search for **GitLens: Open Settings**.

<figure>
  <img src="/wp-content/uploads/gl-commit-graph-settings-01-v4@2x.png" class="help-center-img img-bordered" alt="VS Code Command Palette filtered to &quot;GitLens: Settings&quot; with the GitLens: Open Settings command highlighted, the step that opens the GitLens settings for the Commit Graph" />
  <figcaption style="text-align: center; color: #888">Opening Commit Graph settings</figcaption>
</figure>

---

### Rich Commit Search

The Commit Graph supports rich search across your entire repository. You can search by commit, message, author, file, or even specific code changes.

#### How to Search
1. Type search criteria in the search bar.
2. Use the arrow icons or keyboard shortcuts to navigate results:
   - Next result: <kbd>F3</kbd>, or <kbd>⌘ + G</kbd> on macOS
   - Previous result: <kbd>Shift + F3</kbd>

<figure>
  <img src="/wp-content/uploads/gl-rich-commit-search-02-v3@2x.png" class="help-center-img img-bordered" alt="Commit Graph search bar highlighting results" />
  <figcaption style="text-align: center; color: #888">Searching commits in the Commit Graph</figcaption>
</figure>

You can also:
- Jump to the **first or last result** by holding <kbd>Shift</kbd> while clicking the arrow icons.

<figure>
  <img src="/wp-content/uploads/gl-commit-search-moving-arrow-keys-02-v4@2x.gif" class="help-center-img img-bordered" alt="Navigating commit search results with arrow keys in the Commit Graph, showing the selection jumping between matching commits" />
  <figcaption style="text-align: center; color: #888">Navigating commit search results</figcaption>
</figure>

#### Search Filters
Use these filters in the search bar:
- `commit:`
- `message:`
- `-message:` excludes commits whose message contains a term (you cannot combine it with `message:`)
- `author:`
- `committer:` filters by the person who committed the change (supports `@me`)
- `file:`
- `change:`
- `type:merge` shows only merge commits (`is:merge` also works)
- `@me`

You can also use **natural language search** to describe what you are looking for in plain English. GitLens uses AI to convert your query into the appropriate structured search operators; hover the search query to see how GitLens interpreted it. A request such as "only my commits" filters the graph to the matches, and a request such as "take me to" jumps to the first match. If a natural-language search finds nothing, GitLens suggests broader searches with their result counts, such as searching without the date filter or across all branches. If AI is not available, select **Search as text instead**. Time-based operators such as `after:` and `before:` are available for filtering commits by date.

Additional options:
- Match all
- Match case
- Use regular expressions

If a regular expression is not valid, GitLens matches the pattern literally instead. When that search finds nothing, select **Match literally** to turn off regular expressions, or **Fix with AI** to have AI repair the pattern. When there are more results than the graph has loaded, a bar shows how many results are loaded, with **Load More Results…** to load the rest.

<figure>
  <img src="/wp-content/uploads/gl-search-options-01-v3@2x.png" class="help-center-img img-bordered" alt="Commit Graph search box with the query &quot;fix&quot; and a ring around the search option toggles at its right end: Match Case, Match Whole Word, Use Regular Expression and Match All, next to the 1 of 6 result counter" />
  <figcaption style="text-align: center; color: #888">Commit Graph search options</figcaption>
</figure>

### Full Context Menu Support

You can right-click a branch, commit, tag, author, Working Changes row, or column header (Author, Commit Date/Time, or SHA) to access context menu actions.

<figure>
  <img src="/wp-content/uploads/gl-context-menu.gif" class="help-center-img img-bordered" alt="Context menu in Commit Graph with options for branches, commits, and authors" />
  <figcaption style="text-align: center; color: #888">Commit Graph context menu options</figcaption>
</figure>

Helpful context menu actions include:

- **Compare with Common Base**: Review changes that would occur if the selected branch were merged by comparing its common ancestor (merge base) with the current branch.  
- **Open All Changes with Common Base**: Review all merge changes in the multi-diff editor.
- **Squash Commits**: Squash selected commits into one without opening the rebase editor.
- **Drop Commits**: Remove selected commits from history.
- **Reword Commit**: Change a commit message in place.
- **Modify Commit**: Amend a commit's contents.
- **Undo Commit**: Appears as an inline action on HEAD commit rows, soft-resetting the commit to return changes to the working tree.
- **Push to Commit**: Appears as an inline cloud-upload icon on unpushed commit rows, pushing all commits up to and including the selected one.
- **Fixup Commit...**: Selects the Working Changes row and fills in the commit message as `fixup! <subject>` for the selected commit. The commit button becomes a **Commit Fixup** split button whose menu offers **Commit Fixup & Squash**.
- **Squash Fixups...**: Available on the current branch. After you confirm, squashes each `fixup!` commit on the branch into its target commit.
- **Push Tag...**: Pushes the selected tag to a remote.
- **Copy Worktree Path**: Copies the path of the worktree where the selected branch is checked out.

<figure>
  <img src="/wp-content/uploads/gl-graph-fixup-commit-box-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph details panel for the Working Changes row with the message &quot;fixup! feat: add status field&quot; in the commit box; the ringed Commit Fixup split button replaces Commit, its menu offering Commit Fixup & Squash." />
  <figcaption style="text-align: center; color: #888">Committing a fixup from the details panel</figcaption>
</figure>

Right-click a Working Changes row for actions on its worktree:

- **Start Agent Session...**: Starts a session in the worktree with your default agent, or asks you to choose an agent if you have not set one. Select **Always use this agent** in that list before you choose to make the agent your default. A CLI agent starts in a terminal at the worktree.
- **Start Agent Session With...**: Asks you to choose the agent before starting the session.
- **Run Task on Worktree...**: Runs a VS Code task in the worktree (see [Working Changes Rows](#working-changes-rows)).
- **Copy Branch Name**: Copies the name of the branch checked out in the worktree.

---

### Auto-Rebase <code>PRO</code>

Auto-Rebase carries a rebase forward through the conflicts GitKraken AI can resolve confidently. When conflicts arise, GitLens analyzes each one and resolves it only when its confidence meets the threshold you configure; anything below that threshold pauses the rebase so you can resolve it yourself.

- Run **GitLens: Auto-Rebase...** from the Command Palette, or choose **Auto-Rebase** when you rebase from the graph context menu (for example, **Rebase Current Branch onto Branch...**).
- If a rebase is already paused, run **GitLens: Continue with Auto-Rebase** or select **Continue with Auto-Rebase** in the paused-operation bar.
- The `gitlens.ai.autoRebase.confidenceThreshold` setting (0 to 1) controls how confident the AI must be before automatically applying a resolution.
- Use `gitlens.ai.resolveConflicts.customInstructions` to provide custom instructions that guide how the AI resolves conflicts.
- When Auto-Rebase pauses, its notification offers **Review & Resolve**, **Resume with AI**, and **Abort Rebase**. The resolve panel in the graph also offers **Resume with AI** and **Abort Rebase**.
- **Review & Resolve** opens the resolve panel with the conflicts from the paused step. Once every conflict has a resolution, select **Apply & Resume with AI** to apply the resolutions and let Auto-Rebase finish the rest of the rebase. To apply them without resuming, select **Apply Resolutions** (its label shows the count, for example **Apply 3 Resolutions**).
- If the result is unsatisfactory, select **Undo** in the completion notification or **Undo Rebase** in the rebase summary sheet to reset the branch to its pre-rebase state.

During the rebase, a progress animation appears in the graph to indicate the operation is in progress. A rebase summary sheet opens in the sidebar when the operation completes.

---

### Pull Request Information

For GitHub and GitLab, the Commit Graph displays a Pull Request icon for any branch with an open pull request. To enable this, connect a [rich integration](/gitlens/gitlens-settings/#remote-provider-integration-settings).

If the repository has no remotes yet, the sidebar's pull request panel explains that publishing it to GitHub, GitLab, Azure DevOps, or Bitbucket lets you see its pull requests there, and offers **Publish Repository…** in place of connecting an integration.

For GitHub repositories, the graph also recognizes **stacked pull requests**. When a branch is part of a PR stack, the PR sheet in the sidebar shows the stack ID, the total number of PRs in the stack, and the current PR's position. Merge operations are stack-aware, distinguishing between merging a single layer and merging the entire stack.

After you merge a pull request from the Commit Graph, GitLens offers to delete its local branch: *Pull request #&lt;number&gt; was merged. Do you want to delete the local branch '&lt;branch&gt;'?* Select **Delete Branch**. When the branch is in its own worktree, the message asks to delete the worktree and local branch, and offers **Delete Worktree**. GitLens asks only when the branch still points at the pull request's last commit and its work landed through that pull request, and not for a pull request from a fork or for the branch you have checked out. After you merge layers of a GitHub stack, it offers to delete the merged layers' local branches, with **Delete Branches** when there is more than one, skipping any branch checked out in the main worktree or in a worktree open in VS Code. Select **Don't Show Again** to stop these offers.

When a stack has fallen behind its base branch or conflicts with it, the PR sheet shows a **Rebase Stack...** button beside **Merge Stack**, and the stack's row in the sidebar's pull request panel offers **Rebase Stack...** as an action. The button's menu holds **Auto-Rebase Stack...**. GitLens rebases every branch in the stack from the bottom up: the bottom branch onto the base branch, then each branch onto the one below it. Branches whose pull requests are already merged are skipped, and a branch you do not have locally is created from its remote branch first. Commit or stash your changes before you start.

<figure>
  <img src="/wp-content/uploads/gl-graph-pr-sheet-rebase-stack-01-v3@2x.png" class="help-center-img img-bordered" alt="The pull request sheet for Document rate limiting, the top pull request in a three-layer stack, with the Rebase Stack split button and its stack count ringed beside Merge Stack." />
  <figcaption style="text-align: center; color: #888">Rebase Stack in the PR sheet for a stacked pull request</figcaption>
</figure>

GitLens asks you to choose how to run the rebase:

- **Rebase Stack**: Stops at each conflict. Resolve the conflicts and continue the rebase, and GitLens moves on to the next branch. Select **Stop Stack Rebase** in the notification to end the run.
- **Auto-Rebase Stack** `PRO`: Resolves conflicts with AI for every branch, as [Auto-Rebase](#auto-rebase-pro) does, and pauses only when it needs your help. Progress appears in the resolve panel with the branch's position in the stack, for example **Branch 2 of 4**. When it pauses, select **Review & Resolve** or **Continue with Auto-Rebase**.

When the rebase finishes, GitLens switches back to the branch you started on and offers **Force Push Stack**. Clear any branch you want to hold back, then confirm to force push the rest. If you dismiss the offer, run **GitLens: Git Force Push Stacked Pull Requests...** from the Command Palette. After an Auto-Rebase Stack run, you can also select **Force Push Stack** in the rebase summary sheet. You can also start a rebase with **GitLens: Git Rebase Stacked Pull Requests...** or **GitLens: Auto-Rebase Stacked Pull Requests...**.

<figure>
  <img src="/wp-content/uploads/gl-pull-request-icon-01-v3@2x.png" class="help-center-img img-bordered" alt="The Commit Graph with the fixture/code-suggest-demo branch pill ringed: after the branch name and its origin remote the pill carries the pull-request icon, which marks the branch as having an associated open pull request" />
  <figcaption style="text-align: center; color: #888">Pull request icon in Commit Graph</figcaption>
</figure>

#### Pull Requests in a GitHub Merge Queue

For github.com repositories whose base branch merges through a merge queue, the PR sheet works with the queue. Merge queues are supported on github.com only, not on GitHub Enterprise.

- When the base branch merges only through its merge queue, a ready pull request offers **Add to Merge Queue...** in place of a merge button.
- A queued pull request shows the **In merge queue** verdict with its place in the queue and the state of its checks, a **View Merge Queue** button that opens the queue on GitHub, and **Remove from Merge Queue...**. Removing a pull request loses its place; adding it back puts it at the end of the queue.
- If the queue removes the pull request because its checks failed, the sheet shows **Failed in the merge queue**, and you can add it back after a fix.

While a pull request is queued, the Commit Graph stops suggesting changes to its branch (see [Next Steps](#next-steps)). Launchpad also tracks queued pull requests; see [Launchpad](/gitlens/gl-launchpad/#pull-requests-in-a-github-merge-queue).

<figure>
  <img src="/wp-content/uploads/gl-graph-pr-sheet-merge-queue-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph pull request sheet for Add a release checklist #13, labeled In Merge Queue, with the In merge queue verdict reading &quot;#1 in the merge queue, checks running&quot; and the View Merge Queue and Remove from Merge Queue... buttons." />
  <figcaption style="text-align: center; color: #888">A queued pull request in the PR sheet</figcaption>
</figure>

---

### Hiding Remotes, Branches, or Tags

The Commit Graph shows refs to your remotes, branches, and tags.  
- Right-click a branch or tag pill and select **Hide Local Branch**, **Hide Remote Branch**, or **Hide Tag**. To hide whole classes of refs, use the filter dropdown next to the search box (see [Filter Options](#filter-options)).  
- To hide every branch of a remote, including branches added later, right-click one of its remote branches, or the remote in the sidebar **Remotes** panel, and select **Hide Remote**.
- To show them again, select the hidden branches and tags button at the top of the Commit Graph (its tooltip reads, for example, *2 hidden branches and tags*) to open the **Hidden Branches / Tags** menu, then select the refs to show, or select **Show All**. Hidden branches, remotes, and tags also stay in the sidebar **Branches**, **Remotes**, and **Tags** panels, dimmed and marked **Hidden**. Right-click one and select **Show Local Branch**, **Show Remote Branch**, **Show Tag**, or **Show Remote**.
- If you jump to a hidden ref, the graph tells you that it's hidden and offers to show it.

Separately from the branches, remotes, and tags you hide, GitLens hides commits that only tool-created refs reach. By default, these are agent checkpoints and prefetched commits from Git maintenance. Hidden commits do not appear in the Commit Graph or in commit search, although a `commit:` search still finds a hidden commit. A commit that any branch, remote, tag, or stash reaches is never hidden. Commit hiding applies to local repositories. To change which refs hide commits, open GitLens Settings (**GitLens: Open Settings**) and select **Hidden Refs** in the **General** group, or edit the `gitlens.hiddenRefPatterns` setting (see [GitLens Settings](/gitlens/gitlens-settings/#general)).

If you jump to a commit hidden this way, the graph says that it is hidden by the Hidden Refs setting and offers **Open Details**, **Show Hidden Commits…** (when GitLens knows which pattern hides the commit), and **Settings**. **Show Hidden Commits…** asks you to confirm, then shows every commit hidden by that pattern again in the Commit Graph and in commit search.

<figure>
  <img src="/wp-content/uploads/gl-hide-refs-01-v3@2x.gif" class="help-center-img img-bordered" alt="Hiding a branch in the Commit Graph: right-clicking the conflict-branch ref opens its context menu, and choosing Hide Local Branch removes the ref from the graph" />
  <figcaption style="text-align: center; color: #888">Hiding refs in the Commit Graph</figcaption>
</figure>

#### Filter Options
The filters in the dropdown menu include:  
- **All Branches**: Displays all branches.  
- **Current Branch**: Displays the current branch and its upstream remote.  
- **Smart Branches**: Displays only the relevant branches — the current branch, its upstream, and its base or target branch.  
- **Agent Branches**: Displays only branches with running agents, or with agents idle for less than 24 hours.
- **Favorited Branches**: Displays only branches you starred as favorites.
- **Focus Branch**: Focuses the graph on a single branch you choose, filtering out unrelated history. While a branch is focused, the dropdown reads **Focused**. If you jump to a ref outside the focus, select **Clear Focus** to show it.

When one of these options narrows the graph, a bar shows how many branches are loaded, with **Load More…** to load the rest.

Additional options let you hide or show:  
- Remote-only branches  
- Stashes  
- Tags  

**Simplify Merge History** makes the graph follow only the first parent of each commit (the `gitlens.graph.onlyFollowFirstParent` setting). You can also dim merge commit rows for clarity with **Dim Merge Commit Rows**. **Show Agent Attribution**, on by default, shows the icon of the AI agent that authored or assisted with a commit in the **Author** column (see [Columns](#columns)).

<figure>
  <img src="/wp-content/uploads/gl-filter-options-2-01-v5@2x.png" class="help-center-img img-bordered" alt="The Commit Graph branch-visibility menu: All, Current, Smart, Agent and Favorited Branches, Focus Branch and Focus Pull Request, and under Graph Options the ringed toggles for remote-only branches, stashes and tags, then Simplify Merge History, Dim Merge Commit Rows and a checked Show Agent Attribution" />
  <figcaption style="text-align: center; color: #888">Commit Graph filter options</figcaption>
</figure>

---

### Minimap

The Minimap provides a high-level overview of repository activity. It shows commits, branches, HEAD/upstream, and more, and lets you jump to points of interest.

- Select **Show Minimap** or **Hide Minimap** in the Commit Graph toolbar, or turn **Minimap** on or off in the [Layout menu](#layout-options).  
- Use the gear at the right end of the minimap to switch between **Commits** or **Lines Changed** views.  
- Toggle markers on or off from the same menu.
- The `gitlens.graph.minimap.defaultVisibility` setting controls when the minimap appears: `hidden`, `onSearch` (default, shows during search), or `always`.

<figure>
  <img src="/wp-content/uploads/gl-minimap-2.png" class="help-center-img img-bordered" alt="Commit Graph Minimap enabled in the toolbar" />
  <figcaption style="text-align: center; color: #888">Commit Graph Minimap</figcaption>
</figure>

<figure>
  <img src="/wp-content/uploads/gl-minimap-gl-settings-01-v4@2x.png" class="help-center-img img-bordered" alt="Commit Graph with the minimap strip above the rows and its Minimap Options popover open: a Minimap group with Commits (selected), Lines Changed and Reverse Direction, and a Markers group with checkboxes for Local Branches, Remote Branches, Pull Requests, Stashes, Tags and Worktrees" />
  <figcaption style="text-align: center; color: #888">Minimap settings and options</figcaption>
</figure>

#### Minimap Overview
- **Reads left to right**: Left = most recent, right = older.  
- **Highlighted region**: Area currently in view.  
- **Green lines**: HEAD.  
- **Yellow lines**: Search results.  
- **Upper row markers**:  
  - Blue blocks = remote branches  
  - Brown blocks = tags  
- **Lower row markers**:  
  - Pink blocks = stashes  
  - Blue blocks = local branches  

> **Note:** Share your feedback on the Minimap on the [GitHub Discussion board](https://github.com/gitkraken/vscode-gitlens/discussions/2477#discussion-4807133).

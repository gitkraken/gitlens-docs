---
title: Using the GitLens Sidebar
description: "GitLens adds views such as Commits, Branches, Worktrees, and Search & Compare to the GitLens Inspect, GitLens, and Source Control sidebars in VS Code."
post_date: "2022-04-22 18:42:31"
post_excerpt: "GitLens adds views such as Commits, Branches, Worktrees, and Search & Compare to the GitLens Inspect, GitLens, and Source Control sidebars in VS Code."
product: GitLens
feature: Views
content_type: reference
audience: developer
plan_required: [Community]
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [sidebar, views, inspect, commits, branches, file-history, worktrees, search-compare]
taxonomy:
  category: gitlens
last_updated: 2026-12
custom_fields:
    nav_category: "gl-start-here"
    nav_label: "GitLens Views"
    nav_order: 40
    nav_parent: "gl-start-here"
    page_type: "content"
    card_icon: "layout-sidebar"
    card_color: "purple"
    card_description: "Explore GitLens sidebar views for working with repositories, authors, commits, and branches"
    rank_math_description: "GitLens adds views such as Commits, Branches, Worktrees, and Search & Compare to the GitLens Inspect, GitLens, and Source Control sidebars in VS Code."
---

<kbd>Last updated: December 2026</kbd>

GitLens views appear in 3 sidebars in Visual Studio Code:

- **GitLens Inspect** — View blame annotations, code lenses, and commit details.
- **GitLens** — Access features like commit history, branches, and remotes.
- **Source Control** — Integrates with GitLens to enhance the built-in source control panel.

Features marked with `PRO` require a [trial or paid plan](https://www.gitkraken.com/gitlens/pricing) for use on privately hosted repos.
Features marked with `PREVIEW` require a GitKraken Account, with access level based on your [plan](https://www.gitkraken.com/gitlens/pricing), such as Community or Pro.

***

## Use the GitLens Sidebars

Each sidebar holds a set of GitLens views, and you can [move views between sidebars](#move-views-between-sidebars).

### GitLens Inspect Sidebar

The **GitLens Inspect** sidebar provides contextual information about your current file, line, or repository activity. Use it to explore commit details, history, and comparisons.

This sidebar includes:

- **Commit Details**
- **Overview**
- **Line History**
- **File History**
- **Visual History**
- **Search & Compare**

<figure>
  <img src="/wp-content/uploads/gl-inspect-side-bar.png" class="help-center-img img-bordered" alt="GitLens Inspect sidebar overview">
</figure>

### GitLens Sidebar

The **GitLens** sidebar is where you start working in GitLens. It holds the Commit Graph, the GitLens onboarding guide, and collaboration views.

This sidebar includes:

- **Graph** — The [Commit Graph](/gitlens/gl-commit-graph/)
- **Welcome** — The GitLens onboarding guide, with walkthroughs of GitLens and the Commit Graph
- **Launchpad** `PRO` — Hidden by default
- **Cloud Patches** `PRO` — Hidden by default
- **Cloud Workspaces** — Hidden by default

To check your GitKraken account and the setup status of AI, agents, and integrations, open the account menu in the Commit Graph header.

#### Start in the Commit Graph

The [**Commit Graph**](/gitlens/gl-commit-graph/) is your starting point in GitLens, providing visibility into current work and recent activity. To get the most out of it, [connect your Git provider and issue integrations](https://gitkraken.dev/settings/integrations?source=help_center&product=gitlens).

From the Commit Graph you can see:

- The active repository and branch, sync status, and merge target, along with actions for fetch/push/pull. Linked PRs or issues appear when available, or you can start a new PR.
- Working changes across your worktrees, including work in progress outside the worktree you currently have open.
- Branches, commits, and recent activity across your repository, so you can find and return to the work you were last on.
- Supported coding agent sessions and their status, including sessions that need your attention.

<figure>
  <img src="/wp-content/uploads/gl-commit-graph-full-01-v2@2x.png" class="help-center-img img-bordered" alt="The Commit Graph in the GitLens side bar: the branch toolbar with Push and Fetch, the natural-language search box, the selected Working Changes row, and commit rows with their branch and tag pills.">
</figure>

### Source Control Sidebar

GitLens adds its own views to the **Source Control** sidebar, next to the built-in Git views in VS Code.

This sidebar includes:

- Commits
- Branches
- Remotes
- Stashes
- Tags
- Worktrees
- Contributors
- Repositories

<figure>
  <img src="/wp-content/uploads/gl-source-control.gif" class="help-center-img img-bordered" alt="GitLens Source Control sidebar with enhanced Git views">
</figure>

Views can be detached from the sidebar and [moved](/gitlens/side-bar/#move-views-between-sidebars) or reattached using the ellipsis icon menu.

<figure>
  <img src="/wp-content/uploads/gl-source-control-detach.png" class="help-center-img img-bordered" alt="Detaching GitLens views from the Source Control sidebar">
</figure>

### Move Views Between Sidebars

You can move any GitLens view between the GitLens Inspect, GitLens, and Source Control sidebars. To move a view, drag and drop it to the desired sidebar.

<figure>
  <img src="/wp-content/uploads/move-view.gif" class="help-center-img img-bordered" alt="Drag and drop GitLens views to reposition them between sidebars">
</figure>

To restore the default layout, open the Command Palette (<kbd>Ctrl/⌘ + Shift + P</kbd>) and run:

<kbd>View: Reset View Locations</kbd>

***
 
## Commits View

<figure>
  <img src="/wp-content/uploads/gl-commits-view-01-v2@2x.png" class="help-center-img img-bordered" alt="GitLens Commits view">
</figure>

A [customizable](/gitlens/gitlens-settings/#commits-view-settings) view to visualize, explore, and manage Git commits.

The **Commits** view displays all commits on the current branch. It also provides:

- A toggle to show all commits or only your own
- A toggle to switch file layout: list, tree, or auto
- A branch comparison tool — compare the current branch (or working tree) with a selected branch, tag, or ref
  - **Behind** — shows commits missing from the current branch
  - **Ahead** — shows commits present on the current branch but not on the selected reference
- Branch status with upstream info:
  - **Publish** — option to publish if not yet pushed. In a repository with no remotes, the row offers **Publish Repository** and **Add Remote** instead
  - **Up to date** — when synced with remote
  - **Changes to pull** — if commits are available on the remote
  - **Changes to push** — if there are local unpublished commits
  - **Merging or rebasing** — indicates in-progress merge or rebase actions and lists conflicted files

<figure>
  <img src="/wp-content/uploads/commits-view-merge.png" class="help-center-img img-bordered" alt="GitLens Commits view with merge in progress">
</figure>

<figure>
  <img src="/wp-content/uploads/commits-view-rebase.png" class="help-center-img img-bordered" alt="GitLens Commits view with rebase in progress">
</figure>

- Associated pull request — displays if a pull request is linked to the current branch

In repositories where loading commit file details has been slow, the Commits view and other history views load a commit's file details on demand instead of up front. This automatic behavior requires `gitlens.gitOptimizations.enabled`. To always or never delay loading file details, set `gitlens.advanced.commits.delayLoadingFileDetails` to `true` or `false`.

***

## GitLens Inspect

The **GitLens Inspect** sidebar shows details about the code you are working on. It includes 2 tabs: **Commit Details** and **Overview**.

To open GitLens Inspect, open the Command Palette (<kbd>Ctrl/⌘ + Shift + P</kbd>) and run:

<kbd>GitLens: Show Inspect View</kbd>

### Commit Details

The **Commit Details** tab updates as you move your cursor through the file or select a commit in the Commit Graph. It shows information such as commit author, ID, modified files, and autolinks.

<figure>
  <img src="/wp-content/uploads/gl-inspect-commit-details-01-v3@2x.png" class="help-center-img img-bordered" alt="GitLens Inspect view showing the details of the commit under the caret: the author and date, the commit message ending in &quot;Closes #7&quot;, the Autolinks section listing the resolved #7 pull-request chip, and the changed file">
</figure>

When GitLens recognizes an AI agent, such as Claude, Codex, or Copilot, as a commit's author, committer, or co-author, a chip with the agent's icon and name appears before the commit's autolinks. If more than one agent is involved, the chip names the first agent and adds a count, such as **+1**. Hover over the chip to see each agent's role, such as *Authored by*, *Co-authored with*, or *Committed by*.

The author's hover card also lists the agents under **AI assistance**, with a note on where GitLens found them, such as *From the commit's Co-authored-by trailers*. The chip appears on commits only, not on uncommitted changes or stashes. It appears even when autolinks are turned off.

<figure>
  <img src="/wp-content/uploads/gl-inspect-agent-attribution-01-v2@2x.png" alt="Inspect view showing a commit by Alex Lee with a Co-authored-by: Claude trailer, where a Claude chip with the agent's icon sits ahead of &quot;No Autolinks Found&quot;. Its tooltip reads &quot;Co-authored with Claude&quot;." class="help-center-img img-bordered">
</figure>

### Overview

The **Overview** tab helps you stage or unstage changes, open files to view modifications, and access associated pull requests. To review the [Code Suggestions](/gitlens/gl-code-suggest/) on a pull request, expand the pull request in a GitLens view, and then expand **Code Suggestions**.

<figure>
  <img src="/wp-content/uploads/gl-inspect-overview-01-v3@2x.png" class="help-center-img img-bordered" alt="GitLens Inspect view showing the Overview of the working changes: the Compose and Review mode toggle, the Working row with its change counts, and the three modified TypeScript files">
</figure>


***

## Repositories View

<figure>
  <img src="/wp-content/uploads/gl-repositories-view-01-v3@2x.png" class="help-center-img img-bordered" alt="GitLens Repositories view with the Playground2026 repository expanded: its upstream status on the repository row and the sub-views beneath it — Commits, Branches, Remotes, Tags, Worktrees and Contributors (Stashes is an optional sub-view, off by default)">
</figure>

A hidden by default, [customizable](/gitlens/gitlens-settings/#repositories-view-settings) view to visualize, explore, and manage Git repositories.

The **Repositories** view lists all open Git repositories. It includes:

- A toggle to auto-refresh repository changes
- A toggle to switch file layout: list, tree, or auto
- Upstream status indicators:
  - No dot — branch unpublished or no changes
  - Green dot — commits ahead of upstream
  - Red dot — commits behind upstream
  - Yellow dot — ahead and behind
- A branch comparison tool — compare the current branch with a selected branch, tag, or ref:
  - **Behind** — commits missing from current branch
  - **Ahead** — commits present in current branch only
- Optionally show:
  - Changed files in the working tree
  - Current branch status with upstream, such as publish, up to date, or changes to pull or push
  - Associated pull request
  - Commit history (like the Commits view)
  - Local branches (like the Branches view)
  - Remotes and branches (like the Remotes view)
  - Stashes, tags, and contributors
  - **Incoming Activity** (experimental) — recent merge and pull events

***


## File History View

<figure>
  <img src="/wp-content/uploads/file-history-view.png" class="help-center-img img-bordered" alt="GitLens File History view">
</figure>

A [customizable](/gitlens/gitlens-settings/#file-history-view-settings) view to visualize, navigate, and explore the revision history of the current file or selected lines.

The **File History** view lists all commits that modified the current file on the active branch. It includes:

- A toggle to pin (pause) automatic tracking of the current editor
- A toggle to switch between file and line history
- A toggle to switch between **Commits** mode (default) and **Contributors** mode, which shows all contributors to the file instead of the commit list
- The ability to change the base branch or reference for history
- (File history only) A toggle to follow renames
- (File history only) A toggle to show commits from all branches
- Merge conflict status (if applicable):
  - **Merge Changes** — compare base and incoming changes to aid in resolving conflicts

<figure>
  <img src="/wp-content/uploads/file-history-view-merge-conflict.png" class="help-center-img img-bordered" alt="File History view showing a merge conflict">
</figure>

***

## Line History View

<figure>
  <img src="/wp-content/uploads/gl-line-history-view-01-v2@2x.png" class="help-center-img img-bordered" alt="GitLens Line History view">
</figure>

A hidden by default, [customizable](/gitlens/gitlens-settings/#line-history-view-settings) view to visualize, navigate, and explore the revision history of the selected lines of the current file.

The **Line History** view lists all commits that modified the selected lines. It provides:

- A toggle to pin (pause) automatic tracking of the current editor
- The ability to change the base branch or reference
- Merge conflict status (if applicable):
  - **Merge Changes** — compare base and incoming changes to aid in resolving conflicts


***

## Branches View

<figure>
  <img src="/wp-content/uploads/gl-branches-view-01-v3@2x.png" class="help-center-img img-bordered" alt="GitLens Branches view showing local branches with upstream status indicators, commit history, and branch comparison tools">
</figure>

A [customizable](/gitlens/gitlens-settings/#branch-view-settings) view to visualize, explore, and manage Git branches.

The **Branches** view lists all local branches and includes:

- A repository filter with an **All Repositories excluding worktrees** option that hides linked worktrees whose main repository is also open
- A toggle to switch between list or tree layout
- A toggle to change file layout: list, tree, or auto
- Upstream status icons:
  - No dot — branch unpublished or no changes
  - Green dot — ahead of upstream
  - Red dot — behind upstream
  - Yellow dot — ahead and behind
- Status indicators:
  - `✓` — current branch
  - `▲` (green) — unpushed changes
  - `▼` (red) — unpulled changes
  - `▼▲` (yellow) — diverged from upstream
  - `▲+` (green) — unpublished branch
  - `!` (dark red) — missing upstream branch
- A comparison tool — compare a branch with another branch, tag, or ref:
  - **Behind** — commits missing from the branch
  - **Ahead** — commits present on the branch only
  - **Number of files changed** — across all comparison points
- Branch status:
  - **Publish** — shown for unpublished branches
  - **Changes to push** — unpublished commits
  - **Changes to pull** — incoming commits
- Associated pull request — shown when linked to a branch

A branch that is not published yet offers **Publish Branch** inline and in its context menu. If the branch's repository has no remotes at all, **Publish Repository** takes its place; it opens the Git Command Palette's **Publish** step, where you can create a repository on a hosting provider or add a remote (see [Git Command Palette](/gitlens/gl-features-git-commands-and-rebase/#git-command-palette)). Each repository is judged on its own, so in a workspace with several repositories, branches of a published repository still offer **Publish Branch**. Worktree rows in the **Worktrees** view work the same way.

<figure>
  <img src="/wp-content/uploads/gl-views-publish-repository-01-v4@2x.png" class="help-center-img img-bordered" alt="The Branches view in the Source Control side bar listing two repositories, Playground2026 and release-notes, with the context menu open on release-notes' main branch. The repository has no remotes, so the menu offers Publish Repository (below Switch Branch... and Open in Commit Graph) and no Publish Branch." />
  <figcaption style="text-align: center; color: #888">Publish Repository on a branch in a repository with no remotes</figcaption>
</figure>

### Branches Whose Work Has Landed

A branch has landed when its work has been merged into its merge target. When a branch's upstream branch is gone and its work has landed, the branch's upstream status row shows a merge icon and says where the work went, instead of **Missing upstream branch on GitHub** (or **Missing upstream branch** for a remote without a known provider). For example, the row reads **Merged via Pull Request #12**, **Branch Merged into origin/main**, or **Branch Likely Merged into origin/main**. When the work is merged into your local copy of the target but not yet into the remote branch, the row reads **Branch Merged Locally into origin/main** or **Branch Likely Merged Locally into origin/main**.

The **Branches** and **Commits** views, and branches under **Branches** in the **Repositories** view, show this row only while the branch's tip is the commit that landed. The row needs a connected hosting integration and the view's pull request settings turned on, even for a branch that was merged without a pull request.

From that row you can:

- Select **Delete Branch...** to delete the branch, or **Delete Worktree...** when the branch is checked out in another worktree.
- Select **Switch Branch...** to move off the branch first.

A merged pull request listed under a branch that landed through that pull request offers the same **Delete Branch...** or **Delete Worktree...**, unless the branch is the current branch. The confirmation step says why the delete is safe, such as *Pull request #12 was merged* or *Its changes are in 'origin/main' (likely squash or rebase merged)*. GitLens turns on **Force** for you only when the branch landed through a merged pull request.

On a landed branch's row, inline actions such as **Publish Branch**, **Push**, and **Create Pull Request...** no longer appear. They stay in the branch's context menu.

***

## Remotes View

<figure>
  <img src="/wp-content/uploads/gl-remotes-view-01-v3@2x.png" class="help-center-img img-bordered" alt="GitLens Remotes view with two remotes: origin, expanded to show its GitHub provider icon, the gitkraken/Playground2026 repository and its remote branches with their last-commit dates, and a self-hosted enterprise remote below it">
</figure>

A [customizable](/gitlens/gitlens-settings/#remotes-view-settings) view to visualize, explore, and manage Git remotes and remote branches.

The **Remotes** view lists all remotes and their remote branches. It includes:

- A toggle to switch between list or tree layout for branches
- A toggle to change file layout: list, tree, or auto
- A toggle to connect to supported remote providers for enhanced integration with pull requests, issues, avatars, and more

***

## Stashes View

<figure>
  <img src="/wp-content/uploads/stashes-view.png" class="help-center-img img-bordered" alt="GitLens Stashes view">
</figure>

A [customizable](/gitlens/gitlens-settings/#stashes-view-settings) view to visualize, explore, and manage Git stashes.

The **Stashes** view lists all stashes and includes:

- A toggle to change file layout: list, tree, or auto

***

## Tags View

<figure>
  <img src="/wp-content/uploads/tags-view.png" class="help-center-img img-bordered" alt="GitLens Tags view">
</figure>

A [customizable](/gitlens/gitlens-settings/#tags-view-settings) view to visualize, explore, and manage Git tags.

The **Tags** view lists all tags and includes:

- A toggle to switch tag layout: list or tree
- A toggle to change file layout: list, tree, or auto
- **Push Tag...** on a tag, or **Push Tags...** when you select several tags, to push tags to a remote. These actions appear when the repository has a remote.

When you push tags, GitLens asks you to choose a remote if the repository has more than one. The confirmation step includes a **Force** option that overwrites a tag that already exists on the remote. You can also push tags from the **GitLens: Git Command Palette** command by selecting **Tag** and then **Push Tags**.

***

## Launchpad View `PRO`

<figure>
  <img src="/wp-content/uploads/gl-launchpad-view-experimental.png" class="help-center-img img-bordered" alt="The Launchpad view with its pull request groups Blocked, Requires Follow-up, Needs Your Review, Waiting for Review, Draft, and Other; Waiting for Review and Draft are expanded to show one pull request each">
</figure>

The **Launchpad** view lists your pull requests as a tree in the sidebar. You can view pull request details and act on a pull request directly from the view.

The view is hidden by default. To open it, run `GitLens: Show Launchpad View` from the Command Palette.

To start work on one of your issues from the view, select **Start Work on an Issue...** in the view's title bar. It opens [Start Work](/gitlens/gl-features-pull-requests-and-collaboration/#start-work-pro), which needs a connected issue integration.

***

## Workspaces

Workspaces group several repositories so you can open and manage them together. A Workspace can include local repositories or GitKraken Workspaces, which are cloud-hosted repositories or repositories managed through GitKraken services.

To open Workspaces, run **GitLens: Show Cloud Workspaces View** from the Command Palette. The **Cloud Workspaces** view opens in the GitLens sidebar.

> Note: Using cloud Workspaces requires a GitKraken account. Sharing cloud Workspaces requires a trial or paid subscription.

<figure>
  <img src="/wp-content/uploads/gl-workspaces-sidebar.png" class="help-center-img img-bordered" alt="GitLens Workspaces in the sidebar">
</figure>

### Creating a Workspace

Click the **+** icon next to GitKraken Workspaces to create a new Workspace. Enter a name and description, and optionally connect a provider.

<figure>
  <img src="/wp-content/uploads/gl-create-workspace.png" class="help-center-img img-bordered" alt="Create a GitLens Workspace">
</figure>

### Adding Repositories

Add repositories to your Workspace using the **+** icon under the Workspace tab. Click the Refresh icon to sync updates.

<figure>
  <img src="/wp-content/uploads/gl-add-repo-to-workspace.png" class="help-center-img img-bordered" alt="Add a repository to a Workspace">
</figure>

### Locating Repositories

To find a repository's location on disk, click **Locate Repositories...** (pin icon). Select a parent folder, and GitLens scans it for repositories.

<figure>
  <img src="/wp-content/uploads/gl-locate-repo-in-workspace.png" class="help-center-img img-bordered" alt="Locate a repo in a Workspace">
</figure>

### Opening Repositories

To open a repository, click the **Open Repository in New Window** icon. 

> Pro Tip: Hold <kbd>Alt/⌥</kbd> while clicking to open in the current window.

<figure>
  <img src="/wp-content/uploads/gl-open-as-vscode-workspace.png" class="help-center-img img-bordered" alt="Open Workspace repository in VS Code">
</figure>

### Removing Repositories

Right-click a repository and choose **Remove from Workspace...** to remove it.

<figure>
  <img src="/wp-content/uploads/gl-remove-repo-from-wrokspace.png" class="help-center-img img-bordered" alt="Remove repository from Workspace">
</figure>

### Converting to Cloud Workspaces

You can convert a local Workspace when all of its repositories are hosted on GitHub and you are signed in. To convert it:

1. Click **Convert to Cloud Workspace...**.
2. Add a name and description.
3. Press <kbd>Enter</kbd> to create the Cloud Workspace.

Your Workspace is then available across GitKraken tools.

<figure>
  <img src="/wp-content/uploads/gl-convert-workspace-to-cloud.png" class="help-center-img img-bordered" alt="Convert local Workspace to GitKraken Cloud">
</figure>

### Workspace Indicators and Colors

Workspace status indicators use symbols and colors, such as a green **O** for the currently open Workspace.

<figure>
  <img src="/wp-content/uploads/gl-workspace-indicators-01-v3@2x.png" class="help-center-img img-bordered" alt="The Cloud Workspaces view filtered to Playground2026: under Current Window the repository is listed, and in the Demo2026 workspace the same repository is drawn in green with a green dot at the end of its row — the indicator for the repository open in the current window">
</figure>

### Workspace Linking

You can link a GitKraken Workspace to a VS Code workspace.

<figure>
  <img src="/wp-content/uploads/gl-create-vs-workspace-from-gl.png" class="help-center-img img-bordered" alt="Create a VS Code Workspace from GitKraken">
</figure>

Linked VS Code workspaces can be opened from their cloud counterpart using **Open VS Code Workspace in New Window...** (hold <kbd>Alt/⌥</kbd> to open in the current window).

When you add repositories to a GitKraken Workspace, GitLens can add them to its linked VS Code workspace automatically. You choose the auto-add behavior when you create the workspace, and you can change it later with the **Change Linked Workspace Auto-Add Behavior...** command.

<figure>
  <img src="/wp-content/uploads/gl-link-repositories-in-workspaces.png" class="help-center-img img-bordered" alt="Link repositories to VS Code workspace">
</figure>

To manually add repositories, use the **Add Repositories from Linked Workspace...** command.


***

## Worktrees View

<figure>
  <img src="/wp-content/uploads/gl-worktrees-view-01-v2@2x.png" class="help-center-img img-bordered" alt="GitLens Worktrees view">
</figure>

A [customizable](/gitlens/gitlens-settings/#worktrees-view-settings) view to create, view, and manage [Git worktrees](https://www.gitkraken.com/learn/git/git-worktree). With worktrees, you can check out several branches of the same repository at once, so you can develop or test in parallel without switching branches.

### Create a Worktree

Select **Create Worktree...** to create a worktree. The confirmation step includes two groups of options:

- **Location**: Select **Root Folder…** to choose a different root folder for worktrees, or **Specific Folder…** to create the worktree directly in an exact folder instead of under the root.
- **After Creating**: Choose **Open in New Window**, **Open in Current Window**, **Add to Workspace**, or **Don't Open**.

Your **After Creating** choice updates the `gitlens.worktrees.openAfterCreate` setting, so GitLens uses it as the default the next time you create a worktree.

### Worktree Actions

Right-click a worktree in the Worktrees view to run these actions:

- **Start Agent Session...**: Starts a coding agent session in the worktree. GitLens uses your default agent from `gitlens.ai.defaultAgent`, or asks you to choose an agent if no default is set. To save the agent you choose as your default, select **Always use this agent** in the list first. Command-line agents open in a terminal in the worktree's folder.
- **Start Agent Session With...**: Asks you to choose the agent to start in the worktree.
- **Resume Agent Session...**: Opens a list of agent sessions you can resume.
- **Run Task on Worktree...**: Runs a VS Code task in the worktree's folder.

The agent session actions appear when GitLens AI features are enabled.

When you select **Run Task on Worktree...**, the list shows your recent tasks and the tasks defined in your workspace first. Select **All Tasks...** to see every available task. To set a default task, select the checkmark next to a task. The **Run Default Task** button on Working Changes rows in the Commit Graph runs the default task.

When the branch of a worktree other than the main one has landed through a merged pull request, that pull request, listed under the worktree, offers **Delete Worktree...**. The action does not appear for the worktree open in the current window. The confirmation step shows why the delete is safe. For more, see [Branches Whose Work Has Landed](/gitlens/side-bar/#branches-whose-work-has-landed).

***

## Contributors View

<figure>
  <img src="/wp-content/uploads/gl-contributors-view-01-v2@2x.png" class="help-center-img img-bordered" alt="GitLens Contributors view">
</figure>

A hidden by default, [customizable](/gitlens/gitlens-settings/#contributors-view-settings) view to explore repository contributors.

The **Contributors** view lists all contributors and includes:

- A toggle to change file layout: list, tree, or auto

***

## Search & Compare View

<figure>
  <img src="/wp-content/uploads/search-and-compare-view.png" class="help-center-img img-bordered" alt="GitLens Search and Compare view">
</figure>

A hidden by default, [customizable](/gitlens/gitlens-settings/#search-and-compare-view-settings) view to search commit history or compare branches, tags, commits, and more.

The **Search & Compare** view displays pinnable results from search or comparison operations. It includes:

- A toggle to retain previous results
- A toggle to change file layout: list, tree, or auto

### Pinnable Search

Search commits by message, author, committer, file, ID, patch, or natural language query. AI-powered natural language search converts plain English queries into structured Git search operators, so you can search for commits by describing what you are looking for. Time-based search operators are also available for filtering by date ranges. If GitLens cannot build a search from your description, it shows the reason and returns you to the search box with your description intact, so you can reword it. The Commit Graph search box offers more help, such as broader alternatives when a natural language search finds nothing and a **Match literally** option when a pattern is not a valid regular expression. For details, see [Rich Commit Search](/gitlens/gl-commit-graph/#rich-commit-search).

Search using:

- **Search Commits**:
  - `<message>` — message match
  - `-message:<message>` — excludes commits whose message contains the term. You cannot combine `message:` and `-message:` in the same query.
  - `author:<author>` or `@:<author>` — author match
  - `committer:<committer>` — committer match. Use `committer:@me` to match commits where you are the committer.
  - `commit:<sha>` or `#:<sha>` — commit SHA
  - `file:<glob>` or `?:<glob>` — filename pattern
  - `change:<pattern>` or `~:<pattern>` — patch content match
  - `type:merge` (or `is:merge`) — merge commits only
- **Show File History**
- **Quick Show Commit**

### Pinnable Comparison

Compare any two references:

- **Behind** — commits missing from the target branch
- **Ahead** — commits unique to the target branch
- **Number of files changed** — file diffs between the two references

Comparison commands include:

- **Compare with Upstream**
- **Compare Working Tree to Here**
- **Compare to/from HEAD**
- **Compare with Selected**
- **Compare Working Tree to Common Base**

You can use checkboxes next to files to track review progress.

Clicking a file in the results opens its changes (diff) by default. To open the working file at its first changed line instead, turn off the [`gitlens.views.searchAndCompare.files.openDiffOnClick`](/gitlens/gitlens-settings/#search-and-compare-view-settings) setting. If the file no longer exists in your working tree, GitLens opens the revision that has it.

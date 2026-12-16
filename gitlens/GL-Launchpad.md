---
title: Launchpad in GitLens
description: "GitLens Launchpad groups your pull requests from GitHub, GitLab, Bitbucket, and Azure DevOps by status, so you can pin, snooze, or merge them in VS Code."
post_date: "2025-05-30 15:46:16"
post_excerpt: "GitLens Launchpad groups your pull requests from GitHub, GitLab, Bitbucket, and Azure DevOps by status, so you can pin, snooze, or merge them in VS Code."
product: GitLens
feature: Launchpad
content_type: how-to
audience: developer
plan_required: [Pro]
os_support: [Windows, macOS, Linux]
git_hosts: [github, github-enterprise, gitlab, gitlab-self-managed, bitbucket, bitbucket-data-center, azure-devops, azure-devops-server]
integrations: [github, github-enterprise, gitlab, gitlab-self-managed, bitbucket, bitbucket-data-center, azure-devops, azure-devops-server]
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [launchpad, pull-requests, code-review, pin, snooze]
taxonomy:
    category: gitlens
last_updated: 2026-12

custom_fields:
    nav_category: "gl-popular-features"
    nav_label: "Launchpad"
    nav_order: 20
    nav_parent: "gl-popular-features"
    page_type: "content"
    card_icon: "layout-dashboard"
    card_color: "amber"
    card_description: "Use GitLens Launchpad to organize and prioritize pull requests in VS Code"
    home_group: "features"
    home_order: 50
    rank_math_description: "GitLens Launchpad groups your pull requests from GitHub, GitLab, Bitbucket, and Azure DevOps by status, so you can pin, snooze, or merge them in VS Code."
---

<kbd>Last updated: December 2026</kbd>

## Launchpad <code>PRO</code>

Use the GitLens Launchpad to see your pull requests grouped by status, so you can identify bottlenecks, prioritize work, and act on each pull request.

<figure>
  <img src="/wp-content/uploads/gl-launchpad-quickpick.png" class="help-center-img img-bordered" alt="The Launchpad quick pick with pull requests grouped by status" />
  <figcaption style="text-align: center; color: #888">GitLens Launchpad pull request overview</figcaption>
</figure>

---

### Open the Launchpad

1. Open the Command Palette (<kbd>Ctrl/⌘ + Shift + P</kbd>).
2. Search for **GitLens: Open Launchpad**, or select **Pull Request** from the status bar in VS Code.

To learn more about Launchpad, open the GitLens **Welcome** view, which includes a Launchpad and Worktrees step. Select any of these to open it:

- **Click to learn more about Launchpad**, when Launchpad asks you to connect an integration
- The **What is this?** icon in the Launchpad status bar tooltip
- **Learn about Launchpad...** in the Launchpad view

<figure>
  <img src="/wp-content/uploads/gl-access-launchpad.gif" class="help-center-img img-bordered" alt="Opening the Launchpad from the Command Palette in VS Code" />
  <figcaption style="text-align: center; color: #888">Accessing the Launchpad</figcaption>
</figure>

---

### Review Pull Requests

The Launchpad shows your pull requests from your connected integrations, grouped by status. The groups include:

- **Ready to Merge**
- **Blocked**
- **Requires Follow-up**
- **Needs Your Review**
- **Waiting for Review**
- **In Merge Queue**
- **Draft**
- **Snoozed**

Select a pull request to:

- View detailed information
- Open it in a browser
- Merge it (if ready)
- Rebase its stack with **Rebase Stack...**, for a GitHub stacked pull request
- Switch to the branch or worktree

After you merge a pull request with **Merge...**, GitLens offers to delete its local branch if the branch's tip still matches the pull request's head. The message reads, for example, *Pull request #12 was merged. Do you want to delete the local branch 'feature/login'?* Select **Delete Branch**, or **Delete Worktree** when the branch is checked out in a worktree other than the main one. For a GitHub stacked pull request, GitLens can offer **Delete Branches** for the local branches of the merged layers. It skips any branch checked out in the main worktree or in a worktree open in the current VS Code window. The same offer follows a merge from the Commit Graph, unless the pull request's branch is your current branch. To stop these offers, select **Don't Show Again**, which sets `suppressPullRequestMergedCleanupPrompt` in `gitlens.advanced.messages`.

To find a pull request that is not in your list, select **Search for Pull Request...** and enter a term. Launchpad matches the term against pull request titles and descriptions. You can also paste a pull request URL to act on that pull request.

To start work on one of your issues instead, select **Start Work on an Issue…**, listed below **Search for Pull Request...**. It opens the [Start Work](/gitlens/gl-features-pull-requests-and-collaboration/#start-work-pro) issue picker inside Launchpad, so you can create a branch or worktree from the issue. You can also start work from these places:

- **Start Work on an Issue...** in the title bar of the **Launchpad** view
- The **Launchpad** button (rocket icon) in the Commit Graph header, which opens a menu with a **Needs you** summary of your pull requests, **Open Launchpad**, and a **Start** group: **Start Work on an Issue…**, **Start Review on a PR…**, **Create Branch…**, **Create Worktree…**, and **Apply / Pop Stash…**

Start Work needs a connected GitHub, GitHub Enterprise, GitLab, GitLab Self-Hosted, Azure DevOps, Azure DevOps Server, Bitbucket, Jira, or Linear integration.

<figure>
  <img src="/wp-content/uploads/gl-view-pull-request.png" class="help-center-img img-bordered" alt="Pull request details in the Launchpad" />
  <figcaption style="text-align: center; color: #888">Viewing pull request details</figcaption>
</figure>

#### Pull Requests in a GitHub Merge Queue

If a repository on GitHub.com merges through a merge queue, Launchpad shows where each pull request stands in the queue:

- A pull request waiting in the queue appears under **In Merge Queue**, with its queue status, such as *#1 in the merge queue, checks running*.
- A pull request that is failing in the queue, or that the queue just removed after a failed run, appears under **Blocked** as **Failing in Merge Queue**.
- When the base branch requires a merge queue, **Add to Merge Queue...** replaces **Merge...** for a pull request that is ready to merge.
- To take a pull request out of the queue, select it and then select **Remove from Merge Queue...**. The pull request loses its place in the queue.

<figure>
  <img src="/wp-content/uploads/gl-launchpad-merge-queue-01-v2@2x.png" class="help-center-img img-bordered" alt="Launchpad open on a queued pull request, Add a release checklist #13, whose status reads &quot;#1 in the merge queue, checks running&quot;, with Remove from Merge Queue... (Will remove this pull request from the merge queue, losing its place) among its actions." />
  <figcaption style="text-align: center; color: #888">Removing a queued pull request from the merge queue</figcaption>
</figure>

GitLens supports merge queues on GitHub.com only, not on GitHub Enterprise. For details, see [GitHub Merge Queue](/gitlens/gl-integrations/#github-merge-queue).

---

### Pin or Snooze Pull Requests

Pin or snooze a pull request to move it to its own group:

- **Pin**: Select the pin icon <i class="fa-solid fa-thumbtack"></i> to move a pull request to the **Pinned** group.
- **Snooze**: Select the snooze icon <i class="fa-solid fa-snooze"></i> to move a pull request to the **Snoozed** group.
- **Unpin or unsnooze**: Select the same icon again.

<figure>
  <img src="/wp-content/uploads/gl-launchpad-pin-or-snooze.png" class="help-center-img img-bordered" alt="Pinning or snoozing pull requests in the Launchpad" />
  <figcaption style="text-align: center; color: #888">Pinning and snoozing pull requests</figcaption>
</figure>

---

### Availability

- Supported for pull requests on **GitHub**, **GitHub Enterprise**, **GitLab**, **GitLab Self-Hosted**, **Azure DevOps**, **Azure DevOps Server**, **Bitbucket**, and **Bitbucket Data Center**. Connect the [integration for your provider](/gitlens/gl-integrations/) to use Launchpad. **Search for Pull Request...** searches every connected provider.
- Launchpad places items that require immediate action at the top.
- Launchpad requires a **Pro subscription tier or higher**.
---
title: Integration and Link Features in GitLens
description: "Connect GitLens to GitHub, GitLab, their self-hosted editions, or Jira for richer autolinks and hovers, and share Deep Links to commits, files, and comparisons."
post_date: "2026-11-09 20:25:21"
post_excerpt: "Connect GitLens to GitHub, GitLab, their self-hosted editions, or Jira for richer autolinks and hovers, and share Deep Links to commits, files, and comparisons."
product: GitLens
feature: Integrations
content_type: reference
audience: developer
plan_required: [Community]
os_support: [Windows, macOS, Linux]
git_hosts: [github, github-enterprise, gitlab, gitlab-self-managed, bitbucket, azure-devops, gerrit, gitea]
integrations: [github, github-enterprise, gitlab, gitlab-self-managed, bitbucket, azure-devops, jira, jira-data-center, trello]
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [integrations, remote-providers, jira, autolinks, terminal-links, deep-links]
taxonomy:
  category: gitlens
last_updated: 2026-12
custom_fields:
    nav_category: "gitlens-features"
    nav_label: "Integrations and Links"
    nav_order: 60
    nav_parent: "gitlens-features"
    page_type: "content"
    card_icon: "link"
    card_color: "red"
    card_description: "Remote provider, GitHub Enterprise Server, GitLab Self-Managed, and Jira integrations, plus autolinks, terminal links, and deep links"
    rank_math_description: "Connect GitLens to GitHub, GitLab, their self-hosted editions, or Jira for richer autolinks and hovers, and share Deep Links to commits, files, and comparisons."
---
<kbd>Last updated: December 2026</kbd>

GitLens turns issue and pull request references in your commits into links, and connecting GitHub, GitLab, GitHub Enterprise Server, GitLab Self-Managed, or Jira adds richer hovers and autolinks. In the integrated terminal, GitLens makes Git references clickable, and Deep Links point teammates to repositories, files, and comparisons.

Features marked with <span style="color: #888;">`PRO`</span> require a [trial or paid plan](https://www.gitkraken.com/gitlens/pricing?source=help_center&product=gitlens) for use on privately hosted repositories.

***

## Remote Provider Integrations

For workflows and examples, see [Integrations](/gitlens/gl-integrations/).

GitLens integrates with remote providers including GitHub, GitHub Enterprise, GitLab, Gitea, Gerrit, Bitbucket, Bitbucket Server, and Azure DevOps. You can also define [custom remote providers](/gitlens/gitlens-settings/#remote-provider-integration-settings) or [remote providers with custom domains](/gitlens/gitlens-settings/#remote-provider-integration-settings).

Basic integrations offer issue and pull request autolinking. Richer integrations, like GitHub or GitLab, include:

- Launchpad support
- Rich hover information for autolinks
- Pull request association with branches and commits
- Avatars for authors and commenters

These integrations also add commands to open or copy URLs for files, commits, branches, and repositories:

- **Open File from Remote** (`gitlens.openFileFromRemote`) — Open a local file from a URL on a remote provider
- **Open File at Revision from Remote** (`gitlens.openRevisionFromRemote`) — Open the specific file revision referenced by a remote URL, rather than the working copy
- **Open File on Remote** (`gitlens.openFileOnRemote`) — Open a file or revision on the remote provider
- **Copy Remote File URL** (`gitlens.copyRemoteFileUrlToClipboard`) — Copy the URL of a file or revision
- **Open File on Remote From...** (`gitlens.openFileOnRemoteFrom`) — Open a file or revision from a specific branch or tag
- **Copy Remote File URL From...** (`gitlens.copyRemoteFileUrlFrom`) — Copy the URL from a specific branch or tag
- **Open Commit on Remote** (`gitlens.openCommitOnRemote`) — Open a commit
- **Copy Remote Commit URL** (`gitlens.copyRemoteCommitUrl`) — Copy the commit URL
- **Open Branch on Remote** (`gitlens.openBranchOnRemote`) — Open a branch
- **Copy Remote Branch URL** (`gitlens.copyRemoteBranchUrl`) — Copy the branch URL
- **Open Branches on Remote** (`gitlens.openBranchesOnRemote`) — Open the branches view
- **Copy Remote Branches URL** (`gitlens.copyRemoteBranchesUrl`) — Copy the branches view URL
- **Open Comparison on Remote** (`gitlens.openComparisonOnRemote`) — Open a comparison view
- **Copy Remote Comparison URL** (`gitlens.copyRemoteComparisonUrl`) — Copy the comparison view URL
- **Open Pull Request on Remote** (`gitlens.openPullRequestOnRemote`) — Open a pull request
- **Copy Pull Request URL** (`gitlens.copyRemotePullRequestUrl`) — Copy the pull request URL
- **Open Repository on Remote** (`gitlens.openRepoOnRemote`) — Open the repository
- **Copy Remote Repository URL** (`gitlens.copyRemoteRepositoryUrl`) — Copy the repository URL

When you open or copy a link in a repository where GitLens recognizes none of the remotes, GitLens asks what runs on the host, such as **GitHub Enterprise Server** or **Gitea or Forgejo**. It also asks when you open or copy a link for a specific remote whose host it does not recognize, or run **Create Pull Request on Remote** for one. It saves a `gitlens.remotes` rule for the host and, once it picks the rule up, finishes the command. You can also run **GitLens: Set Up Remote Provider...** from the Command Palette in a trusted workspace that has remotes. For the steps, see [Set Up an Unrecognized Remote Host](/gitlens/gl-integrations/#set-up-an-unrecognized-remote-host).

### Connecting the GitHub and GitLab Integration

The GitHub and GitLab integrations connect through your GitKraken account at [gitkraken.dev](https://gitkraken.dev/settings/integrations?source=help_center&product=gitlens).

To connect an integration:

1. Open the Command Palette (<kbd>Ctrl/⌘ + Shift + P</kbd>).
2. Run `GitLens: Manage Integrations...`.

Or select the account button (your avatar and plan) in the Commit Graph header, then select the **Integrations** row (or **Set up integrations** if none are connected) to open the integrations settings in GitLens Settings.

<figure>
  <img src="/wp-content/uploads/gl-connect-remote-integration-01-v4@2x.png" srcset="/wp-content/uploads/gl-connect-remote-integration-01-v4@2x.png" alt="The Commit Graph header's account button with its menu open and the Integrations row ringed, a row of provider icons that opens GitLens Settings > Integrations." class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">Open your integrations from the Commit Graph account menu</figcaption>
</figure>

If you are not signed in yet, GitLens asks you to sign in to your GitKraken account. Then select **Connect with GitHub** or **Connect with GitLab**, and follow the sign-in steps. You can connect more than one integration.

To finish, select **Complete Setup** to return to VS Code and start using the integrations.

<figure>
  <img src="/wp-content/uploads/gl-connect-remote-integration-manager.png" alt="The GitKraken integrations page with Connect buttons for GitLab, Azure DevOps, Bitbucket, Jira Cloud and Trello and a Complete Setup button" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">Manage your connected integrations</figcaption>
</figure>

> **Warning:** On the Community plan, integrations offer basic functionality only.

***

## GitHub Enterprise Server and GitLab Self-Managed Integration `PRO`

For workflows and examples, see [Integrations](/gitlens/gl-integrations/).

GitLens Pro offers a richer integration with GitHub Enterprise Server and GitLab Self-Managed.

After you connect, autolink hovers show more context: your GitHub Enterprise Server or GitLab Self-Managed avatar, links to related pull requests, and a summary of pull request or issue details. The side bar views for commits and branches show the same information.

<figure>
  <img src="/wp-content/uploads/gl-gitlab-github-integration-01-v4@2x.png" alt="The Commit Graph with the pull-request hover card open over the #7 badge of the fixture/code-suggest-demo branch pill: the pull request's title &quot;fix: add types and config to rate limiter&quot;, its number, who opened it and when it was last updated — metadata supplied by the connected GitHub integration" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">Enhanced hover integration with GitHub Enterprise and GitLab Self-Managed</figcaption>
</figure>

### Connecting GitHub Enterprise Server or GitLab Self-Managed

To connect either integration, let GitLens add the `gitlens.remotes` rule for you, or add it yourself.

To let GitLens add the rule:

1. Open or copy a link on the remote, or run **GitLens: Set Up Remote Provider...** from the Command Palette.
2. If GitLens asks, choose the remote to set up. Then choose **GitHub Enterprise Server** or **GitLab Self-Managed**. For an SSH host alias, select **It's a Real Host Name...** first.
3. In the confirmation message, select **Connect to GitHub Enterprise Server...** or **Connect to GitLab Self-Managed...**.

For details, see [Set Up an Unrecognized Remote Host](/gitlens/gl-integrations/#set-up-an-unrecognized-remote-host).

To add the rule yourself:

1. Open `settings.json`:
   - Use the Command Palette (<kbd>Ctrl/⌘ + Shift + P</kbd>) > **Preferences: Open User Settings (JSON)**

2. Add a `gitlens.remotes` entry specifying the domain and type:

```json
"gitlens.remotes": [{ "domain": "git.corporate-url.com", "type": "GitHub" }]
```

Or

```json
"gitlens.remotes": [{ "domain": "git.corporate-url.com", "type": "GitLab" }]
```

3. Open a repository from GitHub Enterprise Server or GitLab Self-Managed in VS Code.
4. Go to the [Remotes View](/gitlens/side-bar/#remotes-view).
5. Select <i class="fa-solid fa-plug"></i> **Connect to Remote**.
   - If this option is missing, verify the format in your `settings.json` matches the example above.

<figure>
  <img src="/wp-content/uploads/gl-connect-to-remote-ghe-01-v3@2x.png" alt="GitLens Remotes sidebar view listing repository remotes with the Connect to Remote action icon for linking a self-hosted provider" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">Connect to a GitHub Enterprise or GitLab Self-Managed instance</figcaption>
</figure>

6. Provide a Personal Access Token (PAT) with the required scopes when prompted, and press **Enter** to complete the connection.

***

## Jira Integration `PRO`

For workflows and examples, see [Integrations](/gitlens/gl-integrations/).

Connect the Jira Integration through your GitKraken Account to get Jira [autolinks](#autolinks) wherever GitLens shows autolinks. After you connect, GitLens turns Jira issue keys (for example, `ABC-123`) in commit messages into clickable links.

<figure>
  <img src="/wp-content/uploads/gl-jira-integration.png" alt="A GitLens commit hover in which the Jira issue key HC-132 is autolinked, with the linked issue Add Jira integration and when it was opened" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">Jira autolinks in commit messages</figcaption>
</figure>

> **Warning:** This feature is only available for Pro subscription tiers or higher.

To connect the integration:

1. Open the GitLens Settings editor (run _GitLens: Open Settings_ from the Command Palette).
2. Select **Cloud Integrations** under **Integrations** in the GitLens Settings navigation. Each provider has a card. A provider you have not connected shows **Connect**, and a connected one shows **Connected** and **Manage**.

<figure>
  <img src="/wp-content/uploads/gl-cloud-integrations-01-v6@2x.png" alt="GitLens Settings open on Cloud Integrations, with GitHub, Azure DevOps, Bitbucket, Jira and Linear connected and Connect buttons for GitHub Enterprise, GitLab, GitLab Self-Hosted, Azure DevOps Server, Bitbucket Data Center, Jira Data Center, Trello and Asana" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">Cloud Integrations in GitLens Settings, shown here with Jira already connected</figcaption>
</figure>

3. Select **Connect** on the **Jira** card, and authorize access to your Atlassian Account.

Or connect Jira from your [Integration Settings](https://gitkraken.dev/settings/integrations?source=help_center&product=gitlens) on gitkraken.dev in a browser.

You can also connect **Trello** and **Asana** (both Pro integrations) from the same **Cloud Integrations** list. Select **Connect** on the card and finish connecting on gitkraken.dev in your browser. After Trello or Asana is connected, branches associated with a Trello card or an Asana task show it on their Commit Graph pills. GitLens does not create autolinks for Trello cards or Asana tasks, and it does not list them in Start Work or Launchpad.

To connect a self-hosted Jira (Jira Data Center or Jira Server), select **Connect** on the **Jira Data Center** card in the same list. Like the other self-hosted integrations, Jira Data Center is a Pro integration connected through your GitKraken Account. Each Jira host is its own connection. Instances served under a context path, such as `https://jira.example.com/jira`, are supported.

A connected Jira Data Center instance:

- Shows the issues associated with a branch.
- Autolinks its projects' issue keys (for example, `ABC-123`) in commit messages and branch names to the issue on your instance.

Start Work and the Commit Graph's issue tracker picker do not list Jira Data Center issues yet.

***

## Autolinks

Use autolinks to turn external references in commit messages, such as Jira issues or Zendesk tickets, into clickable links.

<figure>
  <img src="/wp-content/uploads/gl-autolinks-01-v4@2x.png" alt="Commit details in the GitLens Inspect view for a commit whose message ends in &quot;Closes #7&quot;: the #7 reference is a link, and the Autolinks section below the message shows the #7 chip with its hover popover naming the open pull request &quot;fix: add types and config to rate limiter&quot;" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">Example of autolinks in commit messages</figcaption>
</figure>

***

## Terminal Links

<figure>
  <img src="/wp-content/uploads/gl-terminal-links-01-v3@2x.png" alt="The integrated terminal showing git log --oneline output, with the pointer on the first commit's SHA: GitLens underlines it as a link and shows the &quot;Show Commit (ctrl + click)&quot; hover" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">Autolinks in the integrated terminal</figcaption>
</figure>

Terminal links make Git references in the integrated terminal clickable. You can turn them on or off for:

- [Branches, tags, and commit ranges](/gitlens/gitlens-settings/#terminal-links-settings): Explore their commit history.
- [Individual commits](/gitlens/gitlens-settings/#terminal-links-settings): Review commit details and take further action.

***

## Deep Links

Deep Links are URLs that open specific GitLens resources. Share them to point teammates directly to repositories, files, comparisons, and more. You can copy Deep Links to these resources:

- **Search & Compare** — Link to comparisons in the [Search & Compare view](/gitlens/side-bar/#search-compare-view). Right-click a comparison, hover over _Share_, and select _Copy Link to Comparison_.
- **GitKraken Workspaces** — Link to a [GitKraken Workspace](/gitlens/side-bar/#workspaces). Right-click a Workspace, hover over _Share_, and select _Copy Link to Workspace_.
- **Commit Graph** — Link to remote repositories, commits, branches, and tags in the [Commit Graph](/gitlens/gl-features-commit-graph-and-history/#commit-graph). Right-click the resource, hover over _Share_, and select _Copy Link to <resource>_.
- **Files or Lines** — Link to specific files or lines of code. Select the lines, right-click the line numbers, hover over _Share_, and select _Copy Link to Code_. To link to the whole file, select _Copy Link to File_ instead. In GitLens views, right-click a file, hover over _Share_, and select _Copy Link to File_.
- **Cloud Patches** — Link to a [Cloud Patch](/gitlens/gl-features-pull-requests-and-collaboration/#cloud-patches-preview). After generating a Cloud Patch, click _Copy Link_ from the success prompt.

<figure>
  <img src="/wp-content/uploads/gl-deep-link-example.gif" alt="Animation that starts in the Commit Graph in VS Code and shows a GitLens deep link being generated and used" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">Example of generating and using Deep Links</figcaption>
</figure>

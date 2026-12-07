---
title: Orchestrating Complex Git Operations in GitLens
description: "When a long-running branch needs a rebase and fixes from other branches, use the GitLens Rebase Editor, cherry-pick, and Cloud Patches."
post_date: "2025-12-29 17:29:18"
post_excerpt: "When a long-running branch needs a rebase and fixes from other branches, use the GitLens Rebase Editor, cherry-pick, and Cloud Patches."
product: GitLens
feature: Workflows
content_type: concept
audience: developer
plan_required: [all]
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-01
llms_include: true
tags: [rebase, rebase-editor, cherry-pick, commit-graph, cloud-patches, mcp]
taxonomy:
  category: gitlens
last_updated: 2026-01
custom_fields:
    nav_category: "gl-enhance-your-workflows"
    nav_label: "Orchestrating Complex Git Operations"
    nav_order: 30
    nav_parent: "gl-enhance-your-workflows"
    page_type: "content"
    card_icon: "git-merge"
    card_color: "blue"
    card_description: "Apply Git intelligence and AI-aware context to manage complex history safely"
    rank_math_description: "When a long-running branch needs a rebase and fixes from other branches, use the GitLens Rebase Editor, cherry-pick, and Cloud Patches."
---

<kbd>Last updated: January 2026</kbd>

Rebase a long-running branch and cherry-pick targeted fixes from the GitLens Commit Graph, while GitKraken MCP gives your AI assistant context about your repository.

**Level:** Advanced Developers
**Primary Goal:** Apply Git intelligence and AI-aware context to manage complex history safely

## When to use this workflow

Use this workflow when you are:

- Managing long-lived or high-risk branches

- Performing complex interactive rebases-

- Pulling targeted fixes across branches

- Coordinating advanced workflows with AI assistance

## Real-world scenario

You are resolving a production issue that requires rebasing a long-running branch, pulling in specific fixes from other branches, and collaborating across teams.

## How GitLens helps (in practice)

You start by using **GitKraken MCP**, which provides Git-aware context to AI assistants so they can reason accurately about your repository, including commits, branches, pull requests, and issues.

<figure>
  <img src="/wp-content/uploads/workflows-3-orchestrate-git-mcp.png" class="help-center-img img-bordered" alt="A screenshot of the GitKraken MCP server using the git_branch tool within the VS Code chat panel" />
  <figcaption style="text-align: center; color: #888">GitKraken MCP</figcaption>
</figure>

With this intelligence in place, you open the **Commit Graph** and launch the enhanced **Rebase Editor** directly from the graph. The Rebase Editor uses Git intelligence to detect potential conflicts before the rebase begins and displays clear rebase state indicators across GitLens so you always know where you are. Inside the editor, you perform bulk operations such as squashing, reordering, or editing commits using full keyboard navigation, and you can switch to the raw rebase todo file when you need fine-grained control. When a specific fix is required from another branch, you right-click the exact commit in the Commit Graph and **cherry-pick** it, avoiding manual hash copying or terminal commands. To share work-in-progress changes without opening a pull request, you create a **Cloud Patch** from GitLens, which packages your changes so teammates can review or apply them without branch friction.

<figure>
  <img src="/wp-content/uploads/workflows-3-orchestrate-git-cloud-patch.png" class="help-center-img img-bordered" alt="A screenshot of the Cloud Patch Panel in GitLens" />
  <figcaption style="text-align: center; color: #888">Cloud Patches</figcaption>
</figure>

GitLens combines Git intelligence and AI-aware workflows to give you confidence when operating on complex history.

## Key GitLens features used

- [GitKraken MCP (Git-aware AI context)](https://help.gitkraken.com/mcp/mcp-getting-started/)

- [Commit Graph (advanced history visualization)](https://help.gitkraken.com/gitlens/gl-features-commit-graph-and-history/#commit-graph)

- [Rebase Editor (conflict-aware interactive rebasing)](https://help.gitkraken.com/gitlens/gl-features-git-commands-and-rebase/#interactive-rebase-editor)

- Cherry-picking (precise commit reuse)

- [Cloud Patches (lightweight collaboration)](https://help.gitkraken.com/gitlens/gl-features-pull-requests-and-collaboration/#cloud-patches-preview)

## Outcome

You safely execute complex Git operations with full visibility, precision, and collaboration support, even in high-stakes scenarios.

---
title: GitLens FAQ
description: "The GitLens FAQ covers signing in and out, debug logs, proxies, submodules, display language, and using a Pro license on more than one computer."
post_date: "2022-11-03 23:03:38"
post_excerpt: "The GitLens FAQ covers signing in and out, debug logs, proxies, submodules, display language, and using a Pro license on more than one computer."
product: GitLens
feature: FAQ
content_type: faq
audience: all
plan_required: [all]
os_support: [Windows, macOS, Linux]
git_hosts: [n/a]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [faq, sign-in, debug-logging, proxy, submodules, display-language, license]
taxonomy:
  category: gitlens
last_updated: 2026-12
custom_fields:
    nav_category: "gitlens-faq"
    nav_label: "FAQs"
    nav_order: 110
    nav_parent: ""
    page_type: "content"
    rank_math_description: "The GitLens FAQ covers signing in and out, debug logs, proxies, submodules, display language, and using a Pro license on more than one computer."
---

<kbd>Last updated: December 2026</kbd>

Get answers to frequently asked questions about GitLens plans, signing in and out, debug logging, proxies, submodules, display language, and your license.

***

## What is GitLens Community vs GitLens Pro?

Learn about the differences between the two versions on the [GitLens Community vs GitLens Pro](/gitlens/gitlens-community-vs-gitlens-pro) page.

***

## How Do I Sign In or Out of GitLens?

You sign in to GitLens with your GitKraken account, and sign out from the Commit Graph or the Command Palette.

### Sign In to GitLens

To sign in with your GitKraken account:

1. Click the GitLens icon in the sidebar.
2. Under **GITKRAKEN ACCOUNT**, select `Sign In`.

<figure>
  <img src="/wp-content/uploads/GL-sign-in-LS-Update.png" alt="GitLens sidebar with sign-in option" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888">Sign in from the GitLens sidebar</figcaption>
</figure>

You can also sign in via the VS Code Command Palette:

1. Open the Command Palette (<kbd>Ctrl/⌘ + Shift + P</kbd>).
2. Type and select `GitLens: Sign In to GitKraken...`.

<figure>
  <img src="/wp-content/uploads/gl-sign-in-4-01-v4@2x.png" alt="VS Code Command Palette filtered to &quot;GitLens: Sign&quot; with the GitLens: Sign In to GitKraken command highlighted" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888">Sign in using the command palette</figcaption>
</figure>

### Sign Out of GitLens

To sign out:

1. Open the Commit Graph (run `GitLens: Show Commit Graph` from the Command Palette).
2. Select the **Account** button (your avatar and plan badge) in the Commit Graph header, then select the **Sign Out** button in the popover.

<figure>
  <img src="/wp-content/uploads/gl-sign-out-ls-update-01-v5@2x.png" alt="The Commit Graph header's account menu open: the GitLens Pro plan header with its Send Feedback, Synchronize Status, Account Settings and ringed Sign Out buttons, above the signed-in account, the organization, and the AI and Integrations sections." class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888">Sign out from the Commit Graph account popover</figcaption>
</figure>

Or use the VS Code Command Palette:

1. Open the Command Palette (<kbd>Ctrl/⌘ + Shift + P</kbd>).
2. Type and select `GitLens: Sign Out of GitKraken`.

<figure>
  <img src="/wp-content/uploads/gl-sign-out-4-01-v4@2x.png" alt="VS Code Command Palette filtered to &quot;GitLens: Sign&quot; with the GitLens: Sign Out of GitKraken command highlighted" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888">Sign out using the command palette</figcaption>
</figure>

***

## How do I enable debug logging?

You can enable debug logging by opening the Command Palette (<kbd>Ctrl/⌘ + Shift + P</kbd>) and running the command `GitLens: Enable Debug (Trace) Logging`.

<img src="/wp-content/uploads/gl-enable-debug-log-01-v4@2x.png" alt="VS Code Command Palette filtered to &quot;GitLens: Debug Logging&quot; with the GitLens: Enable Debug (Trace) Logging command highlighted" class="help-center-img img-bordered">

To view logs, open the Output Window (View > Output). The logs are listed in the _GitLens_ and _GitLens (Git)_ channels. To switch between these channels, use the dropdown.

<img src="/wp-content/uploads/gl-output.png" alt="The VS Code Output panel with the GitLens channel selected in its dropdown, showing GitLens log entries" class="help-center-img img-bordered">

***

## How can I export logs?

You can export logs using the actions in the overflow menu of the Output view.

<img src="/wp-content/uploads/gl-export-logs.png" alt="The Output view overflow menu open over the GitLens channel, with Export Logs... highlighted" class="help-center-img img-bordered">

***

## Can GitLens or Visual Studio Code Work with a Proxy?

Yes. GitLens has no proxy setting of its own; it uses Visual Studio Code's **Http: Proxy** settings (`http.proxy` and related settings). To open these settings, use the keyboard shortcut <kbd>Ctrl/⌘ + ,</kbd>. Then, search for `http.proxy` to see the related settings.

<img src="/wp-content/uploads/gl-proxy-settings-01-v4@2x.png" alt="VS Code Settings editor searched for &quot;http.proxy&quot;: the Http: Proxy settings — Proxy (empty), Proxy Authorization, Proxy Kerberos Service Principal, Proxy Strict SSL (checked) and Proxy Support — each with its description" class="help-center-img img-bordered">


***

## Does GitLens Support Git Submodules?

Yes. GitLens provides basic Git submodule support, including automatic discovery and tracking of submodules in your workspace. Submodules are distinguished with their own icons in sidebar views, and diffs correctly handle submodule pointer changes. GitLens detects superproject paths and tracks submodule status alongside your main repository.

***

## How Do I Change the Language GitLens Displays In?

GitLens follows the Visual Studio Code display language and has no language setting of its own. GitLens is translated into Spanish, Simplified Chinese, Traditional Chinese, and Hebrew. The Spanish and Chinese translations are experimental. Any text that is not yet translated appears in English.

To switch GitLens to one of these languages:

1. Install a language pack for the language in Visual Studio Code. For Spanish, Simplified Chinese, or Traditional Chinese, install the Microsoft language pack. Microsoft publishes no Hebrew language pack. For Hebrew, install a Hebrew language pack for Visual Studio Code from the Visual Studio Marketplace.
2. Open the Command Palette (<kbd>Ctrl/⌘ + Shift + P</kbd>) and run **Configure Display Language**.
3. Select the language, then restart Visual Studio Code when prompted.

The `gitlens.defaultDateLocale` setting controls only how GitLens formats dates, not the language of the interface.

GitLens views and editors such as the Commit Graph, Inspect, and GitLens Settings switch to a right-to-left layout in Hebrew and in any other right-to-left display language GitLens is translated into. The Commit Graph rows, the Visual File History chart, code, and keyboard shortcuts stay left-to-right. In every display language, text that people wrote shows in its own direction. This includes commit messages and branch names.

***

## Can I Use My GitLens Paid License on More Than One Computer?

Yes. Your GitLens Pro license is tied to your email address, not a specific device. You can activate and use GitLens on multiple computers using the same account.

---
title: GitKraken Account for GitLens
description: "Create a GitKraken account to sign in to GitLens, check your plan and AI credits in GitLens Settings, and edit or delete the account on gitkraken.dev."
post_date: "2025-05-29 22:37:35"
post_excerpt: "Create a GitKraken account to sign in to GitLens, check your plan and AI credits in GitLens Settings, and edit or delete the account on gitkraken.dev."
product: GitLens
feature: GitKraken Account
content_type: how-to
audience: developer
plan_required: [all]
os_support: [Windows, macOS, Linux]
git_hosts: [n/a]
integrations: []
hosted_variant: cloud
status: GA
last_verified: 2026-09
llms_include: true
tags: [account, sign-in, gitkraken-dev, profile, delete-account]
taxonomy:
  category: gitlens
last_updated: 2026-09
custom_fields:
    nav_category: "gl-start-here"
    nav_label: "GitKraken Account"
    nav_order: 50
    nav_parent: "gl-start-here"
    page_type: "content"
    card_icon: "user-circle"
    card_color: "purple"
    card_description: "Learn how to create and manage your GitKraken account for GitLens features"
    rank_math_description: "Create a GitKraken account to sign in to GitLens, check your plan and AI credits in GitLens Settings, and edit or delete the account on gitkraken.dev."
---

<kbd>Last updated: September 2026</kbd>

Your GitKraken account works across GitKraken products, including GitLens. Create it on gitkraken.dev or in GitLens, and manage it from GitLens Settings or the Commit Graph header.

> **Note:** GitKraken accounts are not compatible with [Git Integration for Jira](/git-integration-for-jira-cloud/git-integration-for-jira-home-gij-cloud/).
>
> We recommend creating and using a single GitKraken account per person. Avoid creating duplicate accounts or sharing your account with others.

***

## Sign In or Create an Account

You can create a GitKraken account at [gitkraken.dev](https://gitkraken.dev/register?source=help_center&product=gitkraken_dot_dev) or directly within GitLens.

When prompted with the login screen, select **Create an account** to begin. Choose one of the following seven identity providers:

- GitHub
- GitLab
- Bitbucket
- Azure DevOps
- Email
- Google
- [Single Sign-On (SSO)](/gk-dev/gk-dev-single-sign-on/)

<figure>
  <img src="/wp-content/uploads/gk-dev-create-account.png" alt="GitKraken account creation screen with multiple login options" class="help-center-img center img-bordered">
  <figcaption style="text-align: center; color: #888">Select a login method to create your GitKraken account</figcaption>
</figure>

Once your account is created, it is linked to the primary email associated with your selected login method. If you choose **Sign up with Email**, check your inbox for a verification link to complete the process.

After you sign in, you can manage your account from two places in GitLens:

- **GitLens Settings**: Run `GitLens: Open Settings` from the Command Palette and select **Account** under **Setup**. The Account category shows your plan, **Manage Account** and **Sign Out** buttons, your active organization with an option to switch it, and a **GitKraken AI Usage** card with your weekly AI credit usage. On paid plans, owners, admins, and billing contacts of the active organization (and users with no active organization) can select **Get more AI credits** there.
- **Commit Graph header**: Select the **Account** button (your avatar) in the Commit Graph header. The popover offers **Send Feedback** and, when you're signed in, account actions such as **Synchronize Status**, **Account Settings**, and **Sign Out**, along with sections for AI, your agents (once AI is set up), and your integrations.

For more about AI credits, see [GitKraken AI Features in GitLens](/gitlens/gl-gk-ai/#check-your-ai-credit-usage).


***

## Personalize Your Account

You can personalize your GitKraken account to control how your profile appears to other users within any associated [organization](/gk-dev/gk-dev-organization/). Visit [gitkraken.dev/account](https://gitkraken.dev/?source=help_center&product=gitkraken_dot_dev) after logging in to:

- Update your avatar
- Edit your name, username, and email
- Change your password

To change your avatar, click your profile picture. This will redirect you to [Gravatar](https://gravatar.com), where you can manage the avatar linked to your email address. GitKraken retrieves your avatar from Gravatar based on the shared email between accounts.

> **Note:** It may take several hours for avatar changes to appear in GitKraken or GitLens.

<figure>
  <img src="/wp-content/uploads/gk-dev-account-personalization.png" srcset="/wp-content/uploads/gk-dev-account-personalization@2x.png" alt="GitKraken account personalization options" class="help-center-img center img-bordered">
  <figcaption style="text-align: center; color: #888">Customize your name, email, avatar, and password</figcaption>
</figure>

***

## Delete Your Account

To delete your GitKraken account:

1. Go to [gitkraken.dev/account](https://gitkraken.dev/account?source=help_center&product=gitkraken_dot_dev).
2. Select **Delete my Account** (highlighted in red).
3. Follow the on-screen confirmation steps.
4. Select **Delete your Account** to confirm deletion.

> Important: If you're a non-admin member of a GitKraken organization, you must ask an admin to remove your account before you can delete it. Organization admins have control over employee accounts.

GitKraken complies with GDPR. Once deleted, your account cannot be restored. This action permanently removes your subscriptions, Cloud Workspaces, Insights data, and organizations.


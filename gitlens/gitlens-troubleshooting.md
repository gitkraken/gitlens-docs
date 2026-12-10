---
title: GitLens Troubleshooting
description: "If GitLens shows no pull request for a Bitbucket commit, select Pull requests under Apps on any Bitbucket commit to activate Pull Request Commit Links."
post_date: "2025-04-22 11:42:30"
post_excerpt: "If GitLens shows no pull request for a Bitbucket commit, select Pull requests under Apps on any Bitbucket commit to activate Pull Request Commit Links."
product: GitLens
feature: Troubleshooting
content_type: troubleshooting
audience: developer
plan_required: [all]
os_support: [Windows, macOS, Linux]
git_hosts: [bitbucket]
integrations: [bitbucket]
hosted_variant: cloud
status: GA
last_verified: 2025-04
llms_include: false
tags: [troubleshooting, bitbucket, pull-requests, commits]
taxonomy:
  category: gitlens
last_updated: 2025-04
custom_fields:
    rank_math_description: "If GitLens shows no pull request for a Bitbucket commit, select Pull requests under Apps on any Bitbucket commit to activate Pull Request Commit Links."
---

<kbd>Last updated: April 2025</kbd>

## Enable showing Bitbucket pull request for a commit

GitLens can show a Pull Request for a commit for a connected integration. But Bitbucket [requires](https://developer.atlassian.com/cloud/bitbucket/rest/api-group-pullrequests/#api-repositories-workspace-repo-slug-commit-commit-pullrequests-get)
a Pull Request Commit Links app to be installed in the workspace to enable this feature.

It's not a real application that can be seen in workspace settings, it's rather an internal service that Bitbucket activates after some event,
so for a user it is just a part of the Bitbucket service.

To enable this feature, you need to visit any commit in the Bitbucket UI and click on the "Pull requests" link in the "Apps" section at the bottom-right of the page:

<img src="/wp-content/uploads/gl-troubleshooting-bitbucket-pr-commit-links.png" class="help-center-img img-bordered">

The click makes the application is activated and its takes some time for Bitbucket to index data on their side.
After that PullRequests for commits will be shown in GitLens.

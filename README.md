# Milestone Action

[中文说明](README.zh-CN.md)

## Features

- Automatically add milestones to merged PRs
- Automatically add milestones to closed issues that have merged PR fixes
- Create milestones with title, description, and due date
- Close milestones by title or milestone number
- Delete milestones by title or milestone number

## Usage

### Automatically assign milestones

Save the example below as `.github/workflows/milestone.yml` to assign milestones to merged PRs and to closed issues fixed by a merged PR.

Since December 2, 2026, GitHub has blocked `pull_request_target` by default in public repositories. This event runs with the base repository's credentials, which let the workflow update PRs from forks. Keep this workflow focused on milestone updates and avoid checking out or running code from PR branches. [GitHub announcement](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/) · [GitHub security guide](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)

In a public repository, a repository administrator can follow these steps to allow the event for this workflow.

1. Open **Settings → Actions → Policies** and create an Actions policy with enforcement set to **Active**.
2. In the workflow targeting settings, include only `.github/workflows/milestone.yml`. If you saved the workflow under a different name, use that path.
3. Under **Restrict events**, allow both `pull_request_target` and `issues`, then save the policy. The event allowlist needs `issues` to keep the `issues: closed` trigger working. [GitHub's workflow execution policy setup guide](https://docs.github.com/en/actions/how-tos/administer/control-workflow-execution)

```yaml
name: Milestone Action
on:
  issues:
    types: [closed]
  pull_request_target:
    types: [closed]

# Required permissions for the action to work
permissions:
  issues: write
  pull-requests: write

jobs:
  update-milestone:
    runs-on: ubuntu-latest
    name: Milestone Update
    steps:
      - name: Set Milestone for PR
        uses: hustcer/milestone-action@v3
        if: github.event.pull_request.merged == true
        with:
          action: bind-pr # `bind-pr` is the default action
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      # Bind milestone to closed issue that has a merged PR fix
      - name: Set Milestone for Issue
        uses: hustcer/milestone-action@v3
        if: github.event.issue.state == 'closed'
        with:
          action: bind-issue
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### Create, close, and delete milestones

Create milestone by title, description and due date:

```yaml
- name: Create Milestone
  uses: hustcer/milestone-action@v3
  with:
    action: create
    title: v1.0
    due-on: 2026-05-01
    description: 'The first milestone of the project.'
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Close milestone by title or milestone number:

```yaml
- name: Close Milestone
  uses: hustcer/milestone-action@v3
  with:
    action: close
    milestone: v1.0 # Milestone title or number
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Delete milestone by title or milestone number:

```yaml
- name: Delete Milestone
  uses: hustcer/milestone-action@v3
  with:
    action: delete
    milestone: v1.0 # Milestone title or number
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Inputs

| Name               | Type    | Description                                                                                                                            |
| ------------------ | ------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| action             | String  | Action to perform: create, close, delete, bind-pr, bind-issue, defaults to `bind-pr`                                                   |
| title              | String  | Title of the milestone to create, required by the `create` action                                                                      |
| due-on             | String  | Due date of the milestone to create (format: yyyy-mm-dd)                                                                               |
| description        | String  | Description of the milestone to create                                                                                                 |
| milestone          | String  | Title or number of the milestone to close or delete; can also be used to specify the milestone title to associate with the PR or issue |
| force              | Boolean | If the PR or issue already has a milestone, overwrite it when the new one differs                                                      |
| inherit-from-issue | Boolean | Try to inherit milestone from closing issues for bind-pr action. Defaults to `true`                                                    |
| github-token       | String  | The GitHub token to access the API for milestone management, defaults to `${{ github.token }}`                                         |

> **Note:** for `close` and `delete`, an all-digit `milestone` value is read as a milestone **number**, never as a
> title, so a milestone whose title is all digits (e.g. `20260821`) must be closed or deleted by its number.
> For `bind-pr` and `bind-issue`, `milestone` is matched by **title** only.

### FAQ

1. How can I determine which milestone to associate with a merged PR?

First, if the PR is closed without being merged, the action will not take effect. Once the PR is merged, the milestone is determined using the following priority order:

- **Priority 1:** If you explicitly specify a milestone in the input, that milestone will be used.
- **Priority 2:** If `inherit-from-issue` is enabled (default), the action will check if the PR closes any issues. If all closing issues have the same milestone, the PR will inherit that milestone.
- **Priority 3:** If no milestone is inherited from issues, the action will use date-based detection. If multiple open milestones exist, the action will bind to the one with the due date closest to the PR's merge date; if no such milestone exists, it will default to the earliest-created milestone based on creation date.

**Example:** If Issue #1 has milestone "1.0.0" and PR #2 closes Issue #1, then PR #2 will automatically get milestone "1.0.0" when merged.

2. How can I determine which milestone to associate with a closed issue?

The action will only add a milestone to a closed issue that has been resolved by a merged PR. Otherwise, the action will not add a milestone. The issue will then be assigned to the same milestone as the PR that fixed it.

3. Can I disable milestone inheritance from issues?

Yes, you can set `inherit-from-issue: false` in the action inputs to disable this feature. When disabled, the action will only use date-based milestone detection or the explicitly specified milestone.

## License

Licensed under:

- MIT license ([LICENSE](LICENSE) or http://opensource.org/licenses/MIT)

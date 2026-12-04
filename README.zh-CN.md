# Milestone Action

## 功能

- 自动为已合并的 PR 添加里程碑
- 自动为已合并修复PR的关闭 issue 添加里程碑
- 通过标题、描述和截止日期创建里程碑
- 通过标题或里程碑编号关闭里程碑
- 通过标题或里程碑编号删除里程碑

## 使用方法

### 自动绑定里程碑

将下方示例保存为 `.github/workflows/milestone.yml`，用于给已合并的 PR 及其修复的已关闭 Issue 绑定里程碑。

自 2026 年 12 月 2 日起，GitHub 默认阻止公开仓库通过 `pull_request_target` 触发工作流。这个事件使用目标仓库的凭据运行，因此可以更新来自 fork 的 PR。请将此工作流用于更新里程碑，避免检出或执行 PR 分支中的代码。 [GitHub 公告](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/) · [GitHub 安全指南](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)

公开仓库的管理员可按以下步骤为此工作流放行。

1. 打开仓库的 **Settings → Actions → Policies**，新建一条 Actions 策略，将执行状态设为 **Active**。
2. 在工作流匹配范围中，仅包含 `.github/workflows/milestone.yml`。如果使用了其他文件名，请填写实际路径。
3. 在 **Restrict events** 中同时允许 `pull_request_target` 和 `issues`，然后保存策略。事件白名单必须包含 `issues`，工作流才能继续响应 `issues: closed`。 [GitHub 工作流执行策略配置指南](https://docs.github.com/en/actions/how-tos/administer/control-workflow-execution)

```yaml
name: Milestone Action
on:
  issues:
    types: [closed]
  pull_request_target:
    types: [closed]

# Action 正常工作所需的权限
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

### 创建、关闭和删除里程碑

通过标题、描述和截止日期创建里程碑：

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

通过标题或里程碑编号关闭里程碑：

```yaml
- name: Close Milestone
  uses: hustcer/milestone-action@v3
  with:
    action: close
    milestone: v1.0 # 里程碑标题或编号
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

通过标题或里程碑编号删除里程碑：

```yaml
- name: Delete Milestone
  uses: hustcer/milestone-action@v3
  with:
    action: delete
    milestone: v1.0 # Milestone title or number
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## 输入参数

| 名称               | 类型    | 描述                                                                                   |
| ------------------ | ------- | -------------------------------------------------------------------------------------- |
| action             | String  | 要执行的操作, 可能的值未：create, close, delete, bind-pr, bind-issue，默认为 `bind-pr` |
| title              | String  | 要创建的里程碑标题，`create` 操作必填                                                  |
| due-on             | String  | 要创建的里程碑的截止日期（yyyy-mm-dd）                                                 |
| description        | String  | 要创建的里程碑描述信息                                                                 |
| milestone          | String  | 要关闭或删除的里程碑标题或编号，也可用于指定要绑定到 PR 或 issue 的里程碑标题          |
| force              | Boolean | 如果 PR 或 Issue 已有里程碑，且与新的不同，则直接覆盖                                  |
| inherit-from-issue | Boolean | 对于 bind-pr 操作，尝试从关闭的 issues 继承里程碑。默认为 `true`                       |
| github-token       | String  | 用于访问 API 进行里程碑管理的 GitHub Token，默认为 `${{ github.token }}`               |

> **注意：** 对 `close` 和 `delete`，全部由数字组成的 `milestone` 取值按里程碑**编号**解析，而非标题，
> 因此标题为纯数字的里程碑（如 `20260821`）只能通过编号关闭或删除。
> 对 `bind-pr` 和 `bind-issue`，`milestone` 仅按**标题**匹配。

### 常见问题

1. 如何知道要将哪个里程碑绑定到已合并的 PR？

首先，如果 PR 未合并就关闭，将不会对其执行任何操作。PR 合并后，里程碑按照以下优先级顺序确定：

- **优先级 1:** 如果您在输入中明确指定了里程碑，将使用该里程碑。
- **优先级 2:** 如果启用了 `inherit-from-issue`（默认启用），action 会检查 PR 关闭的所有 issues。如果所有关闭的 issues 都有相同的里程碑，PR 将继承该里程碑。
- **优先级 3:** 如果没有从 issues 继承到里程碑，将使用基于日期的检测。如果有多个打开的里程碑，将优先绑定到截止日期最接近 PR 合并日期的里程碑，如果没有找到，则回退到最近创建的里程碑。

**示例：** 如果 Issue #1 有里程碑 "1.0.0"，PR #2 关闭了 Issue #1，那么 PR #2 合并时将自动获得里程碑 "1.0.0"。

2. 如何知道要将哪个里程碑绑定到已关闭的 issue？

该Action只会为有已合并 PR 修复的已关闭 issue 添加里程碑，否则不会执行任何操作。Issue 将被绑定到与修复它的 PR 完全相同的里程碑，这也意味着如果 PR 绑定里程碑失败也会导致 Issue 绑定里程碑失败。

3. 可以禁用从 issues 继承里程碑的功能吗？

可以，您可以在 action 的输入中设置 `inherit-from-issue: false` 来禁用此功能。禁用后，action 将只使用基于日期的里程碑检测或明确指定的里程碑。

## 许可

Licensed under:

- MIT license ([LICENSE](LICENSE) or http://opensource.org/licenses/MIT)

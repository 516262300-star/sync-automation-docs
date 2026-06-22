---
name: sync-automation-docs
description: 保持自动化代码变更与外部说明文档、备份说明同步。Use when Codex modifies scripts, sync jobs, scheduled tasks, cron jobs, GitHub Actions, workflow files, local automation, deployment helpers, recurring task code, or automation config that may have matching Notion, README, GitHub, runbook, or other external usage documentation; 修改后必须同步相关说明并提交推送，若 GitHub 因网络、认证或远端问题无法 push，要明确说明本地 commit hash 和远端未更新状态。
---

# Sync Automation Docs

把这个 skill 当作自动化相关改动的收尾规则。目标是避免自动运行的代码和 README、Notion、GitHub 文档、runbook、备份说明等外部说明发生偏差。

## 触发判断

当本次请求或改动涉及以下内容时，启用这个 skill：

- 用于重复执行的脚本，例如 `.ps1`、`.sh`、`.py`、`.js`、`.ts`、`.bat`、`.cmd`。
- sync、import、export、backup、migration、scraping、reporting、deployment、release、maintenance 等任务。
- 定时或自动触发的执行方式，例如 `cron`、Windows Task Scheduler、GitHub Actions、CI workflow、timer、daemon、recurring automation。
- 会影响自动化运行方式的配置，例如认证、目标选择、输出路径、失败处理、重试策略、环境变量。

如果只是普通业务函数、测试、UI 组件或一次性数据修改，不要强行套用这个流程，除非上下文明显说明它面向自动化任务。

## 工作流程

1. 先识别自动化边界。
   - 找出入口脚本、触发方式或 schedule、输入、输出、环境变量、凭据依赖和可见的维护负责人。
   - 用脚本名、任务名、输出路径、命令名、workflow 名、关键环境变量搜索相关说明。

2. 保护现有状态。
   - 修改前查看 `git status --short`。
   - 不要回滚无关的用户改动。
   - 修改未被 Git 跟踪的本地配置或任务文件前，先创建备份。

3. 小范围修改代码。
   - 只改和本次自动化需求直接相关的行为。
   - 沿用项目已有的日志、重试、路径、secret、错误处理模式。
   - 除非项目已有惯例或用户明确要求，不要新增硬编码本地路径。

4. 同步匹配的说明文档。
   - 更新描述该自动化的 README、docs、runbook、GitHub 说明、workflow 注释、Notion 页面或备份说明。
   - 文档要写清楚命令、schedule、环境变量、输入输出、失败行为和恢复步骤。
   - 如果发现可能存在外部文档但当前无法访问，要明确说明无法更新的目标和原因。

5. 验证。
   - 运行最小但相关的验证，例如 unit test、dry run、lint、workflow syntax check 或脚本 help 命令。
   - 如果真实运行会影响生产系统，优先使用 dry-run；没有 dry-run 时，先说明风险，不要直接执行。

6. 在 Git 仓库中提交并推送。
   - 只 stage 本次自动化改动和对应文档，除非用户要求提交更大范围。
   - commit message 要体现自动化改动；如果同步了文档，也要体现 docs sync。
   - 能 push 到当前远端分支时要 push。
   - 如果 push 因网络、认证、远端拒绝或缺少 remote 失败，要报告本地 commit hash，并明确说明远端未更新。

## 文档搜索提示

优先用有针对性的搜索，不要直接假设没有文档：

```powershell
rg -n "script-name|job-name|workflow-name|ENV_VAR|output-path|command-name" .
rg --files | rg -i "readme|docs|runbook|notion|workflow|automation|backup|schedule|cron|task"
```

处理 GitHub Actions 或 CI 自动化时，检查 `.github/workflows/` 和 README 中链接到的说明。处理 Notion 文档时，如果 Notion connector 可用且用户提供了 workspace/page 线索，就使用 Notion；如果本地无法发现 Notion 目标，向用户说明缺少目标。

## 最终回复

收尾回复必须包含：

- 改了哪个自动化。
- 更新了哪些文档或外部说明；如果没找到文档，也要说明。
- 跑了哪些验证。
- 如果创建了 commit，说明 commit hash 和 push 状态。

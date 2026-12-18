# 共享工作流

各项目复用的 GitHub Actions 工作流：镜像构建、部署触发与 Dependabot 自动合并。

## 依赖更新与发布策略

本文件只写共用规则。各项目的生态清单、分组、忽略项与版本冻结属于项目约束，以各自仓库的
`.github/dependabot.yml` 与 README 为准；本文件不复制这些配置。

方向：日常依赖更新自动创建 PR，并在 required checks 通过后合并；主版本、预发布与工具版本
保留人工；镜像以 digest 固定，部署按 digest。

### 依赖更新

- 更新频率、生态、分组与忽略项由各仓库的 `dependabot.yml` 声明。
- `FROM` 基镜像由 docker 生态更新。Docker 官方文档说明，`FROM image:tag@sha256:...` 在 tag
  更新时同时更新 tag 与 digest；dependabot-core 的 Docker 更新器另有同 tag 的 digest-only
  刷新逻辑。
- `RUN`、工作流与脚本内固定的工具版本不在 Dependabot 更新范围内：Docker 生态只解析
  `FROM` 行与 YAML 中的镜像引用（见 dependabot-core 的 Docker 文件解析器），`RUN` 中的
  `uv==`、`pnpm@` 等不会被识别，需人工升级。

### 自动合并

`dependabot-auto-merge.yml` 对符合条件的 Dependabot PR 执行 `gh pr merge --auto --squash`。
GitHub 官方文档说明，auto-merge 在 required reviews 与 required status checks 满足后合并，
且仓库需先启用 auto-merge。

放行条件（由本仓库工作流定义）：每个更新都满足以下之一，且不是预发布版本。

- patch 或 minor；
- docker 基镜像的 digest-only 刷新（tag 不变、仅 digest 变化）。

主版本、预发布版本与其余无法归类的更新不自动合并。

Dependabot 触发的 `pull_request` 工作流默认获得只读 `GITHUB_TOKEN`，且不能访问普通 Actions
secrets（GitHub 官方文档）。要让自动合并写入 PR，仓库需按该文档授予写权限或改用
`pull_request_target`；这属于仓库设置与工作流形态，不在本文件内保证。

### 部署

镜像构建成功后的部署由平台钩子执行；镜像标签与 digest 约定见各项目 README 与 infra（私有仓库）。

### 人工保留项

- `RUN`、工作流与脚本内固定的工具版本（例如 uv、pnpm、Caddy 插件、`SOPS_VERSION`）。
- 各项目自身的版本号与设备端 APK/OTA 发布（按项目）。
- 主版本依赖升级与预发布版本。

## 依据

- Docker 官方文档：[Docker Scout GitHub 集成——基础镜像 digest 固定](https://docs.docker.com/scout/integrations/source-code-management/github/)
- dependabot-core：[Docker update checker](https://github.com/dependabot/dependabot-core/blob/main/docker/lib/dependabot/docker/update_checker.rb)、
  [Docker file parser](https://github.com/dependabot/dependabot-core/blob/main/docker/lib/dependabot/docker/file_parser.rb)
- GitHub 官方文档：[Automating Dependabot with GitHub Actions](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/automating-dependabot-with-github-actions)、
  [About Dependabot on GitHub Actions runners](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/about-dependabot-on-github-actions-runners)、
  [Automatically merging a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request)
- 本仓库：`dependabot-auto-merge.yml`（放行条件）
- 项目约束：各仓库 `.github/dependabot.yml` 与 README

## 工作流

| 文件 | 用途 |
|---|---|
| `docker.yml` | 构建并推送镜像 |
| `deploy.yml` | 调用平台部署钩子 |
| `dependabot-auto-merge.yml` | 依赖更新自动合并 |
| `dependabot-auto-merge-self.yml` | 本仓库依赖更新的自动合并 |
| `validate.yml` | 本仓库工作流校验（actionlint） |

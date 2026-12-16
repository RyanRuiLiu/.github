# ntu-shower 改造评估与服务器配置调整方案

| 项 | 内容 |
|---|---|
| 日期 | 2026-12-17（夜间任务产出） |
| 版本基线 | ntu-shower 0.8.23（`server/pyproject.toml`、`server/app/core/version.py`、`android/app/build.gradle.kts`） |
| 评估范围 | ntu-shower（server / android / protocol / server/web）、infra（cloud-init、Caddy、webhook、deploy、backup）、.github（共享工作流） |
| 线上变更 | **无**。全程只读仓库，未登录服务器，未执行任何部署、迁移或配置修改 |
| 产出性质 | 评估 + 分阶段方案 + 服务器配置调整清单（待确认后执行） |

## 0. 一页结论

**三个必须先纠正的前提**

1. **「服务全部以 root 运行」不成立。** 应用容器与入口容器都是非 root：ntu-shower 的 `migrate` 与
   业务容器 `user: "33:33"`、`read_only: true`、`cap_drop: ALL`、`no-new-privileges: true`
   （`compose.yaml` 第 14–27、36–59 行）；Caddy 是 `82:82`、只加 `NET_BIND_SERVICE`
   （`caddy/compose.yaml` 第 6–25 行）。真正以 root 运行的是**主机侧三个进程**：`webhook.service`
   （未声明 `User=`，默认 root）、它调用的 `deploy.sh`（root 身份操作 Docker socket 与 `/opt`）、
   以及 `bootstrap.sh` 一次性执行的安装动作。所以「降 root」这件事的改动点和直觉不一样：容器侧
   已经做完，剩下的是**部署面**，而动它会把单点故障从"容器"挪到"部署链"。
2. **今晚不能改，不只是因为没凭据。** 即使给了 SSH，改动也必须走
   「改仓库 → 推送 → `deploy.sh` 检出该 SHA」这条路：`deploy.sh` 的 `check_env`
   会把 `/opt/<项目>/.env` 与 infra `origin/main` 的 SOPS 密文逐字节比对，不一致直接拒绝发布
   （`scripts/deploy.sh` 第 238–255 行）。在服务器上直接改 `.env` 或 `compose.yaml`，
   下一次发布会把它们冲掉，或者当场把部署卡死。这也是 `infra/README.md` 第 199–200 行与
   `docs/runbook.md` 第 145 行的明确约定。
3. **「想改哪一项」仍然缺失。** 服务器配置有六类彼此独立的调整（日志上限、容器资源上限、备份范围、
   告警、Docker 安全更新、运维身份），代价与风险相差一个量级。凭"调整配置"四个字执行任意一项，
   都是在替业主做他没有做的决定。

**评估结论（按严重度）**

| 级别 | 问题 | 一句话影响 |
|---|---|---|
| S2 | 没有任何可用性告警。`OnFailure=` 只挂在 4 个 systemd unit 上（`backup.service`、`backup.timer`、`backup-qos.service`、`webhook.service`），容器崩溃/不健康、证书到期、磁盘写满都不会通知 | 单人维护 + 浴室现场不可见，故障发现依赖"有人抱怨" |
| S2 | 备份只覆盖两个 `.db` 文件，不含 `data/voice/assets/`（语音素材按内容哈希命名，规则行引用它们，丢失后规则播放直接坏，且不可再生） | 恢复后服务能起，但语音功能残缺 |
| S2 | 审计表按设计明文保存请求体（含浴室口令，ADR-0014 明示偏离 OWASP 禁记清单），而 restic 仓库用空口令（ADR-0018） | 能读 R2 桶的人可拿到口令明文；两次决策叠加放大了后果 |
| S2 | 编排未设资源上限（无 `mem_limit` / `cpus` / `pids_limit`），也未设 `stop_grace_period`（默认 10 秒后 SIGKILL） | 单容器异常可拖垮整机；优雅关闭发 1001 的窗口可能被截断 |
| S2 | 改动入口是 Windows PowerShell + age 私钥（`scripts/set-project-env.ps1`、`provision.ps1`） | 换机器/换人时运维能力归零，属于隐性单点 |
| S3 | 质量门与目标态不一致：服务端覆盖率仍卡 96%、设备端 98%，ADR-0028 计划收敛到 80/70/70；重构尚未启动 | 每次改动都被高门槛和 12 条 import-linter 契约拖慢 |
| S3 | 调试桥端口段只映射 10 台（`127.0.0.1:15555-15564`），超过即 bridge 不可用 | 不是当前故障，是加设备时的隐性上限 |

**建议的第一步（明早 30 分钟内可完成、零风险）**：只做只读采集（第 9 节附录 A），把主机规格、
磁盘、证书、备份快照、unit 状态固化下来，再决定改哪一项。所有会改动线上环境的动作，都排在第 5 节
的清单里，逐条标了「需你确认」。

## 1. 范围与方法

### 1.1 做了什么

- 通读 ntu-shower：`README.md`、`AGENTS.md`、`docs/architecture.md`、`docs/runbook.md`、
  `compose.yaml`、`Dockerfile`、`.env.example`、`server/pyproject.toml`、`server/app/main.py`、
  `server/app/serve.py`、`server/app/core/config.py`、`server/app/db/engine.py`、
  `server/app/db/session.py`、`android/app/build.gradle.kts`、`server/web/package.json`、
  `.github/workflows/ci.yml`、`.github/workflows/docker.yml`、`.github/dependabot.yml`、
  ADR-0014 / 0017 / 0018 / 0028、`CHANGELOG.md` 近期条目、`scripts/check.sh`。
- 通读 infra：`README.md`、`cloud-init/user-data`、`scripts/deploy.sh`、`scripts/bootstrap.sh`、
  `scripts/sync-caddy.sh`、`scripts/caddy-status.sh`、`scripts/provision.ps1`、
  `scripts/set-project-env.ps1`（参数与流程段）、`caddy/compose.yaml`、`caddy/conf/Caddyfile`、
  `caddy/conf/sites-enabled/*`、`webhook/hooks.json`、`webhook/webhook.service`、
  `backup/*`、`notify/*`、`tools/compose.yaml`、`.sops.yaml`。
- 通读 .github 共享工作流：`docker.yml`（构建与推送）、`deploy.yml`（HMAC 触发与状态轮询）。

### 1.2 没做什么（重要）

- **没有登录服务器**：没有 SSH 凭据，也未索取。本次所有主机侧结论均来自 infra 仓库的声明式配置，
  属于"代码显示应当如此"，不等于"现场正在如此"。
- **没有跑 `sh scripts/check.sh`**：本沙箱只有 Python 3.13.5 / uv 0.12.5 / Node 22，
  而项目要求 Python 3.15.3、uv 0.13.14、Node 26.13.1、JDK 25；`server/.venv` 与
  `server/web/node_modules` 均不存在。基线门禁是否全绿，需要在你的开发机上确认——
  这也是 AGENTS.md「开工」第 2 条的硬性要求。
- **没有连真实设备、没有跑任何 OTA 发布、没有读任何密钥**（`secrets/*.enc` 未解密）。

### 1.3 判断依据的来源

结论优先引用标准与项目内唯一事实源，而不是印象：

- 部署/回滚/备份的机制以代码为准（`scripts/deploy.sh`、`backup/backup-databases.sh`），
  不以 README 的描述为准；两者不一致时在问题清单里会单独标出。
- 行为与契约以 `protocol/schema/*.json`、`/openapi.json` 与 `server/app/` 为准。
- 安全等级沿用 AGENTS.md「审阅」一节的 S1–S4 定义。

## 2. 系统现状

### 2.1 组件与三端契约

```text
浴室中控（Android 4.4.4 / API 19，Kotlin）
  │ 无障碍驱动 com.datalook.bath + root 读 t_doorlist + 直控水控板/MCU
  │ WSS /gateway/device（JSON 信封，protocol/schema/*.json）
  ▼
FastAPI 模块化单体（单进程 uvicorn，app/serve.py）
  ├─ 网关：握手、命令下发与回执、幂等接收、trace 贯穿
  ├─ HTTP /api/v1（scope 权限化）+ /api/v1/stream 推送（尽力而为）
  ├─ 后台：会话对账、电源计划、楼层状态行、审计保留、VACUUM
  └─ web/dist（Vue 3 单页）挂根路径
  ▲
Caddy（平台入口，唯一公网 443）
```

- 模块共 14 个业务域（`server/app/modules/`：auth、device、door、session、power、config、voice、ota、
  audit、bridge、freelist、job、status_line、water），核心层 2216 行、模块层 13771 行、
  测试 17574 行 / 72 个测试文件——测试比实现代码多，这是当前最值钱的资产。
- 三端契约由生成器守住：`server/tools/sync_contracts.py` 生成 Kotlin 常量，
  `tests/test_contract_sync.py` 逐字节比对；网页端类型由 `protocol/openapi.json` 经
  `npm run openapi` 生成 `src/api/schema.d.ts`。**这是改造成本最低、回滚最容易的一环，不要动它。**
- 设备端冻结在 API 19：`minSdk = 19`、`targetSdk = 19`、`compileSdk = 37`
  （`android/app/build.gradle.kts` 第 42–43 行）；okhttp 停在 3.12.13、conscrypt 停在 2.5.3
  （同上第 254–256 行，Dependabot 已显式 ignore 更高版本）。任何"顺手升级依赖"的想法在这里都行不通。

### 2.2 部署链（现状：可用，但没有断点告警）

```text
push main
  → ntu-shower/.github/workflows/ci.yml（server / web / android / security+docs 四门）
  → docker.yml 调 .github 共享构建 → 推送 ACR，输出 digest
  → deploy.yml 用 DEPLOY_WEBHOOK_SECRET 对 {ref,sha,digest} 做 HMAC-SHA256
  → POST https://ryanliu.cn/hooks/deploy-ntu-shower（Caddy → webhook:9000）
  → deploy.sh ntu-shower release
       校验 /opt/ntu-shower/.env 与 SOPS origin/main 一致
       git reset --hard <sha>；chmod a+rX
       TAG=main@<digest> docker compose pull + up -d --force-recreate
       180 秒内轮询健康（容器 running/healthy + migrate 退出 0）
       写 /opt/infra/state/ntu-shower.json（current/previous）
       失败 → 用 previous 镜像自动回退
```

关键事实：

- 部署串行化：`/var/lock/infra-deploy.lock` + `flock -w 300`（`scripts/deploy.sh` 第 76–78 行）。
- 回滚不依赖 ACR：`deploy.sh ntu-shower rollback` 只用本机 `previous` 镜像与发布记录
  （第 382–423 行）。**这是目前最好的设计之一，改造时不要碰。**
- 镜像按 digest 固定，ACR 只保留 `main` 单标签（infra README 第 207 行）。
- Caddy 配置以 infra `main` 为准；`sync-caddy release` 在 Caddy 镜像构建后自动执行，
  状态用 `GET /hooks/caddy-status` 轮询。
- 数据库迁移内置：`migrate` 服务先 `alembic upgrade head`，失败则业务容器不拉起
  （`compose.yaml` 第 7–27 行；runbook 第 101–108 行）。**回滚 = 回滚镜像 + 恢复备份库**，
  没有"兼容旧库"的第二条路（`docs/runbook.md` 第 134–137 行）——这是必须提前知道的约束。

### 2.3 主机与容器基线

| 项 | 现状（据 infra 声明） | 位置 |
|---|---|---|
| 发行版与规格 | 阿里云 ECS，Ubuntu，与 ACR 同地域同 VPC | `infra/README.md` 第 46 行 |
| SSH | 仅密钥；`PermitRootLogin prohibit-password`、`PasswordAuthentication no`、`MaxAuthTries 3` | `cloud-init/user-data` 第 79–86 行 |
| 防火墙 | 默认拒绝入站；`22` limit、`80`、`443`；`9000` 仅 `172.18.0.0/16` | 同上第 111–116 行；`bootstrap.sh` 第 127–132 行 |
| Docker | `journald` 日志驱动 + `live-restore: true` | `cloud-init/user-data` 第 73–78 行 |
| swap | 1 GiB `/swapfile`，写入 fstab；未设 `vm.swappiness` | 同上第 117–121 行 |
| journald | 持久化到 `/var/log/journal`；**未设 `SystemMaxUse`**（走默认 10% 上限） | 同上第 122–123 行 |
| 无人值守升级 | 安全更新 04:00 自动重启；清理内核与依赖 | 同上第 87–96 行 |
| 业务容器 | 33:33、只读根、`cap_drop ALL`、`no-new-privileges`、健康检查 `/healthz` | `compose.yaml` |
| 入口容器 | 82:82、只读根、仅 `NET_BIND_SERVICE`、80/443 | `caddy/compose.yaml` |
| 应用端口 | 不发布；仅 `127.0.0.1:15555-15564` 调试桥 | `compose.yaml` 第 48–50 行 |
| 可信代理 | `FORWARDED_ALLOW_IPS=172.18.0.0/16` | `compose.yaml` 第 45–47 行 |
| 时间同步 | 未在 cloud-init 中显式声明（Ubuntu 自带 systemd-timesyncd） | — |

单机上的 systemd 常驻单元只有：`webhook.service`、`backup.timer`、`backup-qos.service`、
`notify@.service`（模板）。**没有任何一个单元监视容器健康。**

### 2.4 数据与备份

- 数据都在 `/opt/ntu-shower/data/`（属主 33:33，750）：`ntu-shower.db`、`voice/`、`ota_releases/`。
- SQLite 三条 PRAGMA 缺一不可：`journal_mode=WAL`、`busy_timeout=5000`、`foreign_keys=ON`
  （`server/app/db/engine.py` 第 25–27 行）。**WAL 意味着备份必须用在线备份 API，不能直接 `cp`。**
- 备份链路：`backup.timer` 每日 05:00 → `backup.service`（`User=www-data`，即 uid 33）
  → `sqlite3 .backup` + `PRAGMA integrity_check` → restic 写入 R2 每项目一个仓库
  → `--keep-daily 7 --keep-weekly 5 --keep-monthly 12`，`forget` 每次跑，`prune` 只在周日，
  `check` 每次，周日加 `check --read-data-subset=5%`
  （`backup/backup-databases.sh` 第 19–22、51–84 行；`backup/backup.service`）。
- 最近一次实测（runbook 第 182 行）：转储 171 MiB，增量备份 15 秒，恢复 37 秒，完整性 ok。
- 备份**不含** `data/voice/assets/`、`data/ota_releases/`、`/opt/*/.env`（`.env` 本就在 SOPS 里，
  可重建；OTA 可重发布；语音素材不可再生）。
- 备份不提供保密性：restic 空口令（ADR-0018 第 16 行）。`--insecure-no-password` 下
  任何能读该桶的人都能解密。

### 2.5 可观测性

- stdout 是 JSON 事件流（OTel 字段命名），由 journald 收集，不落文件、不轮转
  （ADR-0014；`docker logs` → `journalctl CONTAINER_NAME=...`）。
- 三层痕迹：`api_calls` → `command_audits` → 设备端 `/sdcard/ntu-shower/device.log`，
  以 `trace_id` / `command_id` 贯通（runbook「痕迹取回」）。
- 审计保留 90 天（`audit_retention_days`），OTA 保留 5 份（`ota_release_keep`）。
- **缺口**：没有外部可用性探测、没有容器健康告警、没有证书到期提醒、没有磁盘水位提醒、
  没有 5xx 速率或设备离线告警。`notify@.service` 只在 systemd unit **失败**时推送企业微信，
  而容器崩溃由 `restart: unless-stopped` 静默拉起，`unhealthy` 状态**不会**触发重启也不会告警。

### 2.6 容量与运行约束

- **单进程是设计决定，不是待优化项**：`Dockerfile` 第 45–49 行明确"进程内存态（网关连接表、
  设备时钟偏差缓存）以单进程为前提；横向扩容前必须先把这类状态外置，而不是加 `--workers`"。
- SQLite + WAL 决定单实例：同机访问、写锁串行，`busy_timeout` 5 秒。`status-panel` 也读浴室状态，
  同样单实例（团队已知结论）。
- 调试桥端口段上限 10 台（`15555-15564`）；设备数超过 10 台时第 11 台会拿不到端口
  （接口返回端口不可用），业务功能不受影响但远程调试不可用。
- 应用限流：常规 60 r/s 且 1800/min，登录 5 r/s 且 60/min（`docs/architecture.md` 第 424 行）。
- 上传上限：语音 20 MiB、OTA 50 MiB；Caddy 侧各高 1 MiB 留给 multipart 开销
  （`ntu-shower.ryanliu.cn.caddy` 第 7–13 行）。

### 2.7 质量门现状（与目标态的差距）

| 端 | 现状 | 目标（ADR-0028） | 差距 |
|---|---|---|---|
| 服务端 | ruff / mypy --strict / lint-imports（12 条契约）/ pytest 覆盖率 **96%** | 覆盖率 80%、import-linter 12 → 2–3 条 | 未启动收敛 |
| 网页端 | Prettier / ESLint / Stylelint / Vitest / vue-tsc / openapi 对账 / npm audit | 覆盖率 70% | 未设阈值 |
| 设备端 | detekt / lint / JUnit / JaCoCo **98%**（71 条豁免） | 70%、豁免收缩 | 未启动收缩 |
| CI | 4 个 job（server / web / android / security+docs）已按 ADR-0028 收敛 | 同 | **已达成** |

结论：ADR-0028 第 1–8 项除"覆盖率切换"与"架构收缩"外均已落地。剩下的部分不是配置问题，
是**代码结构问题**，需要单独的改造周期，不能混在服务器配置调整里做。

## 3. 问题清单

以下每条给位置、依据、影响与修法方向；分级沿用 AGENTS.md 的 S1–S4。

### S2-1 没有可用性告警面

- 位置：`notify/notify@.service` 的挂载范围（`backup.service`、`backup.timer`、
  `backup-qos.service`、`webhook.service`）；`compose.yaml` 的 `restart: unless-stopped`。
- 依据：Docker 官方行为——健康检查进入 `unhealthy` 不会触发重启；`unless-stopped` 只处理
  进程退出。
- 影响：容器崩溃循环、健康检查长期失败、证书未续期、磁盘写满，这四种都不会有人收到消息。
  单人维护 + 现场在浴室，故障平均发现时间取决于"有没有人抱怨"。
- 修法：三层补齐，按性价比排序——① 外部可用性探测（零主机变更）；② 主机侧
  `check-health.timer`（容器状态 + `/healthz` + 磁盘 + 证书剩余天数，失败走既有
  `notify@.service`）；③ 可选：Caddy 访问日志的 5xx 计数。详见第 5 节 E 组。

### S2-2 备份不含不可再生的语音素材

- 位置：`backup/databases.txt` 只有两行数据库路径；`backup/backup-databases.sh` 只处理
  `.db`。
- 依据：`data/voice/assets/` 按内容哈希命名，规则行引用素材 ID；素材由人工上传
  （`ffmpeg` 转码在本地完成），服务端不合成（runbook「语音播报前置」）。
- 影响：数据库恢复后规则存在但素材缺失，播放失败；丢失的素材只能重新找源文件上传。
  数据库 171 MiB 与素材体积相比，素材才是"人工产出物"。
- 修法：把 `/opt/ntu-shower/data/voice` 纳入同一 restic 仓库的第二个快照路径（第 5 节 D 组）。
  临时缓解：今晚之前把 `data/voice` 手工拉回本机一份。

### S2-3 审计明文口令 + 备份不加密（两个决策叠加）

- 位置：ADR-0014（2026-10-01/11-22 两次确认"不脱敏、不截断，请求体原文全文落库"）、
  ADR-0018（restic 空口令）。
- 依据：`docs/architecture.md` 第 408–409 行——"审计表是受限存储：请求体与命令参数保留原文，
  包括浴室口令"。
- 影响：能读 R2 备份桶的人可以直接读到口令明文与完整审计原文；备份离开本机（异地副本）、
  出现第二名运维者、桶权限扩大，任一发生即触发 ADR-0018 的复核条件。
- 修法（三选一，必须由业主裁定，涉及改 ADR）：
  ① 备份加密（`restic key add` 加口令，口令进 SOPS）——推荐，改动集中在 infra；
  ② 审计侧对口令字段做哈希/掩码——会削弱审计价值，与 ADR-0014 冲突；
  ③ 明确接受并写下剩余风险与新复核条件——ADR-0018 已接近这个状态，但缺少"审计含明文口令"
  这一条显式记录。

### S2-4 编排缺资源上限与优雅停止窗口

- 位置：`compose.yaml`（无 `mem_limit` / `cpus` / `pids_limit` / `stop_grace_period`）。
- 依据：`server/app/serve.py` 的关闭序列要先把 1001 发给在线设备，再交还 uvicorn
  （第 19–33 行）；Docker 默认 `stop_grace_period` 10 秒后 SIGKILL。
- 影响：① 单容器内存失控（例如大 APK 上传、语音转码残留、查询放大）会触发主机 OOM，
  OOM killer 可能杀掉 Caddy 或 sshd；② 设备多时关闭过程可能超过 10 秒，被硬杀后设备端看到的是
  连接异常而非"部署断开"，重连行为退化。
- 修法：编排加 `mem_limit`、`pids_limit`、`stop_grace_period`（第 5 节 C 组）。**具体数值取决于
  主机内存，必须先采到 `free -m`。**

### S2-5 运维入口绑定 Windows + age 私钥

- 位置：`scripts/set-project-env.ps1`、`scripts/provision.ps1`（PowerShell）；
  `secrets/*.env.enc` 由服务器上的 age 私钥解密（`/root/.config/sops/age/keys.txt`）。
- 影响：改任意一个环境变量都要求"在你的 Windows 机器上、有 age 私钥、有 infra 部署私钥"。
  换机器、私钥丢失、或凌晨只想改一个开关时，这条路走不通——而它是**唯一**被支持的路径
  （直接改服务器 `.env` 会被 `check_env` 拒绝）。
- 修法：不建议为此引入 CI 化的秘密写入（扩大暴露面）。务实的做法是：
  ① 把"改 env"的操作步骤写成一页可复制的清单（含 `-Pull` 恢复路径）；
  ② 把 age 私钥与 infra 部署私钥的保管与恢复演练纳入季度演练；
  ③ 可选：给 `set-project-env.ps1` 配一个 Linux 等价脚本（同样的规范化 + 加密 + 推送逻辑），
  降低平台绑定。这一条属于工具面，不是服务器配置。

### S3-1 质量门与目标态不一致

见 2.7。属于代码结构改造（ADR-0028 迁移顺序第 7 项），与服务器配置无关，不要混做。

### S3-2 调试桥端口段上限 10 台

- 位置：`compose.yaml` 第 48–50 行、`app/core/config.py` 的 `bridge_base_port=15555`。
- 影响：第 11 台设备 bridge 打开时端口不可用。业务（开阀、状态、语音、OTA）不受影响。
- 修法：若设备数会超过 10，扩端口段需同时改编排与 `bridge_base_port`，并确认 UFW 不受影响
  （只绑回环，不涉及 UFW）。属于"加设备前再看"，不是现在改。

### S3-3 部署链的原子性依赖单机锁与健康检查

- 位置：`deploy.sh` 的 `flock`、`wait_healthy`（60 × 3 秒）、自动回退。
- 评价：设计合理，但**没有"发布后业务冒烟"**——`/healthz` 只返回 `status/name/version`，
  证明"进程活着 + 版本对了"，不证明"设备能连上、库能读、语音能下发"。
- 修法：在 `deploy.yml` 的 `verify-url` 输入里指一个更"有内容"的只读端点（例如
  `/api/v1/doors` 的 HTTP 200），成本极低。**注意**：这是 .github 共享工作流的使用方式变化，
  不是改共享工作流本身。

### S4 级（记下即可，不必现在动）

- `journald` 未设 `SystemMaxUse`（走默认 10%，大磁盘上可能占几个 GB）。
- swap 未设 `vm.swappiness`。
- 未显式声明时间同步（依赖发行版默认）。
- webhook 监听 `0.0.0.0:9000`（UFW 已限来源，属纵深防御可收紧项）。

## 4. 分阶段改造建议

排序原则：**先让故障可见，再让故障可恢复，最后才动结构。** 对一个单人维护、现场不可见的系统，
告警的价值高于任何代码整洁度。

### Phase 0：只读基线（今晚到明早，零风险）

| 项 | 内容 |
|---|---|
| 目标 | 把"现场到底什么样"变成事实：主机规格、磁盘、内存、证书、备份快照、unit 状态、容器状态 |
| 影响面 | 无（只读命令，第 9 节附录 A） |
| 优先级 | P0 |
| 验证 | 输出一份 30 行以内的现状快照，与第 2 节的"声明现状"逐项对账，标出不一致 |
| 回滚 | 不需要 |

另加一件本地事：在开发机跑 `sh scripts/check.sh`，确认基线全绿（AGENTS.md 开工第 2 条）。
本次沙箱无法执行（见 1.2）。

### Phase 1：可见性与资源边界（1–2 周，全部低风险）

| # | 改动 | 目标 | 影响面 | 优先级 | 验证 | 回滚 |
|---|---|---|---|---|---|---|
| 1.1 | 外部可用性探测（UptimeRobot 或同类）监控两个 URL | 故障 5 分钟内可知 | 无主机变更 | P0 | 手动停容器 60 秒，收到告警 | 删除监控项 |
| 1.2 | 主机 `check-health.timer`（容器 + `/healthz` + 磁盘 + 证书天数 → 企微） | 覆盖容器不健康、磁盘、证书 | 新增 2 个 unit + 1 个脚本 | P0 | `systemctl start check-health.service`，人为制造一种失败看是否告警 | 停用并删除 unit |
| 1.3 | 编排加 `mem_limit` / `pids_limit` / `stop_grace_period` | 防单容器拖垮主机、给优雅关闭留窗口 | 需一次发布，容器重启 | P1 | `docker stats --no-stream`、`/healthz` 版本、设备回连日志 | `git revert` 或 `deploy.sh ntu-shower rollback` |
| 1.4 | journald 加 `SystemMaxUse=1G` | 日志占用可预期 | journald 重启（约 1 秒） | P2 | `journalctl --disk-usage` | 删除 drop-in 并重启 |
| 1.5 | 备份范围加 `data/voice` | 不可再生资产可恢复 | 备份时长增加（首轮全量） | P1 | `restic snapshots` 出现第二条路径；抽一个素材恢复到 `/tmp` 比对哈希 | 还原脚本后 `bootstrap.sh` |

### Phase 2：恢复能力与安全决策（2–4 周）

| # | 改动 | 目标 | 影响面 | 优先级 | 验证 | 回滚 |
|---|---|---|---|---|---|---|
| 2.1 | 备份加密（`restic key add` 加口令，口令入 SOPS） | 消除"能读桶即能读口令" | 需改 ADR-0018；恢复流程多一步口令 | P1 | 用新口令 `restic snapshots` 与一次临时目录恢复 | 保留空口令 key 24 小时后再移除；失败即回退口令 |
| 2.2 | 恢复演练制度化（季度，已有要求但需留证据） | 证明备份链路没坏 | 无生产变更 | P1 | 演练记录：快照 ID、耗时、`integrity_check`、抽查业务读数 | — |
| 2.3 | 发布后业务冒烟（`verify-url` 指向只读业务端点） | 发布"版本对"升级为"业务通" | 无 | P2 | 故意发一版坏的，确认 deploy job 失败 | 改回 `/healthz` |
| 2.4 | 运维入口降平台绑定（Linux 等价脚本或固化清单） | 换机也能改配置 | 工具面，无运行时影响 | P2 | 在 WSL 或 Linux 机跑 `-Pull` 等价流程 | 删除脚本 |
| 2.5 | 审计明文口令的裁定（加密 or 脱敏 or 记录例外） | 关掉 S2-3 | 需改 ADR-0014 或 0018 | P2 | 决策记录 + 威胁模型表更新 | ADR 可回退 |

### Phase 3：结构改造（单独立项，不与服务器配置混做）

| # | 改动 | 目标 | 影响面 | 优先级 | 验证 | 回滚 |
|---|---|---|---|---|---|---|
| 3.1 | import-linter 12 → 2–3 条 | 降低模块边界维护成本 | 全服务端 | P3 | `uv run lint-imports` 全绿 | 恢复 `pyproject.toml` 契约段 |
| 3.2 | 覆盖率 96/98 → 80/70/70 | 门禁与结构匹配 | 三端测试 | P3 | CI 输出 | 一次性上调回原值（ADR 允许的是一次性切换，不是来回切） |
| 3.3 | 设备端 71 条 JaCoCo 豁免收缩 | 让覆盖率数字有意义 | 设备端测试 | P3 | `jacocoUnitTestCoverageVerification` | 恢复豁免清单 |
| 3.4 | 调试桥端口段扩容 | 支撑 >10 台 | 编排 + 配置 | P3 | 第 11 台设备 bridge 打开成功 | 改回原段 |

**为什么把 Phase 3 单独拎出来**：ADR-0028 明确规定"重构期间保留现有高门槛；不得在重构中途
全局降低门槛"。把覆盖率和架构收缩跟服务器配置放在一个变更里，会让"排查线上问题"和"排查门禁
失败"两条线索绞在一起——单人维护下这是最贵的成本。

## 5. 服务器配置调整清单

### 5.0 三条铁律（先读这段，再执行任何命令）

1. **一切改动从仓库出发。** `/etc` 的变更必须同步回 `infra/cloud-init/user-data`
   （infra README 第 227 行："`cloud-init/user-data` 是主机初始化的唯一事实源"）；
   `/opt/<项目>` 下的 `.env` 与 `compose.yaml` 不得手改（`deploy.sh` 的 `check_env` 会拒绝，
   或者下次发布把它冲掉）。
2. **每个改动前先备份，备份放在 `/root/backup/<日期>/`，不进 `/etc`。**
   回滚命令必须当场写在变更记录里，而不是"到时候再想"。
3. **一次只改一项，改完立刻验证，验证不过立刻回滚。** 单人维护 + 无告警面的情况下，
   两项一起改，出问题时分不清是谁的锅。

下面每项都标了**确认级别**：

- 🟢 **只读**：可直接执行，不改任何状态；
- 🟡 **需你确认**：涉及服务器写入，必须你点头并在你在场的时间窗执行；
- 🔴 **需先决策**：涉及改 ADR 或改契约，先定方案再动手。

### A 组：零变更核实（今晚之后、动手之前的任何时间）

这一组全部只读，用来把第 2 节的"声明现状"变成"实际现状"。

```bash
# A1 主机规格与负载
ssh root@ryanliu.cn 'nproc; free -m; df -h /; uptime; timedatectl'

# A2 容器与镜像
ssh root@ryanliu.cn 'docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Image}}"'
ssh root@ryanliu.cn 'docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.ID}}\t{{.CreatedSince}}"'

# A3 编排的实际生效配置（确认 compose.env 被正确加载）
ssh root@ryanliu.cn 'cd /opt/ntu-shower && docker compose --env-file compose.env config --format json | head -60'

# A4 磁盘占用分布
ssh root@ryanliu.cn 'du -sh /var/lib/docker /var/log/journal /opt/*/data 2>/dev/null'

# A5 日志占用与 unit 状态
ssh root@ryanliu.cn 'journalctl --disk-usage; systemctl list-units --failed --no-pager; systemctl list-timers --no-pager'

# A6 证书剩余天数（本机解析，不依赖 DNS）
ssh root@ryanliu.cn 'echo | openssl s_client -connect 127.0.0.1:443 -servername ntu-shower.ryanliu.cn 2>/dev/null | openssl x509 -noout -dates'

# A7 备份快照与最近一次执行
ssh root@ryanliu.cn 'journalctl -u backup.service -n 40 --no-pager'
ssh root@ryanliu.cn 'set -a; . /opt/infra/backup/backup.env; set +a; \
  RESTIC_REPOSITORY="${RESTIC_REPOSITORY_BASE%/}/ntu-shower" restic --insecure-no-password snapshots --latest 5'

# A8 无人值守升级是否覆盖 Docker 仓库（结论决定要不要做 F2）
ssh root@ryanliu.cn 'grep -n "Allowed-Origins" -A 12 /etc/apt/apt.conf.d/50unattended-upgrades'
ssh root@ryanliu.cn 'grep -h "^Origin:" /var/lib/apt/lists/*docker*Release 2>/dev/null | sort -u'

# A9 防火墙与监听面
ssh root@ryanliu.cn 'ufw status numbered; ss -lntp | grep -v 127.0.0.1'

# A10 语音素材体积（决定 Phase 1.5 的备份耗时）
ssh root@ryanliu.cn 'du -sh /opt/ntu-shower/data/voice /opt/ntu-shower/data/ota_releases 2>/dev/null; \
  find /opt/ntu-shower/data/voice/assets -type f | wc -l'
```

### B 组：主机参数（改 `/etc`，需同步回 cloud-init）

#### B1 journald 日志上限 🟡

- **改哪里**：新增 `/etc/systemd/journald.conf.d/60-size.conf`；仓库侧同步在
  `infra/cloud-init/user-data` 的 `write_files` 增加同内容一项。
- **为什么**：现在走默认上限（约 `/var` 的 10%），大磁盘上可能几个 GB；容器日志全部走 journald，
  没有上限就没有"日志占满磁盘导致 SQLite 写失败"这条风险的边界。
- **命令**（服务器）：

```bash
# 备份
install -d -m 700 /root/backup/20261218
[ -f /etc/systemd/journald.conf.d/60-size.conf ] && \
  cp -a /etc/systemd/journald.conf.d/60-size.conf /root/backup/20261218/ || true

# 写入
install -d -m 755 /etc/systemd/journald.conf.d
cat > /etc/systemd/journald.conf.d/60-size.conf <<'EOF'
[Journal]
SystemMaxUse=1G
SystemMaxFileSize=100M
EOF

# 生效并验证
systemctl restart systemd-journald
journalctl --disk-usage
journalctl CONTAINER_NAME=ntu-shower-ntu-shower-1 -n 5 --no-pager   # 确认容器日志仍可读
```

- **回滚**：`rm -f /etc/systemd/journald.conf.d/60-size.conf && systemctl restart systemd-journald`
- **风险**：journald 重启期间约 1 秒不接收日志；Docker 的 journald 驱动会自动重连。
  不影响应用，不影响容器。
- **验证要求**：`journalctl --disk-usage` 显示上限生效；容器日志仍可按 `CONTAINER_NAME` 查询。

#### B2 swap 与 swappiness 🟡（可选）

- **改哪里**：`/etc/sysctl.d/60-swappiness.conf`（`vm.swappiness=10`），或 `/etc/fstab` 里调 swap 大小。
- **为什么**：默认 `swappiness=60` 在有 SQLite 的主机上偏激进，冷数据换出会拖慢请求；
  但 1 GiB swap 对内存紧张的场景又是兜底。**是否要改取决于 A1 采到的内存与 swap 使用率**——
  如果 `free -m` 显示 swap 长期为 0、内存余量 >40%，这项可以不做。
- **命令**：

```bash
echo 'vm.swappiness=10' > /etc/sysctl.d/60-swappiness.conf
sysctl --system
cat /proc/sys/vm/swappiness
```

- **回滚**：`rm -f /etc/sysctl.d/60-swappiness.conf && sysctl --system`
- **注意**：`sysctl --system` 会重新应用所有 sysctl 文件，属于低风险但非零；建议在维护窗口做。

#### B3 时间同步显式化 🟡（可选）

- **改哪里**：`timedatectl set-ntp true`（Ubuntu 默认已开），并在 cloud-init 里显式 `timezone` +
  安装 `chrony` 或保持 `systemd-timesyncd`。
- **为什么**：服务端时间轴是 RFC 3339 UTC，设备轴换算是靠"设备墙钟 + 偏差"完成的
  （`docs/architecture.md`「时间轴与口径」）。主机时钟漂移会污染 `captured_at` 与偏差计算。
- **验证**：`timedatectl` 的 `System clock synchronized: yes`，`chronyc tracking` 或
  `timedatectl timesync-status`。
- **回滚**：一般不需要；改回 `timedatectl set-ntp false`（不推荐）。

### C 组：应用编排（改 ntu-shower 仓库，走 CI 自动部署）

#### C1 资源上限 + 优雅停止窗口 🟡

- **改哪里**：`ntu-shower/compose.yaml` 的 `ntu-shower` 服务（`migrate` 服务不需要）。
- **为什么**：见 S2-4。**数值必须先采到 A1 的内存**，不要照抄下面示例。

```yaml
  ntu-shower:
    # ... 现有字段保持不变 ...
    stop_grace_period: 30s      # 给 serve.py 的 1001 关闭序列留时间（默认 10 秒即 SIGKILL）
    mem_limit: 1g               # 示例值：按主机内存的 50% 取整，且需 > 峰值 RSS 的 1.5 倍
    memswap_limit: 1g           # 与 mem_limit 相等 = 不额外用 swap
    pids_limit: 256             # 防 fork 炸弹与线程泄漏
```

- **执行顺序**：
  1. 采 A1，记录 `free -m` 的实际值；
  2. 改 `compose.yaml` → 本地跑 `docker compose config` 校验语法；
  3. 提交（`feat(server): ...` 或 `build(server): ...`，一个提交只做这一件事）→ 推 `main`
     → CI 构建 → 自动部署；
  4. 观察：`docker stats --no-stream`、`/healthz`、设备回连日志。
- **验证方式**：

```bash
curl -fsS https://ntu-shower.ryanliu.cn/healthz
ssh root@ryanliu.cn 'docker stats --no-stream --format "table {{.Name}}\t{{.MemUsage}}\t{{.PIDs}}"'
ssh root@ryanliu.cn 'journalctl CONTAINER_NAME=ntu-shower-ntu-shower-1 -n 30 --no-pager'  # 看 WebSocket 回连
```

- **回滚**：`ssh root@ryanliu.cn '/usr/local/bin/deploy.sh ntu-shower rollback'`
  （用本机 `previous` 镜像，不依赖 ACR）；或 `git revert` 后重新推。
- **风险**：`mem_limit` 过低会在上传大 APK / 大批量查询时被 OOM kill，表现是容器重启循环。
  所以这条**必须**先有 A1 的数据；`stop_grace_period` 本身几乎无风险。

#### C2 发布后业务冒烟（改 .github 使用方式，不改共享工作流）🟡

- **改哪里**：`ntu-shower/.github/workflows/docker.yml` 的 `deploy` job，加 `verify-url` 输入。
- **为什么**：现在部署成功的判据是容器 running/healthy + 版本号，不证明业务可用。
- **做法**：`with: { hook: deploy-ntu-shower, digest: ..., verify-url: "https://ntu-shower.ryanliu.cn/api/v1/doors" }`
  ——该端点是公开只读（`docs/architecture.md` 鉴权表），200 即证明"库能读、路由活着"。
- **验证**：故意推一版会在启动时失败的代码，确认 deploy job 变红而不是绿。
- **回滚**：删掉 `verify-url` 一行。

### D 组：备份范围（改 infra 脚本 + `bootstrap.sh`）

#### D1 把语音素材纳入每日备份 🟡

- **改哪里**：`infra/backup/backup-databases.sh`（新增资产快照段）与
  `infra/backup/databases.txt`（或新增 `assets.txt` 清单）。
- **为什么**：见 S2-2。素材不可再生，体积远小于数据库（先按 A10 采）。
- **最小可行做法**（不改现有函数，只追加一段）：

```bash
# 在 backup_project 之外新增：同仓库、固定路径、独立 tag
backup_assets() {
  local name=$1 dir=$2
  : "${RESTIC_REPOSITORY_BASE:?}"
  export RESTIC_REPOSITORY="${RESTIC_REPOSITORY_BASE%/}/$name"
  [ -d "$dir" ] || { fail "$name: assets not found: $dir"; return 1; }
  "${RESTIC[@]}" cat config >/dev/null 2>&1 || "${RESTIC[@]}" init || return 1
  "${RESTIC[@]}" backup "$dir" --tag "$name-assets" || return 1
  "${RESTIC[@]}" forget --keep-daily "$KEEP_DAILY" --keep-weekly "$KEEP_WEEKLY" \
    --keep-monthly "$KEEP_MONTHLY" || return 1
}
```

  注意两点（写进提交信息）：
  1. `forget` 不带 `--tag` 过滤，会同时管理该仓库内所有快照的保留策略——这正是我们要的
     （同一个仓库、同一套日/周/月），但**必须确认**不会误删数据库快照；
  2. `backup.service` 是 `ProtectSystem=strict`，读取 `/opt/ntu-shower/data/voice` 属只读访问，
     `www-data` 与容器同 uid（33），权限上不需要新的 `ReadWritePaths`。

- **执行**：

```bash
# 服务器侧：同步脚本（bootstrap 会重装 /usr/local/bin/backup-databases）
# 注意：bootstrap.sh 可重复执行，但会重建 Caddy、重启 webhook、重部署站点（infra README 第 216 行）
```

  推荐顺序：本地改脚本 → 走 infra 的正常发布流程 → 在服务器上执行 `bootstrap.sh` →
  `systemctl start backup.service` 手工触发一次 → 验证。
- **验证**：

```bash
ssh root@ryanliu.cn 'systemctl start backup.service; journalctl -u backup.service -n 60 --no-pager'
ssh root@ryanliu.cn 'set -a; . /opt/infra/backup/backup.env; set +a; \
  RESTIC_REPOSITORY="${RESTIC_REPOSITORY_BASE%/}/ntu-shower" restic --insecure-no-password snapshots --latest 5'
```

- **回滚**：`git revert` 后再次 `bootstrap.sh`；已写入的快照不影响恢复，可 `restic forget <id>` 清理。
- **风险**：首轮全量上传受 `backup-qos.service` 限速（保底 150 kbit、可借到 3000 kbit，
  infra README 第 121–123 行），但服务端**不限速**——首轮可能持续较久。

#### D2 恢复演练留证据 🟡（不改生产，改流程）

- **命令**（runbook 第 193–198 行已有，这里补"抽一个素材"）：

```bash
ssh root@ryanliu.cn 'set -a; . /opt/infra/backup/backup.env; set +a; \
  RESTIC_REPOSITORY="${RESTIC_REPOSITORY_BASE%/}/ntu-shower" restic --insecure-no-password \
  restore latest --target /tmp/restore; \
  sqlite3 /tmp/restore/var/lib/backup/ntu-shower.db "PRAGMA integrity_check;"; \
  ls /tmp/restore/opt/ntu-shower/data/voice/assets | head'
```

- **注意**：`/tmp` 是临时目录，演练后清理；生产机只读原则允许"恢复到 `/tmp` 并读取"，
  不允许在 `/opt` 下演练（AGENTS.md「生产边界」）。

### E 组：告警（新增资产，收益最高）

#### E1 外部可用性探测 🟢→🟡（零主机变更）

- **做什么**：在 UptimeRobot / BetterStack 之类注册两个 HTTP(s) 监控：
  `https://ryanliu.cn/healthz`（Caddy 自身）与 `https://ntu-shower.ryanliu.cn/healthz`（应用到端到端）。
  间隔 5 分钟，告警发邮件 + 企业微信（已有机器人可复用）。
- **为什么**：这是唯一能覆盖"整机失联、DNS 错误、证书过期、Caddy 挂掉"的手段，
  且完全不需要动服务器。
- **验证**：手动 `docker stop` 业务容器 60 秒，应收到告警；`docker start` 后收到恢复通知。
- **注意**：`/healthz` 是公开端点，不泄露业务信息（只返回 status/name/version）；
  但它会暴露版本号——如果你不希望公开版本号，改成监控 `/api/v1/doors` 的 200 即可。

#### E2 主机侧健康检查 timer 🟡

- **改哪里**：新增 `/usr/local/bin/check-health`、`/etc/systemd/system/check-health.service`、
  `check-health.timer`；并把这些文件同步进 infra 仓库（`bootstrap.sh` 安装）。
- **为什么**：容器 `unhealthy` 不会自动重启也不会告警；磁盘与证书也需要阈值提醒。
- **草案**（容器名取自 runbook 第 52 行，是 compose 项目的默认命名）：

```bash
#!/bin/bash
set -uo pipefail
fail=0
note() { printf '%s\n' "$*"; fail=1; }

# 1) 业务容器健康
state=$(docker inspect --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
  ntu-shower-ntu-shower-1 2>/dev/null || echo missing)
[ "$state" = healthy ] || note "container: $state"

# 2) 应用端到端
curl -fsS --max-time 5 https://ntu-shower.ryanliu.cn/healthz >/dev/null || note "healthz failed"

# 3) 根分区水位
use=$(df --output=pcent / | tail -1 | tr -dc '0-9')
[ "${use:-100}" -lt 85 ] || note "disk ${use}%"

# 4) 证书剩余天数
end=$(echo | openssl s_client -connect 127.0.0.1:443 -servername ntu-shower.ryanliu.cn 2>/dev/null \
  | openssl x509 -noout -enddate | cut -d= -f2)
days=$(( ( $(date -d "$end" +%s) - $(date +%s) ) / 86400 ))
[ "$days" -ge 14 ] || note "cert ${days}d"

exit "$fail"
```

```ini
# /etc/systemd/system/check-health.service
[Unit]
Description=Host and application health probe
OnFailure=notify@%n.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/check-health
```

```ini
# /etc/systemd/system/check-health.timer
[Unit]
Description=Run health probe every 15 minutes

[Timer]
OnCalendar=*:0/15
Persistent=true

[Install]
WantedBy=timers.target
```

- **启用与验证**：

```bash
install -m 755 check-health /usr/local/bin/check-health
install -m 644 check-health.service /etc/systemd/system/check-health.service
install -m 644 check-health.timer /etc/systemd/system/check-health.timer
systemctl daemon-reload
systemctl enable --now check-health.timer
systemctl start check-health.service; echo "exit=$?"      # 正常应为 0
# 故意制造失败：把阈值临时改严或 df 判定改错，确认企微收到消息，然后改回
```

- **回滚**：`systemctl disable --now check-health.timer && rm -f /etc/systemd/system/check-health.*
  /usr/local/bin/check-health && systemctl daemon-reload`
- **风险**：低。唯一要小心的是 `notify@.service` 的 2048 字节文本上限——脚本输出要短
  （已经在草案里控制为单行原因）。
- **配套**：把这三个文件写进 `bootstrap.sh` 与 `cloud-init/user-data` 的资产列表，
  否则下次重装服务器就丢了（infra README 第 227 行）。

### F 组：安全与身份

#### F1 Docker 安全更新的自动覆盖 🟡（先由 A8 定论）

- **现状待核实**：Ubuntu 的 `unattended-upgrades` 默认只覆盖 Ubuntu 官方安全源；
  Docker CE 来自 `mirrors.aliyun.com/docker-ce`，**很可能不在** `Allowed-Origins` 里。
  A8 的两条命令会给出确定答案（`Origin:` 字段的确切字符串必须来自 Release 文件，不能猜）。
- **改哪里**：`/etc/apt/apt.conf.d/54-docker-security`（新增），并在 cloud-init 同步。
- **做法**（`<Origin>` 用 A8 查到的实际值替换）：

```ini
Unattended-Upgrade::Allowed-Origins {
    "<Origin>:stable";
};
```

- **验证**：`unattended-upgrade --dry-run -d 2>&1 | grep -i docker`，应看到 docker-ce 被纳入。
- **回滚**：删除该文件。
- **风险**：Docker 引擎自动升级会重启 `dockerd`；`live-restore: true` 已开启（cloud-init 第 77 行），
  容器在 dockerd 重启时不退出，但升级期间新建容器会失败。建议把自动升级限制在维护窗口
  （已有 04:00 自动重启窗口，可复用）。**这一项我建议先只"纳入监控"、不"纳入自动安装"**，
  等有一轮人工升级经验后再放开。

#### F2 非 root 运维账户 🟡（可选项，我的建议是先不做）

- **澄清**：应用容器已经是非 root（33:33 / 82:82）。真正以 root 运行的是 webhook 与 deploy.sh。
  增加一个 `ops` 用户 + `sudo` 并不会降低这两个进程的权限，只会改变"你登录用哪个账号"。
- **若要做**：`adduser ops` → `usermod -aG sudo ops` → 拷入公钥 → 关闭 root 登录
  （`PermitRootLogin no`）→ 验证 `ssh ops@ryanliu.cn` 可用后再关。
- **风险**：**这是最容易把自己锁在门外的改动**。必须在有云控制台 VNC 可用、且你本人在场时做；
  顺序错了（先关 root 再验证 ops）就回不去了。
- **建议**：单人维护 + 仅密钥登录的前提下，`PermitRootLogin prohibit-password` 已经是合理状态；
  真正值得做的是**把 sudo 与会话审计留痕**（`/var/log/auth.log` 已在 journald）。
  这一项我列为"可以做，但不优先"。

#### F3 webhook 监听地址收紧 🟡（纵深防御，低优先）

- **改哪里**：`infra/webhook/webhook.service` 的 `ExecStart`，`-ip 0.0.0.0` → `-ip 172.18.0.1`
  （即 `web` 网络的网关地址，Caddy 正是通过 `WEBHOOK_HOST` 访问它）。
- **为什么**：现在依赖 UFW 限制来源。改成只监听网关地址后，即使 UFW 规则被误删，
  公网也连不上。
- **验证**：推一次小改动，确认 CI 的 deploy job 仍能成功；`ss -lntp | grep 9000` 只显示
  `172.18.0.1:9000`。
- **回滚**：改回 `0.0.0.0` 并 `systemctl restart webhook`。
- **风险**：如果 `BOOTSTRAP` 重建网络或网关地址变化（`bootstrap.sh` 第 103 行取 `Gateway`），
  监听地址会错，**部署链会断**。这是"为了降风险而增加单点"的典型例子，所以我把它排到最后。

### G 组：容量与迁移（只在有明确目标时做）

| 场景 | 需要动什么 | 关键约束 | 确认级别 |
|---|---|---|---|
| 加内存/换机型 | 新建实例 → 同 VPC（ACR VPC 端点必须可达）→ 装 cloud-init → `provision.ps1` → 切 DNS | `web` 网络固定 `172.18.0.0/16`；cloud-init 只在首启生效 | 🔴 需你确认并给维护窗口 |
| 换域名 | Caddy 站点文件 + Cloudflare DNS + **APK 重建并 OTA** | 域名编译进 APK（`buildConfigField SERVER_DOMAIN`），服务端换域名不会让在网设备自动切 | 🔴 需你确认 |
| 扩调试端口段 | `compose.yaml` 端口段 + `bridge_base_port` | 只绑回环，不涉及 UFW；改动即发布 | 🟡 |
| 加设备 | 无（<10 台）；>10 台做上一行 | ANDROID_ID 为唯一键，注册走 claim 令牌 | 🟢 |

## 6. 必须先得到你确认才能执行的清单

以下每一项都会写服务器或改变线上行为，**我不会自行执行，也不建议你在没有旁路手段时执行**：

1. 新增 `check-health.timer` 与脚本（E2）——写入 `/usr/local/bin` 与 `/etc/systemd/system`。
2. 修改 journald 上限（B1）——写 `/etc/systemd/journald.conf.d`，重启 journald。
3. 修改 swappiness / 时间同步（B2、B3）——写 `/etc/sysctl.d`。
4. 编排加 `mem_limit` / `pids_limit` / `stop_grace_period`（C1）——触发一次生产发布。
5. 发布流程加 `verify-url`（C2）——改变"什么算部署成功"的判据。
6. 备份范围扩到语音素材（D1）——写 `/usr/local/bin` 与备份脚本，下一次备份的行为改变。
7. 备份加密（Phase 2.1）——改 ADR-0018，改恢复流程，需先在临时仓库演练。
8. 审计明文口令的裁定（Phase 2.5）——改 ADR-0014，影响"审计能不能当证据"。
9. Docker 安全更新纳入自动安装（F1）——可能触发 dockerd 重启。
10. SSH 关闭 root 登录（F2）——有把自己锁在外面的风险，必须云控制台可用 + 你本人在场。
11. webhook 监听地址收紧（F3）——部署链单点，出错即无法发布。
12. 服务器迁移、换域名、DNS 切换（G 组）——涉及停机与设备 OTA。

按 AGENTS.md 的停止条件，以上任何一项都需要"向人类确认后"才能继续，且不得绕过质量门、
不得省略备份与回滚步骤。

## 7. 要真正动手还缺哪些信息

| # | 缺失信息 | 为什么需要 | 不给会怎样 |
|---|---|---|---|
| 1 | **你原本想改的具体一项**（或 1–3 条可衡量的目标） | 六类调整的代价差一个量级（改日志上限 2 分钟，改备份加密 2 小时，迁移整机 2 小时+停机） | 只能给方案集，无法给"今天做什么" |
| 2 | **是否提供 SSH 访问、由谁执行** | 所有主机侧改动都要有人在服务器上执行；我可以只出命令，也可以在你授权后执行 | 只能停在"清单"这一步 |
| 3 | **你的开发机是否 Windows + 是否有 age 私钥与 infra 部署私钥** | 改 env 的唯一支持路径是 `set-project-env.ps1` | 改不了任何环境变量；或被迫走"直接改服务器"的禁止路径 |
| 4 | **主机规格**（CPU / 内存 / 磁盘 / 带宽）与当前使用率 | `mem_limit` 数值、备份耗时、日志上限都依赖它 | C1 无法给出安全数值，只能占位 |
| 5 | **并发设备数与未来上限** | 决定是否要做端口段扩容；决定 10 秒关闭窗口是否够 | 设备一多就会撞到 10 台端口上限 |
| 6 | **能否接受修改 ADR-0018（备份加密）** | 决定 S2-3 走哪条路 | 审计明文口令与明文备份继续并存 |
| 7 | **审计里的浴室口令是否必须保持明文** | ADR-0014 已两次确认"不脱敏"，推翻它需要业主裁定 | 无法动 S2-3 的根因 |
| 8 | **维护窗口**（浴室使用时段、可以停多久） | 发布、迁移、备份加密演练都需要窗口 | 只能在低峰期"试一下"，风险不可控 |
| 9 | **R2 桶的访问名单**（除你之外还有谁能读） | ADR-0018 的复核条件之一是"备份桶权限扩大" | 无法判断 S2-3 当前是否已经是现实风险 |
| 10 | **你是否接受 root-only 运维** | 决定 F2 做不做 | 我按"先不做"处理（推荐） |
| 11 | **是否要外部托管监控**（第三方厂商标识你的域名） | E1 需要把两个 `/healthz` URL 交给第三方 | 只能用主机侧定时探测，整机失联时探测也一起死 |
| 12 | **基线门禁是否全绿**（你本地 `sh scripts/check.sh` 的结果） | AGENTS.md 要求开工前确认；本次沙箱无法执行 | 任何代码改动都可能在 CI 上炸，浪费一轮 |

## 8. 明早建议的前 30 分钟

1. 跑附录 A 的 A1–A10，把输出贴到一起（这就是"现状快照"）。
2. 在开发机跑 `sh scripts/check.sh`，记录结果。
3. 回答第 7 节的第 1、2、3 条（其余可以慢慢补）。
4. 从下面这张表里挑一个方向，我据此把方案收敛成一个可执行的变更单：

| 你的一句话目标 | 对应动作 | 预计动静 |
|---|---|---|
| "别再等别人告诉我挂了" | E1 + E2 + C2 | 零停机，30 分钟 |
| "备份要能真的恢复出完整系统" | D1 + D2 + Phase 2.1 | 一次备份窗口，无停机 |
| "一台机器别拖垮整机" | C1（需 A1 数据） | 一次重启（约 30 秒） |
| "备份别把口令泄了" | Phase 2.1，需改 ADR + 演练 | 无停机，但需谨慎 |
| "换台更大的机器" | G 组迁移 | 停机 + DNS 切换 |
| "代码结构该收拾了" | Phase 3 单独立项 | 长周期，与运维无关 |

## 9. 附录

### 附录 A：只读诊断命令全集

见第 5 节 A 组（A1–A10）。全部只读，不含任何写入、重启或部署动作。执行后可得到：
主机规格与负载、容器与镜像、生效中的编排配置、磁盘分布、日志占用、失败 unit、证书有效期、
备份快照、无人值守升级覆盖范围、防火墙与监听面、语音素材规模。

建议把输出保存为一份文本（`ssh ... > 2026-12-18-baseline.txt`），作为后续任何变更的"变更前状态"。

### 附录 B：证据索引

| 事实 | 位置 |
|---|---|
| 容器非 root、只读根、丢弃能力 | `ntu-shower/compose.yaml` 第 14–27、36–61 行 |
| 单进程设计与横向扩容前提 | `ntu-shower/Dockerfile` 第 45–49 行 |
| 关闭序列先发 1001 | `ntu-shower/server/app/serve.py` 第 19–33 行 |
| 存活探针与版本字段 | `ntu-shower/server/app/main.py` 第 271–273 行 |
| 审计保留 / OTA 保留 / 会话超时 / 注册令牌 | `ntu-shower/server/app/core/config.py` 第 36–41、74–89 行 |
| SQLite PRAGMA（WAL、busy_timeout、外键） | `ntu-shower/server/app/db/engine.py` 第 25–27 行 |
| 部署校验 env 一致性 | `infra/scripts/deploy.sh` 第 238–255 行 |
| 部署锁与健康轮询 | `infra/scripts/deploy.sh` 第 76–78、130–136 行 |
| 发布记录与回滚 | `infra/scripts/deploy.sh` 第 177–209、382–423 行 |
| webhook 以 root 运行、监听 9000 | `infra/webhook/webhook.service` 第 6–12 行 |
| 钩子清单与 HMAC 校验 | `infra/webhook/hooks.json` |
| Caddy 非 root + 只读 + NET_BIND_SERVICE | `infra/caddy/compose.yaml` 第 6–31 行 |
| 安全响应头与 CSP | `infra/caddy/conf/Caddyfile` 第 13–20 行；`ntu-shower.ryanliu.cn.caddy` 第 5 行 |
| 上传体积上限 | `ntu-shower.ryanliu.cn.caddy` 第 7–13 行 |
| 主机初始化（SSH/UFW/swap/journald/自动重启） | `infra/cloud-init/user-data` 第 73–123 行 |
| 备份策略与完整性校验 | `infra/backup/backup-databases.sh` 第 19–22、51–84 行 |
| 备份以 www-data 运行、只读系统 | `infra/backup/backup.service` 第 11–27 行 |
| 数据库清单只有两个 .db | `infra/backup/databases.txt` |
| 失败通知只覆盖 4 个 unit | `infra/notify/notify@.service`；`infra/README.md` 第 113 行 |
| 备份不加密的决策与复核条件 | `ntu-shower/docs/adr/0018-backup-no-encryption.md` |
| 审计不脱敏的决策 | `ntu-shower/docs/adr/0014-observability.md` 第 37–43 行 |
| 质量门目标与迁移顺序 | `ntu-shower/docs/adr/0028-quality-gates.md` |
| 覆盖率 96 / 98 的实际门槛 | `server/pyproject.toml` 第 127、135 行；`android/app/build.gradle.kts` 第 284 行 |
| 设备端 API 19 冻结与依赖上限 | `android/app/build.gradle.kts` 第 42–43、254–256 行 |
| 时区轴与不变量 | `ntu-shower/docs/architecture.md`「时间轴与口径」「不变量」 |
| 限流口径 | `ntu-shower/docs/architecture.md` 第 424 行 |
| 发布/回滚/恢复/排障步骤 | `ntu-shower/docs/runbook.md` 第 74–99、174–198、222–345 行 |
| 变更操作总表 | `infra/README.md` 第 75–91 行 |

### 附录 C：状态等级（沿用 AGENTS.md）

| 级别 | 定义 | 本次处置 |
|---|---|---|
| S1 | 数据丢失、安全事件、服务不可用、设备失控、契约破坏 | 本次未发现处于 S1 状态的问题 |
| S2 | 关键功能错误、不可回滚部署、规范冲突、事实错误、失效链接、关键路径缺测试 | 5 项，见第 0 节与第 3 节；建议 Phase 1–2 内处理 |
| S3 | 歧义、风格不一致、缺少示例、文案不清 | 3 项，随改造周期处理 |
| S4 | 文字、样式、体验问题 | 4 项，排期 |

### 附录 D：本次未验证、需现场核对的声明

以下结论来自 infra 仓库声明，未经现场验证。附录 A 的采集结果若与之不符，**以现场为准**，
并把差异反馈回 infra 仓库修正：

1. `web` 网络为 `172.18.0.0/16` 且 Caddy 在其中（`bootstrap.sh` 第 100–108 行）。
2. UFW 规则已含 80/443/22 与 `9000 from 172.18.0.0/16`。
3. `backup.timer` 处于 enabled + active 状态，最近一次 05:00 执行成功。
4. 证书由 Cloudflare DNS challenge 签发且自动续期。
5. `unattended-upgrades` 的实际覆盖源（A8 会给出定论）。
6. 主机已启用时间同步且无漂移。

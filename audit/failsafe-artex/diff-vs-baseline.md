# 与已审 ARTEX 版本的差异

本仓是把 RuoJi6/ARTEX `v0.3.32` 源码导入后继续改过的英文二开，不是保留上游提交对象的忠实克隆；「safe fork / audited」有一部分能在代码里对上，仓库自述和自审文档不能当作独立审计证据。

审计基准：`388b1a38c17750215baae8286a6851474b25d116`，2026-12-01 17:14:28 香港时间（`2026-12-01T09:14:28Z`）。与 `failsafe-security/artex` 的 `main` 以及轻量标签 `v0.3.32-failsafe.1` 是同一提交。

查询与对比时间：2026-12-02 23:58 香港时间。对比用 `git diff --name-status -M` 对递归树，不使用 GitHub compare 页面。

## 1. 历史关系

- 本仓共 28 个提交。最早一条是 `d9d54b9f95597f2b3d1d71b05e7123cc56cfb45a`，2026-11-10 20:33:03 香港时间，说明是 “Import ARTEX v0.3.15 and add source-built FailSafe distribution”。
- `git merge-base` 对 `e6ec569`、`a05a886`、`a91b27`、`6bbeac58` 均失败。与 RuoJi6/ARTEX 没有共同提交。作者、提交时间和提交说明都是导入之后重写的，不能用上游 `git log` 来代表本仓。
- 提交 `ec0cdd81a15d221ef447c2ccc8bfea391b4e0880`（2026-12-01 15:49:19 香港时间）的说明是 “Import upstream v0.3.32 from source”。树对比显示它导入的是源码快照，不是把上游 300 多个提交接进来。
- 上游带注释的 tag `v0.3.32`（标签对象 `cc8c3715a7bf18b2fbdd93e2497aa0e73897905c`，标注时间 2026-11-27 16:00:30 香港时间）指向 `6bbeac588d04e4640ca1655b81666e3c411ac0d6`，2026-11-27 15:59:54 香港时间，说明 “chore(release): prepare v0.3.32 release notes”。本仓自述里的导入提交与这个对象一致。
- 派工基线 `e6ec56999175509551a1e43a3ee3b053d0941bd9` 的说明是 “docs(changelog): 定版 0.3.15”，时间 2026-10-07 20:54 香港时间（`2026-10-07 08:54:02 -0400`）。上游 tag `v0.3.15` 指向的是另一提交 `a91b27feb7168c1486f827559bc48a589a920012`，2026-10-09 09:03:33 香港时间。两棵树相差 10 个文件、+302/−41 行（`.dockerignore`、`.env.example`、`release.yml`、`CHANGELOG.md`、`Dockerfile`、`README.md`、`docker-compose.yml`、`install.sh`、`selfupdate/github.go`，以及新增 `selfupdate/github_test.go`）。本单按派工指定的 `e6ec569` 计规模，并另记标签对象。
- `Autumn-27/ARTEX`：`git ls-remote` 返回 “Repository not found”，读不到。`go.mod` 第一行仍是 `module github.com/Autumn-27/artex`。
- 私库 `ruce-b/artex-0315-audit` 当前连接读不到。v0.3.15「未改动的纯净版」这一句没有从该 PR 复核，本单不引用其正文。

## 2. 规模（递归树）

| 对照 | 文件数（该提交） | 本仓 874 个文件相对它 | 行数（shortstat） | 共同提交 |
|---|---|---|---|---|
| `e6ec569` | 600 | 675 个路径：改 385、增 282、删 8 | +91701 / −19761 | 无 |
| tag `v0.3.15` 的 `a91b27` | 未单列 | 675 个路径：改 386、增 281、删 8 | +91674 / −19995 | 无 |
| `a05a886` | 732 | 630 个路径：改 468、增 152、删 10 | +53885 / −21519 | 无 |
| `v0.3.32` 的 `6bbeac58` | 836 | 510 个路径：改 442、增 53、删 15 | +24729 / −21578 | 无 |

`e6ec569..6bbeac58` 在上游历史上有 327 个提交，这些提交对象不在本仓。`a05a886..6bbeac58` 有 70 个。本仓自己的 28 个提交时间集中在 2026-11-10 至 2026-12-01。

相对 `v0.3.32` 删除的部署文件包括 `Dockerfile`、`docker-compose.yml`、`docker-compose.bench.yml`、`install.sh`、`update.sh`、`.github/workflows/release.yml`、`.github/workflows/demo.yml`、`web/vercel.json`。新增的主要是 `Dockerfile.safe`、`docker-compose.safe.yml`、`.env.safe.example`、`oast/`、`ci/`、`internal/englishguard` 相关文件、`llms.txt`、`UPSTREAM.md`、`SECURITY.md` 和本仓自带的 `audit/artex-v0.3.15-audit.md`、`audit/artex-v0.3.32-audit.md`。那两份是维护者放进产品树的自审，不是本次交付。

相对 `v0.3.32` 的 442 个修改里，大量路径是英文化后的同一子系统（`web`、`server`、`db`、`agent`、`notify`）。模块路径、目录骨架和 `go.mod` 里保留的直接版本仍与上游 `v0.3.32` 对齐。这是源码导入加工，不是从空仓库重写。

## 3. 按子系统的主要改动

- 语言：提交 `150ce4d4` 与 `6d8e5dff` 把界面、提示词和源码注释转到英文，并加入 `internal/englishguard`。这是加工，不是新的网络能力。
- 更新通道：`selfupdate.Enabled` 为常量 `false`，`Repo` 为 `failsafe-security/artex`。见第 6 节。
- 容器：上游 Dockerfile 换成 `Dockerfile.safe`。基础镜像写 digest。运行用户仍是 root。Compose 把 8787 绑到 `127.0.0.1`，不发布 8788。
- OAST：`oast/` 三份 Go 文件是相对 `e6ec569`、`a05a886`、`253a8eea` 和 `6bbeac58` 都新增的。默认关闭，只绑定回环。
- Repeater：`e6ec569` 没有 `server/repeater.go`；`a05a886` 已有。本仓保留并英文化。回环和链路本地在拨号时拒绝，私网按注释放行。
- 浏览器 MCP：`db/db.go` 第 275–277 行把名为 `browser` 的 Playwright MCP 以 `enabled=false` 入库。上游 `v0.3.32` 的自述写它默认开启；本仓种子是关闭。打开截图设置后参数会加上 `--ignore-https-errors` 和 `--isolated`，并带 `--no-sandbox`。
- MCP 服务端：`e6ec569` 与 `a05a886` 没有 `server/mcp_server.go`；`253a8eea` 与 `v0.3.32` 已有。本仓保留，默认关闭。
- `diff_identity`：`traffic/` 中有对应实现与测试文件。本单只确认文件存在，没有运行比较。
- 任务资产：`db/tasks.go` 第 204–205 行写明 `ShareGlobalAssets` 的零值是 false。与 README 中 “默认不共享全局资产” 的句子一致。
- 静态资源：`server/static_files.go` 对嵌入前端做 gzip/brotli 压缩和 ETag。这是本仓相对早期 FailSafe 提交就有的交付方式，相对原版是新增的服务端压缩路径。

## 4. 外联域名与端点

下表只收产品代码或依赖 zip 里的字面量。文档、徽章和测试夹具里的 example 主机不列入。

| 主机 | 作用 | 何时发生 | 位置 |
|---|---|---|---|
| `api.github.com`、`github.com`、`objects.githubusercontent.com`、`release-assets.githubusercontent.com`、`raw.githubusercontent.com` | 在线更新 | `selfupdate.Enabled == false` 时，`FetchLatest` 与 `Stage` 在建连前返回。常量仍在。 | `selfupdate/github.go` 第 26–46 行 |
| `api.ipify.org`、`ifconfig.me` | 出口 IP 探测 | 代理池健康检查默认 30 秒一次，或操作者手动探测 | `server/egress_probe.go` 第 34–36 行 |
| `api.typesafe.ai` | Jev 裁判 | 选用该裁判配置时 | `intercept/jev/client.go` 第 21 行 |
| `api.deepseek.com` | DeepSeek 搜索与兼容端点 | 选用该后端时；norma zip 里还有 `/anthropic` 路径 | `agent/deepseek_search.go`；norma `v0.4.3` |
| `generativelanguage.googleapis.com` | Gemini | 配置 Gemini 时 | `agent/gemini.go` |
| `api.openai.com`、`api.anthropic.com` | 模型 API 默认主机 | 配置对应提供商时；norma zip 与 `server/server_mgmt.go` 均有字面量 | 上述文件 |
| `html.duckduckgo.com`、`api.search.brave.com`、`api.tavily.com` | 网页搜索 | 搜索默认关闭；打开并选择后端后由 norma 发出 | norma `v0.4.3` `tool/websearch.go`。本仓只传后端名和密钥 |
| `api.telegram.org` | 通知 | 配置 Telegram 渠道时 | `notify/telegram.go` |
| `registry.npmjs.org` | 构建期包 | 镜像构建与 api-recon 预装 | `Dockerfile.safe`、`skills/api-recon/scripts/.npmrc` |
| 操作者填写的 ScopeSentry、MCP、代理和自定义 HTTP 工具 URL | 同步、工具、代理 | 仅当操作者保存了地址 | `server/sync_scopesentry.go` 等 |

`sidequestion/validation-2026-09-10.json` 里的 `redhaze.top` 是一次历史验证记录的目标站，不是启动时回调。`traffic/traffic.go` 第 2132 行的 `107.172.96.177` 写在工具参数说明的例子里，不是拨号地址。

未发现独立的统计、错误上报或隐藏遥测主机。`NEXT_TELEMETRY_DISABLED=1` 出现在 Dockerfile 与 CI 的构建环境里。这只说明构建脚本试图关掉 Next 的遥测开关，本单没有运行构建去观察网络。

## 5. 更新器

- 仓库常量从原版的 `RuoJi6/ARTEX` 改为 `failsafe-security/artex`（`selfupdate/github.go` 第 35 行）。
- `Enabled` 是常量 `false`。`FetchLatest`（第 143 行）、`Stage`（`selfupdate/stage.go` 第 52 行）、`updateCheck`、`updateApply`、`updateRollback` 都在访问网络或替换二进制之前返回。
- 校验逻辑仍是发布资产上的 `SHA256SUMS` 与解压后的 sha256，没有签名验证。因为在线路径被常量关掉，这套校验在本构建里不会被调用。
- `Bootstrap`（`selfupdate/bootstrap.go` 第 60–61 行）仍会在可执行文件旁边已经有 `artex.new` 时做本地校验并替换。在线通道关闭之后，这条路径只处理本机已经写好的文件。
- 对照结论：原版「写死上游仓库并替换正在运行的二进制」这一远程路径已从本构建去掉。本地 staged 交换还在。

## 6. 执行面、鉴权、默认配置

- 执行面仍在：Bash、交互 shell、自定义 Python、stdio MCP、浏览器。见 FS-02。相对 BaaRai 那份审计里的 uid 10001 降权，本仓没有对应的 `execpriv`。
- 首次设密仍无令牌。数据库故障改为 503。见 FS-01。相对 BaaRai 的一次性 setup token，本仓没有采用。
- Basic Auth 缺省结构体是关闭的（`server/basic_auth.go` 第 46–58 行，设置不存在时 `Enabled` 为 false）。
- 管理员用户名固定为 `ARTEX`。没有默认口令常量。示例文件 `.env.safe.example` 第 8 行的数据库口令是占位句 “replace-with-a-long-random-password”，Compose 用 `:?` 要求必须设置。本记录不把它当成可登录的产品口令。
- 任务情报默认开启（`db/intelligence.go` 第 20 行 `DefaultTaskIntelligence = true`）。凭据处理智能体默认关闭（`SettingCredentialAgent` 的缺省是 false）。
- OAST 需要 `ARTEX_OAST` 为真，绑定地址必须是回环（`oast/oast.go` 第 70–83 行与第 162–163 行）。

## 7. 许可证与署名

- `LICENSE` 相对 `e6ec569` 与 `6bbeac58` 的 `git diff --shortstat` 为空，AGPL-3.0 文本保持。
- 本仓 Go 源码没有搜索到 `Copyright` 或 SPDX 行。上游这两棵基线树同样以仓库级 `LICENSE` 作为许可文本。本单没有做许可证深挖，只记录文本没有被替换、署名没有从 AGPL 改成别的许可证。
- README 与 `llms.txt` 增加了 FailSafe Cyber Frontier Labs 的维护者表述，并保留指向 `RuoJi6/ARTEX` 的上游链接。

## 8. 原版已知高危对照

| 原版问题 | 本仓 | 位置 |
|---|---|---|
| selfupdate 写死上游仓库并替换二进制 | 远程路径已关掉。仓库常量改为本组织。本地 `artex.new` 交换还在。 | `selfupdate/github.go` 第 26–35 行；`server/update.go` 第 232–238 行；`selfupdate/bootstrap.go` 第 60 行。SHA：`388b1a38c17750215baae8286a6851474b25d116` |
| `POST /api/auth/init` 无鉴权抢占 | 仍在。数据库故障不再当成未设密。Compose 宿主端口改为回环。没有 setup token。 | `server/auth.go` 第 127 与 161 行；`cmd/artex/main.go` 第 59 行；`docker-compose.safe.yml` 第 47 行 |
| 管理员自定义工具执行 Python/Bash | 仍在。规则未命中即放行。镜像为 root。 | `server/customtool.go` 第 352、408 行；`guard/guard.go` 第 92–97 行；`Dockerfile.safe` 第 7–8 行 |
| `install.sh` 把 `get.docker.com` 交给 shell | 删除。本树无 `install.sh`。 | 相对 `6bbeac58` 的删除列表 |
| Dockerfile 远程脚本与浮动版本 | 上游 Dockerfile 删除。`Dockerfile.safe` 给基础镜像写了 digest，去掉 NodeSource 管道和 `@latest`。apt 不钉版本，全局 npm 无 integrity，构建期下载浏览器，进程为 root。 | `Dockerfile.safe` 第 14–16、51–72、113 行 |

2026-11-26 重审（Silver-cybersec/ARTEX PR #6，树 `253a8eea`）里的其余已确认项，在本树的对应关系：流量代理无认证仍在（FS-03，绑定方式有变化）；镜像 root 仍在（FS-04）；JWT 查询参数仍在（FS-05）；`x/net` 通告仍命中且版本未再升高（FS-06）；示例数据库口令在本仓换成必须替换的占位句；登录无限速仍在（FS-08）。

## 9. 与 BaaRai v0.7.0 的关系

两个二开不是同一套提交。PR #7（https://github.com/Silver-cybersec/ARTEX/pull/7 ，可读）记录 BaaRai `becc47a58fa8859274a9fcd5cd9e599173f5445b` 的作者时间换算为 2026-11-29 07:19 香港时间，并记录它与原版 `e6ec569` 在更早的一次同树上分叉、其后保留上游式历史。本仓与 RuoJi6 的 merge-base 为空，因此不共享那条历史。

日历上，BaaRai 的 `becc47a` 早于本仓导入 `v0.3.32` 的 `ec0cdd81`（2026-12-01 15:49 香港时间）。版本号上，BaaRai 自称 v0.7.0，本仓导入的是上游 v0.3.32。PR #7 的结论是 BaaRai 去掉了免令牌设密的网络抢占、给了工具降权，并仍保留智能体执行面。本仓保留免令牌设密，没有那套 uid 降权，另外做了英文化、编译期关闭在线更新、OAST 和 digest 镜像。

本环境没有把 BaaRai 的对象取进来做第二次递归树对比。文件级数字以 PR #7 为准的部分，本单标为沿用，未重算。

## 10. 维护者与二进制

- 28 个提交的作者计数：Soo Yoon 13，sudo-exe 5，lunar-me 3，daniyyell 3，Sooyoon 2，Hann1bl3L3ct3r 2。邮箱域包括 `ethlas.com`、`getfailsafe.com`、`proton.me` 以及 GitHub noreply。时间从 2026-11-10 到 2026-12-01。
- 非文本文件是 PNG 与一枚 favicon，最大约 1.2 MB（`web/media/dashboard.png`）。没有在树里看到无说明的可执行文件、压缩包或混淆脚本。
- `verifyCaptcha`、`tomicdd`、`congdonglinux` 出现在 README、`UPSTREAM.md`、`Makefile` 的检查脚本和自审文档里，没有作为 Go 函数或路由出现。`Makefile` 的 `verify` 目标会在构建后的镜像里对二进制跑 `strings`。本单没有构建，也没有运行 `make verify`，所以这个检查的结果未核实。

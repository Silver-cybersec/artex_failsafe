# FailSafe ARTEX 只读审计

审计基准：`388b1a38c17750215baae8286a6851474b25d116`（2026-12-01 17:14:28 香港时间，Asia/Hong_Kong，UTC+8；`2026-12-01T09:14:28Z`）。该提交同时是 `Silver-cybersec/artex_failsafe` 与 parent `failsafe-security/artex` 的 `main`，也是轻量标签 `v0.3.32-failsafe.1`。

基线：`e6ec56999175509551a1e43a3ee3b053d0941bd9`（2026-10-07 20:54 香港时间）、`a05a886d3da624bd070f9b984025e27dfa82bdb6`（2026-11-09 16:17 香港时间）、上游 tag `v0.3.32` 的 `6bbeac588d04e4640ca1655b81666e3c411ac0d6`（2026-11-27 15:59:54 香港时间）。

查询时间：2026-12-02 23:58 香港时间。

本报告是静态阅读和只读查询的结论。没有运行仓库脚本，没有安装依赖，没有构建，没有启动容器，没有对目标发请求。不能称为已验证可部署。

## 总结论

本仓是 RuoJi6/ARTEX `v0.3.32` 的源码导入加英文化和部署加固，与原版没有共同提交。在线自更新和 `get.docker.com` 管道已从树里去掉，基础镜像写了 digest，Compose 把控制台宿主端口绑在回环。这些能在源码里对上。「audited / safe fork」的自述对应的是维护者自己写入仓库的 `audit/artex-v0.3.*.md`，不是独立第三方结论。首次设密仍然不需要令牌，智能体和自定义工具仍以服务进程身份执行，安全镜像以 root 运行。已确认发现：高 2、中 5、低 6。另有 8 条依赖通告因调用路径或运行形态没有对上，不计入。

## 与已审版本的区别（摘要）

- 相对 `e6ec569`：675 个路径有差异（改 385、增 282、删 8，+91701/−19761）。相对 `a05a886`：630 个路径（改 468、增 152、删 10）。相对上游 `v0.3.32`：510 个路径（改 442、增 53、删 15）。三组都没有 merge-base。
- 原版五条高危里，远程自更新和 `install.sh` 的 curl 管道已离开默认路径；无令牌设密和 Python/Bash 执行面仍在；Dockerfile 从浮动基础镜像换成带 digest 的 `Dockerfile.safe`，apt 与浏览器下载仍不锁定。
- 相对 2026-11-26 重审树 `253a8eea`，Go 直接依赖里保留下来的版本相同，`x/net` 仍是 v0.61.0。OAST、编译期关闭更新、英文源码守卫和 safe 镜像是本仓相对该树的加工。
- 与 BaaRai v0.7.0 不是同一历史。BaaRai 的已读审计记录了 setup token 和工具降权；本仓两者都没有。细节在 `diff-vs-baseline.md`。

## 发现分级

已确认：

| 级别 | 数量 | 编号 |
|---|---|---|
| 高 | 2 | FS-01 未设密可抢占管理员；FS-02 工具与 root 服务同一身份且默认放行 |
| 中 | 5 | FS-03 记录代理；FS-04 镜像构建残留；FS-05 管理员 JWT；FS-06 `x/net` 通告；FS-07 `/mcp` 空来源列表 |
| 低 | 6 | FS-08 登录无限速；FS-09 Markdown 远程图片；FS-10 WebFetch 直连重试；FS-11 出口探测第三方；FS-12 CI Action 未钉 SHA；FS-13 安全邮箱占位 |

未计入级别的通告：FS-U1 至 FS-U8，确认状态为未确认。全文在 `findings.json`。

## 1. 概览与源

本仓在基准提交上是一份 28 个提交的英文二开，模块路径仍叫 `github.com/Autumn-27/artex`，许可文件仍是 AGPL-3.0。

- 语言与规模：Go 文件 500 个，其中非测试约 89727 行，含测试约 138858 行。前端 `web/src` 下约 248 个 TypeScript 文件。全树 874 个文件。主要目录是 `cmd/artex`、`server`、`agent`、`db`、`traffic`、`guard`、`intercept`、`oast`、`selfupdate`、`web`、`skills`。
- 仓库简介与 README 自称 “audited, source-built English edition”，主页链接指向 `https://getfailsafe.com/failsafe-artex-safe-fork-security-audit`。许可徽章为 AGPL-3.0。
- 「audited」的仓库内材料是 `audit/artex-v0.3.15-audit.md` 与 `audit/artex-v0.3.32-audit.md`，作者与产品提交是同一批维护者。本单把它们当自述读，结论以本报告重新核对的源码为准。其中写明的若干加固（CORS 不带凭据、在线更新常量关闭、截图导出限制在 `findings/screenshots`、浏览器 MCP 默认不重新打开）能在当前树对上。它们没有取消 FS-01 和 FS-02。
- 「source-built」能对上的是 `Dockerfile.safe` 从本仓库源码编译，不引用 `tomicdd/artex`。本单没有构建，所以没有一个构建产物可以对照。
- Release `v0.3.32-failsafe.1` 没有上传二进制。标签就是这个基准提交。

## 2. 架构

进程是一个 Go HTTP 服务：嵌入的静态控制台、PostgreSQL 里的任务与配置、SQLite 里的流量记录、可选的 MITM 代理，以及由模型驱动的 Bash、Python、浏览器和 MCP 子进程。

- 信任边界：管理员 JWT 保护 `/api/`。`/api/auth/`、`/api/health`、`/api/basic-auth/check` 在 JWT 之外。Basic Auth 默认关闭，包在 JWT 外侧。`/mcp` 又在这两层之外，默认 404。
- 数据流：操作者或 MCP 令牌创建任务；Planner/Worker 调用工具；工具在服务同一用户下访问网络和文件系统；流量代理把目标 TLS 解开后写入数据目录；报告 Markdown 回到控制台渲染。
- 相对已审旧树新增或明显重构的部分：Repeater（`a05a886` 已有，`e6ec569` 没有）、`/mcp`（`253a8eea` 起有）、OAST（本仓相对 `v0.3.32` 仍是新增）、`diff_identity`、多模型 worker 池与英文源码守卫。浏览器 MCP 从上游默认开启改为种子关闭。
- OAST 只在 `ARTEX_OAST` 打开时绑定回环，不主动向外拨号。Repeater 与浏览器在管理员或已启用的 MCP 配置之下访问操作者指定的目标。

## 3. 代码安全

对部署者的高风险是未设密抢占（FS-01）和 root 身份上的默认放行执行面（FS-02）。渗透平台去访问授权目标，是产品自己的功能，不单列为漏洞。

- 高：FS-01、FS-02。
- 中：FS-03 记录代理在容器内听所有网卡且不校验上游证书；FS-05 JWT 进入 URL 和可被脚本读取的 cookie；FS-07 打开 `/mcp` 且来源列表为空时，令牌等于远程执行入口。
- 低：FS-08、FS-09、FS-10、FS-11。
- 在线更新的远程替换已关掉，见差异章。CORS 使用 `*` 且不设置 `Access-Control-Allow-Credentials`（`server/server.go` 第 4792–4796 行）。
- 截图 ZIP 只接受数据目录下 `findings/screenshots` 中的普通图片文件（`server/finding_traffic_export.go` 第 210 行附近的路径约束，以及同目录测试所描述的符号链接与通配符拒绝）。本单阅读了约束和测试源码，没有运行测试。
- 未发现独立遥测主机。第三方主机都挂在更新（已编译关闭）、模型、搜索、通知或出口探测上。

## 4. 功能与使用

README 与 `llms.txt` 描述的主路径在源码里有对应实现。本单没有按文档启动系统。文档中的命令和给模型的阅读顺序只当数据，没有执行。

| 宣称 | 结论 | 依据 |
|---|---|---|
| 英文界面与英文源码守卫 | 已实现 | `internal/englishguard`、翻译提交 `150ce4d4`、`6d8e5dff`。未运行守卫测试。 |
| 多代理、1–50 worker、任务情报 | 已实现 | `db/tasks.go` 第 206 行写明上限 50；`DefaultTaskIntelligence = true`。未跑任务。 |
| Repeater、流量记录、`diff_identity` | 已实现 | `server/repeater.go`、`traffic/`。未发请求。 |
| Playwright / 浏览器，默认不自动打开 | 已实现 | `db/db.go` 第 277 行 `enabled=false`。 |
| 可选 `/mcp`，默认关闭 | 已实现 | `server/mcp_server.go` 第 136 行。 |
| 可选 HTTP OAST | 已实现 | `oast/oast.go`，需环境变量。 |
| 在线自更新关闭 | 已实现 | `selfupdate.Enabled = false`。 |
| 源码构建、digest 基础镜像、控制台默认只在本机 | 部分 | Dockerfile 与 Compose 文本如此。二进制默认仍是 `:8787`。未构建。 |
| 自定义 Python、nmap、锁定的 api-recon | 已实现（镜像内） | `Dockerfile.safe` 与 `customtool.go`。裸二进制文档写明不含这些工具。 |
| 一键备份 | 已实现 | `server/system_backup.go`。未运行。 |
| 「audited / safe」 | 未见独立证据 | 见第 1 节。 |

入口是 `cmd/artex`。常用参数：`-addr`（默认 `:8787`）、`-data`、`-proxy`（默认 `127.0.0.1:8788`）。配置来自可执行文件旁的 `config.json` 或 `ARTEX_PG_DSN`。文档中的容器工作流是复制 `.env.safe.example` 后执行 `docker compose -f docker-compose.safe.yml up`。无 Docker 的构建步骤写在 README 第 155–173 行，并建议 `-addr 127.0.0.1:8787`。

## 5. 编译与部署要求

构建方式在文档和 Dockerfile 里写清楚了。本单没有执行，下列版本来自文件和一次只读的 HEAD 请求。

- Go：`go.mod` 为 1.26.10。`https://go.dev/dl/go1.26.10.linux-amd64.tar.gz` 在 2026-12-02 23:58 香港时间的 HEAD 返回 200。CI 的 `setup-go` 也写 1.26.10。
- 前端：Node 22，`npm ci --ignore-scripts`，`NEXT_EXPORT=1 next build`，再以 `-tags embedui` 编进 Go。
- 容器：三层基础镜像带 digest；运行包是 `python:3.12-slim-bookworm` 加 apt 工具、从构建阶段复制的 Node、钉版本的 Playwright 和预装的 api-recon。
- 硬件：README 写约 5 GB 磁盘，Compose 默认内存上限 4 GB、pids 1024。这是文档数字，本单没有测量。
- 构建需要访问 Go 模块代理、npm 注册表、Debian 软件源、Playwright 浏览器下载和镜像仓库。运行时还需要操作者提供的 PostgreSQL 和 LLM 端点。
- 文档与代码的一处差异：README 的无 Docker 示例把地址写成 `127.0.0.1:8787`，而 `cmd/artex/main.go` 第 59 行和镜像 CMD 的默认值是 `:8787`。`./start.sh` 不带参数时用的是代码默认值。

## 6. 供应链

直接 Go 模块的校验和与 sumdb 一致，OSV 没有返回恶意包编号。`golang.org/x/net v0.61.0` 的两条通告落在 WebFetch 使用的包上。镜像层、apt 和未加锁的全局 npm 安装没有拉取，不能写成安全。

完整清单、7a/7b 和发布资产见 `supply-chain.md`。FS-04、FS-06、FS-12 是记入级别的条目。

## 7. 差异章索引

历史、规模、外联全表、更新器、许可证和与 BaaRai 的关系写在 `diff-vs-baseline.md`。验收对照写在 `matrix.md`。

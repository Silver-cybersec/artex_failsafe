# 验收矩阵

审计基准：`388b1a38c17750215baae8286a6851474b25d116`（2026-12-01 17:14:28 香港时间，Asia/Hong_Kong，UTC+8）。

基线：`e6ec56999175509551a1e43a3ee3b053d0941bd9`、`a05a886d3da624bd070f9b984025e27dfa82bdb6`、上游 `v0.3.32` 的 `6bbeac588d04e4640ca1655b81666e3c411ac0d6`。

查询时间：2026-12-02 23:58 香港时间。

未做动态验证。下表「结论」只表示静态阅读或只读查询的结果。

| 需求 | 检查项 | 证据 | 结论 | 未覆盖 |
|---|---|---|---|---|
| 基准与来源 | HEAD、parent、标签是否为派工时的提交 | `git rev-parse HEAD` 与 `upstream/main` 均为 `388b1a38…`；`git ls-remote --tags` 显示轻量标签 `v0.3.32-failsafe.1` 指向同一对象。提交时间 `2026-12-01 17:14:28 +0800`。 | 开工时 HEAD 未变。fork 与 parent `main` 相同。 | 无 |
| 历史关系 | 是源码导入还是保留上游历史 | `merge-base` 对 `e6ec569`、`a05a886`、`6bbeac58` 失败。最早提交 `d9d54b9f` 说明为导入 v0.3.15。 | 源码导入。作者信息是导入后的 28 个提交，不保留上游提交对象。 | `Autumn-27/ARTEX` 仓库 404，读不到。 |
| 自称 audited / safe / source-built | 自述是否有代码或独立证据 | README、`llms.txt`、Release 正文指向 `audit/artex-v0.3.32-audit.md`。代码里能对上的是 `selfupdate.Enabled=false`、digest 基础镜像、Compose 回环发布、浏览器 MCP 默认关闭。 | 源码构建的文件存在。自审文档是维护者写入产品树的材料，不是独立审计。安全宣称与 FS-01、FS-02 并存。 | 没有访问 getfailsafe.com 页面正文。没有运行 `make verify`。 |
| 与 e6ec569 / a05a886 / v0.3.32 的规模 | 递归树的增删改 | `git diff --name-status`。数字见 `diff-vs-baseline.md` 第 2 节。 | e6ec569：675 路径；a05a886：630 路径；v0.3.32：510 路径。均无共同提交。 | 私库 ruce-b/artex-0315-audit 读不到，未引用其「纯净版」正文。 |
| 原版高危：selfupdate | 仓库常量、校验、是否还会替换二进制 | `selfupdate/github.go` 第 26–35 行；`server/update.go` 第 232 行；`selfupdate/stage.go` 第 52 行；`selfupdate/bootstrap.go` 第 60 行。 | 远程拉取已在编译期关闭。本地 staged 文件交换仍在。 | 未运行进程观察退出码 75。 |
| 原版高危：`/api/auth/init` | 未设密时是否无令牌 | `server/auth.go` 第 127、161–212 行；`cmd/artex/main.go` 第 59 行；`Dockerfile.safe` 第 129 行；`docker-compose.safe.yml` 第 47 行。 | 接口仍无令牌。二进制和镜像 CMD 听所有网卡。Compose 只把宿主端口绑到回环。数据库故障返回 503。 | 未对监听地址发请求。 |
| 原版高危：自定义 Python/Bash | 执行身份与默认放行 | `guard/guard.go` 第 92–97 行；`server/customtool.go` 第 352、408 行；`db/db.go` 第 596 行；`Dockerfile.safe` 无 `USER`。 | 仍以服务进程身份执行。安全镜像为 root。外泄规则与裁判默认关闭。 | 未实际拉起解释器。 |
| 原版高危：`install.sh` curl\|sh | 文件是否还在 | 相对 `6bbeac58` 的删除列表含 `install.sh`。工作区无此文件。 | 已删除。 | 无 |
| 原版高危：Dockerfile 浮动版本与远程脚本 | digest、apt、npm、用户 | `Dockerfile.safe` 第 14–16、51–72 行。 | 基础镜像有 digest。NodeSource 与 `@latest` 已不在。apt 不钉版本，全局 npm 无 integrity，构建期下载浏览器，运行为 root。 | 未拉镜像层，未向仓库核对 digest 归属。 |
| 外联与遥测 | 硬编码主机 | 产品 Go 源码与 norma `v0.4.3` zip 的 URL 字面量，见差异章第 4 节。 | 未发现隐藏统计或错误上报主机。更新、搜索、模型、探测、通知均带开关或配置。 | 未抓包。norma 未通读，只提取了 URL。 |
| OAST | 默认、绑定、是否外联 | `oast/oast.go` 第 70–83、162–163 行。 | 默认关闭。非回环绑定会被拒绝。公网可达性取决于操作者自己的隧道。 | 未启动监听。 |
| Repeater | 鉴权与拨号限制 | `server/repeater.go` 第 525–550 行。路由在管理员 JWT 之后。 | 回环与链路本地拒绝，私网放行。这是管理功能。 | 未发请求。 |
| 浏览器工具 | 默认开关与沙箱参数 | `db/db.go` 第 275–277 行；`server/manager.go` 第 386、984 行起。 | 种子为关闭。截图开启后追加 `--no-sandbox` 与 `--ignore-https-errors`。 | 未启动 Chromium。 |
| `/mcp` | 默认、鉴权、来源列表 | `server/mcp_server.go` 第 136 行；`server/mcp_server_access.go` 第 175–178 行。 | 默认关闭。空来源列表等于不限制来源。令牌仍要校验。 | 未调用端点。 |
| 代码安全其余项 | JWT、Markdown 图片、WebFetch 重试、登录限速 | FS-05、FS-08、FS-09、FS-10。 | 已确认，级别见发现列表。 | 未做登录爆破或浏览器渲染实验。 |
| 功能与使用 | README / llms.txt 与代码 | 见报告第 4 节。两份文档只当数据读，其中的操作步骤没有执行。 | 列出的主要能力在源码中有对应实现或明确的默认关闭。在线更新的宣传与 `Enabled=false` 一致。 | 全部未实测。 |
| 编译与部署 | Go 版本、镜像、外网、硬件 | `go.mod` 第 3 行；README 第 112–173 行；`Dockerfile.safe`。`go1.26.10` 的 linux-amd64 归档 HEAD 返回 200。 | 文档中的构建命令与 Dockerfile 的静态导出路径一致。约 5 GB 磁盘是 README 的数字，本单未测量镜像。 | 未编译，未 `docker compose up`，不能称为可部署。 |
| 供应链：清单与锁 | go.sum、npm lock、间接依赖 | `go.sum` 73 个模块版本；前端锁 799 项；api-recon 锁 26 项。 | 有 lockfile。直接 Go 模块哈希已对 sumdb。 | 间接模块未逐条对 sumdb。npm tarball 未重算 integrity。 |
| 供应链：恶意包 | 仿冒名、钩子、非官方源、MAL | 锁文件主机、sharp 的 install script、OSV 批量结果。 | 未发现 MAL 记录或非 npmjs 的 resolved。sharp 有官方安装脚本，构建使用 `--ignore-scripts`。 | 未通读依赖源码。Playwright 全局安装与 apt、浏览器下载未拉取。 |
| 供应链：已知漏洞 | OSV / GHSA | 2026-12-02 23:58 香港时间的 querybatch。明细在 `supply-chain.md` 第 7b 节。 | `x/net v0.61.0` 两条通告打在 WebFetch 使用的包上。next 的 25 条未按运行形态逐条确认。 | 未复现任何通告。 |
| 供应链：发布资产 | tag `v0.3.32-failsafe.1` | Release API：`assets` 为空；标签对象就是基准提交。 | 没有二进制和校验和可核对。 | 未下载 GitHub 自动源码包。 |
| CI | SHA 钉扎、`pull_request_target`、密钥、发布签名 | `.github/workflows/build.yml`。 | 无 `pull_request_target`。Action 未钉 SHA。无发布签名。夹具口令在工作流内。 | 未看 GitHub Actions 的运行日志，未重跑。 |
| 许可证 | 文本与署名是否还是 AGPL | `git diff --shortstat` 对 `LICENSE` 相对 `e6ec569` 与 `6bbeac58` 为空。 | AGPL-3.0 文本保持。源码中没有逐文件版权行。 | 许可证深挖未启用。 |
| 与 BaaRai v0.7.0 | 是否同源、谁新谁旧 | Silver-cybersec/ARTEX PR #7 可读。本仓与 RuoJi6 无 merge-base。 | 两条历史不共享。BaaRai 提交时间 2026-11-29 07:19 香港时间早于本仓 v0.3.32 导入。版本号更高的是 BaaRai。 | 未把 BaaRai 对象取入本环境重算树差异。 |
| 拓扑全表、部署方案、性能、私库留存 | 本单未启用 | 派工说明。 | 未做。 | 整项未覆盖。 |

## 未覆盖项（汇总）

- 动态验证：未运行仓库脚本、未安装依赖、未构建、未 `docker compose up`、未启动服务器、未对任何目标发请求。
- 镜像层未拉取，digest 未向镜像仓库复核，apt 与 Chromium 下载内容未取回。
- npm 锁的 `integrity` 未逐包重算。间接 Go 模块未逐条对 sumdb。`norma` 只提取了 URL，没有通读。
- `next` 的 25 条 GHSA 未逐条判断是否只影响 `next start` / `next dev`。
- `Autumn-27/ARTEX` 读不到。`ruce-b/artex-0315-audit` 读不到。
- BaaRai 树没有在本环境重算。
- 发布二进制不存在，GitHub 自动源码包未下载。
- `make verify` 与 CI 日志未在本环境执行。
- 许可证深挖、拓扑全表、部署方案、性能、私库留存未启用。

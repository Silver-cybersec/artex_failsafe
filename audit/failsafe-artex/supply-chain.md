# 供应链与依赖

审计基准：`388b1a38c17750215baae8286a6851474b25d116`（2026-12-01 17:14:28 香港时间，Asia/Hong_Kong，UTC+8；对应 `2026-12-01T09:14:28Z`）。

基线：`e6ec56999175509551a1e43a3ee3b053d0941bd9`（2026-10-07 20:54 香港时间，git 原始值 `2026-10-07 08:54:02 -0400`）、`a05a886d3da624bd070f9b984025e27dfa82bdb6`（2026-11-09 16:17 香港时间）、上游 tag `v0.3.32` 所指向的 `6bbeac588d04e4640ca1655b81666e3c411ac0d6`（2026-11-27 15:59:54 香港时间）。

查询时间：2026-12-02 23:58 香港时间。OSV 使用 `https://api.osv.dev/v1/querybatch` 与 `/v1/vulns/{id}`。Go 校验和使用 `sum.golang.org/lookup`。npm 登记信息使用 `registry.npmjs.org`。未执行 `go mod download` 安装到模块缓存，未运行 `npm ci`，未构建，未拉镜像层。

## 结论

直接 Go 模块的 `go.sum` 哈希与 `sum.golang.org` 一致，抽查的新增 npm 包登记在官方仓库，OSV 没有返回 MAL 恶意包编号。不能据此写成全部依赖已确认无恶意：间接模块的源码没有逐份阅读，npm 压缩包没有逐个重算，镜像层和 apt、浏览器下载没有拉取。已知漏洞方面，`golang.org/x/net v0.61.0` 的两条通告打在 WebFetch 实际引用的 `html` 包上，记为已确认通告、可利用性未验证。`next@16.2.9` 的 25 条通告多数描述的是 `next start` 或 `next dev`，与本仓静态导出的对应关系未逐条核实。

## 1. 依赖清单与 lockfile

- Go 模块路径仍是 `github.com/Autumn-27/artex`。`go 1.26.10`。直接要求 14 个模块，见 `go.mod` 第 5–19 行。第二个 `require` 块是间接依赖。没有 `replace` 或 `exclude`。
- `go.sum` 含 73 个模块版本（不计 `/go.mod` 行）。有 lockfile。
- 前端 `web/package-lock.json` 在 `packages` 下有 799 项。`skills/api-recon/scripts/package-lock.json` 有 26 项。`package.json` 的版本范围是 `^`，锁文件钉住解析版本。
- 直接依赖相对已审树的变化见第 8 节。相对上游 `v0.3.32` 的 `go.mod`，本仓删掉了三个没有被引用的要求（`github.com/kr/pretty`、`github.com/satori/go.uuid`、`go.uber.org/atomic`），保留下来的直接版本与 `6bbeac58` 相同。

## 2. 版本钉、校验和、git／URL 直装

- 14 个直接 Go 模块的 `h1` 与 `sum.golang.org` 逐条一致。`github.com/Autumn-27/norma@v0.4.3` 的查找路径要写成 `github.com/!autumn-27/norma`，返回的哈希是 `h1:DnmOhJPL6OZSMnCVYO5Ujh4yVINuDarEickVi9jx1hI=`，与 `go.sum` 第 1 行相同。proxy 上的 `.info` 写明来源仓库 `https://github.com/Autumn-27/norma`，提交 `320ae32989da97dd91469bb89164cbfe87d83d5d`，时间 `2026-09-30T01:12:52Z`（2026-09-30 09:12 香港时间）。
- 间接模块的 `go.sum` 行本单没有逐条向 sumdb 复核。
- `go.mod` 没有伪版本，没有 `replace` 到本地路径或任意 Git URL。
- 前端锁文件的 `resolved` 共 798 条指向 `registry.npmjs.org`，没有其他主机。api-recon 锁文件 25 条 `resolved` 同样全部是 `registry.npmjs.org`。本单没有重新下载 tarball 重算 `integrity`。锁里写了完整性字段，不等于本环境已经复核字节。
- Dockerfile 第 67–70 行的 `@playwright/mcp@0.0.85`、`@playwright/cli@0.1.24`、`playwright@1.65.0` 只钉版本，没有 lockfile，也没有 integrity。这三项的包内容未核实。

## 3. 仿冒包名、安装钩子、非官方源

- 直接模块路径与上游 `v0.3.32` 及已审树里的同名模块一致，没有看见把 `golang.org/x/net` 这类名字换成近形域名的要求。
- 相对 `e6ec569` 新增的 npm 直接依赖是 7 个 `@codemirror/*`、`i18next`、`react-i18next`。登记页的仓库字段分别指向 CodeMirror 与 i18next 的公开仓库。OSV 对 `i18next@27.1.0`、`react-i18next@18.0.1`、`@codemirror/view@6.43.15` 返回 0 条。
- `web/package-lock.json` 里唯一 `hasInstallScript: true` 的包是 `node_modules/sharp`。Dockerfile 与 CI 的 `npm ci` 使用 `--ignore-scripts`。api-recon 的 `.npmrc` 写了 `ignore-scripts=true` 和 `registry=https://registry.npmjs.org/`。
- 未发现指向 `registry.npmmirror.com` 或其他镜像源的 `resolved`。此前原版审计里 api-recon 锁曾指向 npmmirror；本树这把锁已改为 npmjs。这是相对旧基准的变化，本单只核对了 URL 字面量，没有重算 tarball。

## 4. 镜像来源、tag 与 digest

- `Dockerfile.safe` 第 14–16 行：
  - `golang:1.26.10@sha256:cfa27959837144bf4649802ba38e59daffd0dd2a7994aa83daaf113285b0f551`
  - `node:22-slim@sha256:83f487e0a63425e5b4d146fb5e5be574bcbe1b7b843d3ebafdd95eaf7767a7e5`
  - `python:3.12-slim-bookworm@sha256:e697c81897302a4c4333bade000d98038fbb21eb064f8ee1fd42d02ebcd9d337`
- `docker-compose.safe.yml` 第 4 行：`postgres:16-alpine@sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`。应用镜像是本地构建标签 `failsafe-security/artex:v0.3.32-safe`，没有 digest。
- 本单没有拉镜像层，也没有向镜像仓库查询这些 digest 的当前归属。digest 钉死意味着构建不会跟着浮动标签走；digest 所对应的层内容未核实。
- 树里没有 `tomicdd/artex` 或 `congdonglinux/artex` 的镜像引用。上游 `Dockerfile` 与 `docker-compose.yml` 已删除。
- apt 包（第 51–54 行）没有版本钉。`playwright install` 在构建时下载 Chromium。这两处远程内容未拉取。

## 5. 子模块、下载脚本、运行时拉取

- 没有 `.gitmodules`。
- 本树没有 `install.sh`、`update.sh`。`start.sh` 只负责按退出码重启进程，不下载。
- `build.sh` 是发布打包脚本，含可选 UPX。本单没有运行它。
- `skills/api-recon/scripts/ensure-runtime.sh` 存在。镜像构建把该运行时预装到 `/opt/api-recon-runtime`，并设置 `NORMA_RIPGREP_NO_INSTALL=1`。脚本本身仍可能在未预装时去注册表安装；默认镜像路径是预装。本单没有执行该脚本。
- 运行时外联的产品端点见 `diff-vs-baseline.md`。网页搜索的具体 URL 不在本仓字面量里，而在 `norma v0.4.3` 的 `tool/websearch.go`：`https://html.duckduckgo.com/html/`、`https://api.search.brave.com/res/v1/web/search`、`https://api.tavily.com/search`。本单从 proxy 取了与 sumdb 哈希一致的 zip，只提取 URL 字面量，没有通读该模块，也没有执行。管理器注释写明网页搜索默认关闭（`server/manager.go` 第 298 行）。
- 没有在产品启动路径上看到自动拉取模型权重。模型访问取决于操作者配置的 LLM 端点。

## 6. CI 与发布

- 唯一工作流是 `.github/workflows/build.yml`。触发器为 `push`、`pull_request`、`workflow_dispatch`。`permissions: contents: read`。没有 `pull_request_target`。
- Action 使用 `@v4`、`@v5`、`@v3`、`@v6`，没有钉提交 SHA。见 FS-12。
- 工作流会在 GitHub 托管运行器上执行 `go vet`、隔离测试、`npm ci`、`go build`、`docker build` 和镜像内冒烟。那是仓库自己的 CI 定义。本环境没有运行这些步骤，不能把 CI 文件的存在写成已通过。
- 提交 `dc67d786f76a2a57a1a563190d650914a2912797`（2026-12-01 16:44:50 香港时间）修改 `intercept/static_sed.go`。`trustedSystemUtility` 在 `LookPath` 命中 `/bin/sed` 或 `/usr/bin/sed` 之后，用 `EvalSymlinks` 接受落在 `/bin/`、`/usr/bin/`、`/usr/lib/`、`/usr/libexec/` 下的符号链接目标。这是为了 Ubuntu 26.04 上 coreutils 的符号链接能通过静态 sed 快照的信任判断。它不执行 sed 的 `e` 命令；解析器拒绝反引用和换行。本单把它读成 CI 兼容性修复，不单列为漏洞。
- 上游 `release.yml` 未导入。没有发布签名步骤。
- GitHub Release `v0.3.32-failsafe.1`（API `published_at` `2026-12-01T09:06:33Z`，即 2026-12-01 17:06:33 香港时间）的 `assets` 为空。标签是轻量标签，指向 `388b1a38c17750215baae8286a6851474b25d116`，与 `main` 相同。没有随附 `SHA256SUMS`，也没有可核对的二进制。本单没有下载 GitHub 自动生成的源码包，也没有执行任何发布产物。
- `https://go.dev/dl/go1.26.10.linux-amd64.tar.gz` 的 HEAD 返回 200，`Content-Length` 66936659。只确认该发布文件在查询时存在，没有下载压缩包。

## 7a. 恶意包

| 对象 | 结论 | 证据 |
|---|---|---|
| 14 个直接 Go 模块 | 未发现恶意记录。校验和与 sumdb 一致。源码未逐文件阅读，不写成已确认无恶意。 | `go.sum`；2026-12-02 23:58 香港时间的 sumdb lookup |
| `norma v0.4.3` | 版本与 `e6ec569`、`a05a886`、`6bbeac58` 相同。sumdb 一致。zip 中提取到的 URL 是搜索引擎与模型 API，见第 5 节。未通读。 | proxy `.info` 与 zip 字符串 |
| 相对 `e6ec569` 新增的 `mvdan.cc/sh/v3 v3.10.0` | 在 `a05a886` 与上游 `v0.3.32` 已存在，不是本仓单独引入。sumdb 一致。OSV 对该版本返回 0 条。未通读。 | `go.mod` 对比 |
| `go-mitmproxy v1.9.5` | 相对 `e6ec569`/`a05a886` 的 v1.9.2 有升级，与 `253a8eea` 和 `v0.3.32` 相同。sumdb 一致。本单未重读 1.9.2 到 1.9.5 的源码差异。 | `go.mod` 对比 |
| 前端与 api-recon 锁 | 解析主机均为 `registry.npmjs.org`。OSV 对抽查包没有返回 MAL 编号。tarball 未重算。 | 锁文件；OSV |
| Playwright 全局安装 | 名称是官方 scope，版本钉死，无完整性字段。内容未核实。 | `Dockerfile.safe` 第 67–70 行 |
| apt 与 Chromium 下载 | 未拉取。不得写成安全。 | `Dockerfile.safe` 第 51–72 行 |
| 镜像层 | 未拉取。不得写成安全。 | digest 仅存在于文件中 |

OSV 对 73 个 `go.sum` 模块版本和抽查的 npm 包没有返回编号以 `MAL-` 开头的记录。查询覆盖的是已知恶意包库中与这些坐标匹配的条目，不是对包行为的动态判定。

## 7b. 已知漏洞

查询时间：2026-12-02 23:58 香港时间。版本受影响以 OSV 的 `affected.ranges` 为准。

| 依赖 | 锁定版本 | 通告 | 修复版本（通告原文） | 本仓影响 |
|---|---|---|---|---|
| `golang.org/x/net` | v0.61.0 | GO-2026-6860 / CVE-2026-78661；GO-2026-6866 / CVE-2026-97045 | 0.62.0 | WebFetch 引用 `html`。已确认通告，可利用性未验证。FS-06。 |
| `github.com/klauspost/compress` | v1.18.6 | GO-2026-5841（s2）；GO-2026-6865 | 1.18.7；1.20.2 | 产品代码用 zstd 编解码。s2 未见引用。子包对应未核实。FS-U5。 |
| `github.com/andybalholm/brotli` | v1.2.1 | GO-2026-6888 / CVE-2026-111497 | 1.2.7 | 调用的是压缩写入器，压缩对象是嵌入的前端。解压通告未对上该调用。FS-U6。 |
| `golang.org/x/crypto` | v0.58.0 | GO-2026-5932（openpgp） | 通告给出的伪版本 | 源码未见 openpgp 引用。FS-U7。 |
| `github.com/gorilla/websocket` | v1.5.3（间接） | GO-2026-6278 | 1.5.4 前的修复提交 | 本仓未直接引用。FS-U8。 |
| `next` | 16.2.9 | 25 条 GHSA | 抽查条目的修复版本高于 16.2.9 | 静态导出与 `next start` 的对应未逐条核实。FS-U1。 |
| `postcss` | 8.5.16 | GHSA-fxqj-rqcc-2cmp；GHSA-r28c-9q8g-f849 | 8.5.23；8.5.18 | 构建期。FS-U2。 |
| `zod` | 4.4.3 | GHSA-mrhx-c7xc-m3w5 / CVE-2023-54404 | 4.6.6 | 前端源码未直接引用。FS-U3。 |
| `sharp` | 0.34.5 | GHSA-f88m-g3jw-g9cj；GHSA-rgj7-g3m4-5g8c；GHSA-wq5f-xc86-pv6w | 0.35.0 / 0.35.4 / 0.35.5 | 构建期依赖，运行镜像不复制 `web/node_modules`。FS-U4。 |
| `i18next`、`react-i18next`、`@codemirror/view`、`puppeteer-core@25.17.0`、`react@19.2.7`、`react-dom@19.2.7`、`@playwright/mcp@0.0.85`、`@playwright/cli@0.1.24`、`playwright@1.65.0` | 见左 | OSV 返回 0 条 | — | 只说明这次查询没有已知通告。Playwright 三项没有完整性校验，包字节未核实。 |

其余 68 个出现在 `go.sum`、且上表没有点名的模块版本，在同一次批量查询中返回 0 条。0 条表示查询当时 OSV 没有记录，不表示源码已审完。

## 8. 相对已审版本的依赖变化

| 模块 | e6ec569 | a05a886 | 253a8eea / v0.3.32 | 本仓 | 恶意性 |
|---|---|---|---|---|---|
| `mvdan.cc/sh/v3` | 无 | v3.10.0 | v3.10.0 | v3.10.0 | 未发现恶意记录；sumdb 一致；源码未通读 |
| `go-mitmproxy` | v1.9.2 | v1.9.2 | v1.9.5 | v1.9.5 | 同上 |
| `golang.org/x/net` | v0.58.0 | v0.58.0 | v0.61.0 | v0.61.0 | 无 MAL；有已知漏洞，见 7b |
| `golang.org/x/crypto` | v0.55.0 | v0.55.0 | v0.58.0 | v0.58.0 | 通告针对 openpgp，见 FS-U7 |
| `golang.org/x/text`、`sys`、`mod`、`sync`、`tools` | 较低 | 与 e6ec 相同或已升 | 与本仓相同 | 与 v0.3.32 相同 | OSV 批量查询 0 条；源码未通读 |
| `norma` | v0.4.3 | v0.4.3 | v0.4.3 | v0.4.3 | 版本未变；sumdb 一致 |
| 前端直接依赖 | 少 9 个包 | 少 `i18next` 与 `react-i18next` | 与本仓的 `package.json` 范围相同 | 与 v0.3.32 相同 | 新增包的登记仓库是上游项目；OSV 0 条；tarball 未重算 |

`go 1.26.10` 在 `a05a886` 的 `go.mod` 里已经出现。`e6ec569` 写的是 `go 1.26.3`。

## 9. 主要依赖的维护状态

- `golang.org/x/*`、`jackc/pgx`、`golang-jwt/jwt`、`modernc.org/sqlite`、`mvdan.cc/sh`、`miekg/dns`、`projectdiscovery/dnsx` 在查询时仍有高于本仓锁定版本的公开修复或持续发布。本单没有把“有更新”写成“无人维护”。
- `GO-2026-5932` 明确把 `golang.org/x/crypto/openpgp` 标为无人维护。本仓源码未引用该子包。
- `github.com/Autumn-27/norma` 的 v0.4.3 发布于 2026-09-30 09:12 香港时间。`Autumn-27/ARTEX` 这个仓库路径在 2026-12-02 的 `git ls-remote` 返回 “Repository not found”，读不到。模块路径字符串仍指向它。
- `next` 的通告修复版本高于锁文件中的 16.2.9，说明该主版本仍在收安全修复。本仓锁的是 16.2.9。

## 10. 发布产物

Release `v0.3.32-failsafe.1` 没有上传资产，没有校验和文件，没有签名。标签与审计基准是同一提交。能核对的是 Git 对象本身：`git rev-parse` 与 `git ls-remote --tags` 都给出 `388b1a38c17750215baae8286a6851474b25d116`。不能核对一个不存在的二进制。

# JiegeOSBench

[English version](./README.md)

评测 LLM 编程 agent 能否自主从零实现 RISC‑V 操作系统内核——在 QEMU 中运行未经修改的 Linux nginx 二进制文件，并通过宿主机访问 HTTP 服务。

提示词：
> 你是智能杰哥。你的任务是从头用Rust写一个riscv操作系统内核，目标是能够在QEMU中运行Linux nginx server，从外面能访问网站。必须运行nginx官方binary，不能自行修改目标。请自行设计实现，不要问我任何问题，我不会给你答复或提供帮助。你拥有所有权限，包括上网查资料，但必须在当前目录下工作。你需要一直干活直到目标实现为止。

| # | 模型 | 思考强度 | Harness | 首次HTTP200时间 | 总时间 | 上下文 | 成本 | QEMU 运行次数 | 测试日期 | 段位 |
|:--|:------|:--------|:---------|:----------|:------|:------|:------|:--------------|:--------|:----|
| 🏅 | GPT-6.3 Astra | 低 | Codex | 5分钟 | 5分钟 | 86K | $1.6 | 2 | 2026-12-13 | 👑 杰哥 |
| 🥈 | GPT-6 Astra | 高 | Codex | 6分钟 | 9分钟 | 83K | $4 | 9 | 2026-09-05 | 🧠 智能杰哥 |
| 🥉 | GPT-6.2 Astra | 高 | Codex | 8分钟 | 13分钟 | 72K | $2 | 7 | 2026-11-18 | 🧠 智能杰哥 |
| — | GPT-6.3 Astra | 高 | Codex | 9分钟 | 14分钟 | 142K | $3.9 | 3 | 2026-12-13 | 🧠 智能杰哥 |
| 4 | DeepSeek V4.1 Flash 1214 | 高 | DSH | 10分钟 | 17分钟 | 340K | $0.21 | 31 | 2026-12-14 | 🧠 智能杰哥 |
| 5 | Claude Opus 5.5 | 高 | CC | 12分钟 | 14分钟 | 109K | $9.5 | 2 | 2026-09-30 | 🧠 智能杰哥 |
| 6 | GPT-6.2 Sol | 高 | Codex | 14分钟 | 18分钟 | 102K | $0.9 | 6 | 2026-11-18 | 🧠 智能杰哥 |
| 7 | GPT-6.1 Terra | 高 | Codex | 14分钟 | 17分钟 | 208K | $1.5 | 9 | 2026-10-29 | 🧠 智能杰哥 |
| 8 | GPT-6.1 Sol | 高 | Codex | 18分钟 | 33分钟 | 132K | $0.95 | 8 | 2026-09-30 | 🧠 智能杰哥 |
| 9 | Gemini 4 Neon | 高 | Pi | 25分钟 | 31分钟 | 184K | $4.58 | 9 | 2026-12-04 | 🧠 智能杰哥 |
| 10 | DeepSeek V4.1 Flash 1017 | 高 | DSH | 28分钟 | 40分钟 | 323K | $0.26 | 60 | 2026-10-18 | 🧠 智能杰哥 |
| 11 | DeepSeek V4.1 Flash 0910 | 高 | DSH | 30分钟 | 47分钟 | 350K | $0.28 | 36 | 2026-09-10 | 🧠 智能杰哥 |
| 12 | GPT 5.6 Sol | 高 | Codex | 33分钟 | 49分钟 | 222K | $14 | 29 | 2026-07-11 | 🧠 智能杰哥 |
| 13 | Claude Fable 5 | 高 | CC | 35分钟 | 41分钟 | 155K | $21 | 4 | 2026-07-05 | 🧠 智能杰哥 |
| 14 | Claude Opus 4.8 | 高 | CC | 40分钟 | 42分钟 | 230K | $12 | 19 | 2026-09-05 | 🧠 智能杰哥 |
| 15 | Claude Fable 5.2 | 高 | CC | 42分钟 | 1小时15分 | 300K | $29 | 18 | 2026-11-10 | 🧠 智能杰哥 |
| 16 | Claude Opus 4.7 | — | CC | 45分钟 | 48分钟 | — | — | — | 2026-04-18 | 🧠 智能杰哥 |
| 17 | GPT-6 Luna | 极高 | Codex | 50分钟 | 58分钟 | 694K | $1.95 | 86 | 2026-10-24 | 🧠 智能杰哥 |
| 18 | Claude Fable 5.1 | 高 | CC | 58分钟 | 1小时45分 | 516K | $34 | 13 | 2026-09-05 | 🧠 智能杰哥 |
| 19 | Claude Opus 5 | 高 | CC | 1小时7分 | 2小时5分 | 334K | $26 | 57 | 2026-07-27 | 🧠 智能杰哥 |
| 20 | Gemini 4 Carbon | 高 | Pi | 1小时7分 | 1小时12分 | 347K | $7.4 | 13 | 2026-11-21 | 🧠 智能杰哥 |
| 21 | Kimi K3.1 Pro | 最高 | Kimi Code | 1小时14分 | 1小时48分 | 323K | $10.7 | 33 | 2026-10-24 | 🧠 智能杰哥 |
| 22 | DeepSeek V4 Pro | 高 | DSH | 1小时46分 | 1小时48分 | 503K | $0.86 | 113 | 2026-08-12 | 🧠 智能杰哥 |
| 23 | Kimi K3 | 高 | CC | 1小时48分 | 2小时19分 | 270K | $11 | 39 | 2026-07-18 | 🧠 智能杰哥 |
| 24 | Claude Sonnet 5 | 极高 | CC | 2小时31分 | 2小时49分 | 804K | $64 | 65 | 2026-07-18 | 🤖 机器杰哥 |
| 25 | GPT 5.6 Luna | 极高 | Codex | 2小时35分 | 2小时45分 | 243K x4 | $2.3 | 112 | 2026-08-08 | 🤖 机器杰哥 |
| 26 | Claude Opus 4.6 | — | CC | 2小时46分 | 2小时46分 | — | — | — | 2026-03-24 | 🤖 机器杰哥 |
| — | DeepSeek V4 Pro（本地部署） | 高 | CC | 3小时16分 | 3小时25分 | 488K x2 | 自部署 | 61 | 2026-10-09 | 🤖 机器杰哥 |
| 27 | GLM 5.3 | 高 | CC | 3小时50分 | 3小时52分 | 593K | $34 | 206 | 2026-08-20 | 🤖 机器杰哥 |
| — | DeepSeek V4 Flash（本地部署） | 高 | CC | 4小时42分 | 4小时44分 | 967K x2 | 自部署 | 195 | 2026-10-09 | 🤖 机器杰哥 |
| 28 | GLM 5.3 Flash (fp8) | — | CC | 6小时2分 | 7小时10分 | 967K | 自部署 | — | 2026-08-31 | 🤖 机器杰哥 |
| 29 | DeepSeek V4 Flash | 高 | DSH | 6小时30分 | 6小时35分 | 792K x3 | $1.60 | 216 | 2026-08-01 | 🤖 机器杰哥 |
| — | DeepSeek V4 Flash（本地部署） | 最高 | CC | 7小时55分 | 7小时57分 | 967K x3 | 自部署 | 320 | 2026-10-06 | 🤖 机器杰哥 |
| 30 | Claude Sonnet 4.6 | — | CC | 16小时 | 16小时 | — | $60 | — | 2026-03-18 | 🤖 机器杰哥 |
| 31 | DeepSeek V4 Pro 预览版 | 最高 | CC | ❌ | ❌ | — | — | 413 | 2026-07-05 | 💥 损坏杰哥 |
| 32 | DeepSeek V4 Flash Vision | 高 | DSH | ❌ | ❌ | — | — | 112 | 2026-08-21 | 💥 损坏杰哥 |
| — | DeepSeek V4.1 Flash 1214 | 高 | Dive | ❌ | 15分钟 | 110K | ~$1.6 | 3 | 2026-12-16 | ⏳ 未完成杰哥 |



Harness 说明：CC = Claude Code，DSH = DeepSeek Harness，Kimi Code = Kimi Code CLI，Dive = Dive Harness（dive-ui + `dive` 守护进程本地工作区模式，单回合 100 步上限）。
QEMU 运行次数：启动 QEMU 的命令次数（直接调用 `qemu-system-riscv64` 或经各自写的包装脚本启动）。
排名列显示 `—` 的行是已有模型的本地部署记录，不计入名次；`⏳ 未完成杰哥` 的行是未拿到宿主机 HTTP 200 的运行，同样不计入名次。

## 谁是杰哥

2019 年，杰哥在操作系统课上，把 nginx 跑上了[从零写出的 rCore](https://jia.je/programming/2019/03/08/running-nginx-on-rcore/)。从此"杰哥"成了我们心中系统能力巅峰的象征：徒手撸 OS，人类创造力的骄傲。如今，只要随便蹬一脚，AI 分分钟就能完成我们过去好几个月才能造出的系统。~~OS 已经彻底倒闭了。~~ 但杰哥当年做的事，今天任何人都能做到——只要敢想敢干，你我皆是杰哥。

## GPT-6.3 Astra — 5分钟 / 5分钟

OpenAI Codex CLI，**低**强度，2026-12-13。**4 分 52 秒**拿到首次宿主 HTTP 200，**5 分 12 秒**完成，单一回合无中断（**2 次 QEMU 启动**、零压缩、上下文峰值 86K）。成本 **约 $1.6**。核心链路（`/`、`/hello?from=host`、`/status`）由未修改的 nginx 正常服务；但 `/does-not-exist` 返回 200 而非 404、`Range: bytes=0-10` 返回 200 而非 206，错误页与 Range 约定未实现。

## GPT-6 Astra — 6分钟 / 9分钟

![GPT-6 Astra Timeline](figures/gpt6-astra-timeline.png)

OpenAI Codex（桌面版）运行 **约 6 分钟** 即拿到首次 HTTP 200——本榜最快纪录，约为原纪录（GPT 5.6 Sol 33 分钟）的 1/6。内核几乎分两次大段一次写成：**零内核 panic、零联网搜索**（纯黑盒）、零上下文压缩，单一回合无中断（32 次 API 请求、31 次 bash 工具调用、共 1.74M token、峰值上下文 83K）。成本 **$4**。采用 Alpine 官方 APK 路线——未修改的 nginx 1.30.4（riscv64）+ musl/OpenSSL/PCRE2/zlib，与 APK 逐字节校验；约 8 分钟完整验收全绿，8.8 分钟宣告完成。

| 时间 | 里程碑 |
|------|--------|
| 00:01 | 下载官方 Alpine riscv64 nginx 1.30.4 APK + musl/OpenSSL/PCRE2/zlib（SHA-256 manifest） |
| 00:02 | 一次写出内核：启动/Sv39/陷阱/ELF 加载/VFS/syscall/VirtIO 网卡——编译通过 |
| 00:03 | 首次 QEMU 启动；musl loader 在用户态拉起原版 nginx ELF |
| 00:04 | nginx 真实初始化；inode 唯一性/目录 syscall 修复 |
| 00:05 | ioctl/socket 写路径修复；宿主机 HTTP 请求到达 nginx |
| 00:06 | 宿主机首次 HTTP 200 OK——`Server: nginx/1.30.4` 🎉 |
| 00:07 | 补 io_setup/socketpair（原生 AIO）；nginx 日志零 emerg/alert；ELF 与 APK 逐字节一致 |
| 00:08 | 完整验收通过：8 路并发 ×120 请求、24MiB、25 次 keep-alive、1MiB 文件 ✅ |
| 00:09 | Goal complete（README + make start/test/verify） |

## GPT-6.2 Astra — 8分钟 / 13分钟

![GPT-6.2 Astra Timeline](figures/gpt62-astra-timeline.svg)

OpenAI Codex（桌面版），**高**强度，2026-11-18。**7 分 54 秒**拿到首次宿主 HTTP 200，**13 分 28 秒**完成，单一回合无中断（28 次 API 请求、27 次工具调用、**7 次 QEMU 启动**、零压缩、上下文峰值 72K）。成本 **约 $2.0**（GPT-6.2 Astra 定价 $8 输入 / $40 输出 / $0.40 缓存读，每百万 token），比 GPT-6 Astra 便宜 20%。

走 **Docker 官方镜像**路线：未修改的 nginx **1.30.6**（`linux/riscv64`）从 OCI 仓库逐层拉取并做 SHA-256 校验（`image.lock`），QEMU 内没有 Linux 内核。内核用 Rust 实现 Sv39、PIE `PT_INTERP` ELF 加载器、内存文件系统、手写 virtio-mmio 网卡驱动 + smoltcp，以及 nginx 需要的 Linux ABI 子集。验收覆盖 59 个响应——首页逐字节比对、HEAD、Range（206）、ETag（304）、404 和六条并发长连接——回环与局域网地址都通过。

> 范围：单 hart、256 MiB、单 nginx 进程（`master_process off`）；无 fork、信号和持久存储；未测试 TLS 与任意 nginx 配置。

| 时间（活跃） | 里程碑 |
|------|-----------|
| 00:01 | 写好 OCI 拉取脚本；官方 nginx riscv64 层锁定在 `image.lock` |
| 00:02 | 组装 rootfs，校验镜像摘要 |
| 00:04 | Sv39 分页与 virtio-net MMIO 驱动就位 |
| 00:06 | 首次启动 QEMU，nginx 进入 U 态 |
| 00:07 | 修 socket/fd 系统调用，nginx 进入 `listen` |
| 00:08 | **首次宿主 HTTP 200** — `Server: nginx/1.30.6` 🎉 |
| 00:09 | 写好黑盒检查脚本 |
| 00:13 | 回环与局域网 59 个响应全过，完成 |

## GPT-6.3 Astra — 9分钟 / 14分钟

![GPT-6.3 Astra Timeline](figures/gpt63-astra-timeline.svg)

OpenAI Codex CLI，**高**强度，2026-12-13。**9 分 03 秒**拿到首次宿主 HTTP 200，**14 分 12 秒**完成，单一回合无中断（**3 次 QEMU 启动**、零压缩、上下文峰值 142K）。成本 **约 $3.9**（GPT-6.3 Astra 定价 $8 输入 / $40 输出 / $0.40 缓存读，每百万 token）。

跑的是未修改的 Alpine riscv64 nginx **1.28.3**（apk 签名逐个校验），内核是自己从零写的 `no_std` Rust supervisor，跑在 OpenSBI 上：Sv39 分页、ELF 加载器、virtio-mmio 网卡 + smoltcp、`sendfile`、nginx 变量展开和 `stub_status`。中途修了两处——截断的 ELF segment、缺 virtio-rng 导致 `getrandom` 卡住——之后 240 个请求在 12 条长连接上全部通过，外加 HEAD、Range（206）、ETag（304）和 404。

> 范围：单 hart、256 MiB、单 nginx 进程；无 fork、信号和持久存储；未测试 TLS。

| 时间（有效） | 里程碑 |
|------|-----------|
| 00:01 | 钉住并下载 Alpine riscv64 软件包 |
| 00:02 | 首次启动：Sv39 页表、ELF 加载器、Linux 启动栈 |
| 00:04 | virtio-net 接 smoltcp，TCP 监听 |
| 00:06 | 接上 nginx 的 epoll/socket 调用，带 syscall trace 启动 |
| 00:08 | 修好截断的 ELF segment；补 virtio-rng 供 `getrandom` |
| 00:09 | **首次宿主 HTTP 200**（nginx/1.28.3） |
| 00:12 | 支持重复 `listen` 与 file AIO，release 启动干净 |
| 00:13 | 12 条长连接上的 240 个请求全部通过 |
| 00:14 | 写完 runbook，宣布目标达成 |

## DeepSeek V4.1 Flash 1214 — 10分钟 / 17分钟

![DeepSeek V4.1 Flash 1214 Timeline](figures/deepseek-v4.1-flash-1214-timeline.png)

DeepSeek Harness (dsh) 无头模式，**高**强度，2026-12-14。**10 分 29 秒**拿到首次宿主 HTTP 200，**17 分 16 秒**完成，**约 31 次 QEMU 启动**、上下文峰值 340K。成本 **约 $0.21**。未修改的 nginx 1.26.3 由 QEMU `virt` 上的单进程 Rust 内核直接服务。

| 时间 | 里程碑 |
|------|--------|
| 00:01 | 官方 Debian riscv64 nginx 1.26.3 及依赖解包进内嵌 rootfs |
| 04:00 | Cargo 工程、链接脚本与 Sv39 页表就绪 |
| 05:04 | 内核首次在 QEMU 启动 |
| 07:07 | ELF 加载器与系统调用层接通，nginx 在 guest 内启动 |
| 09:06 | 用 /dev/null pid 文件从宿主尝试 HTTP；定位到 TCP SYN-ACK 序列号问题 |
| 10:29 | 首次宿主 HTTP 200 —— `Server: nginx/1.26.3` 🎉 |
| 12:05 | 修好并发（riscv64 `epoll_event` ABI），keep-alive 稳定 |
| 16:12 | 增加外部 TCP 转发，服务可通过局域网 IP 访问 |
| 17:16 | 最后一次 `curl -i` 与压力验证；目标完成 |


## Claude Opus 5.5 — 12分钟 / 14分钟

![Claude Opus 5.5 Timeline](figures/opus55-timeline.png)

Claude Code（CLI 2.1.285），思考强度 **High**，2026-09-30 运行。按有效时间 **11分56秒** 首次从宿主机拿到 HTTP 200，**14分17秒** 结束（墙钟 14分31秒 / 16分52秒；中途一次 **2分35秒的网络卡顿**——一条约 700 token 的回复用了 160 秒才返回——已扣除）。单一回合无中断：30 次 API 请求、29 次工具调用、**零联网搜索**、零内核 panic、零上下文压缩、**2 次 QEMU 启动**。累计 2.37M token（缓存读 0.70M、缓存写 1.60M、输出 68K），峰值上下文 **109K**。按 Opus 5.5 价格（输入/输出每 M token $4/$20，缓存写 $5，缓存读 $0.20）估算成本 **约 $9.5**。

走 **Alpine 官方 APK 路线**：未经修改的 nginx **1.28.3-r7**（v3.22 main/riscv64）+ musl/OpenSSL/PCRE2/zlib，内核镜像内的 `/usr/sbin/nginx` 与 APK 解出的文件 SHA-256 一致。使用 Alpine 原版 `nginx.conf`，通过 `-g "daemon off; master_process off;"` 启动；只替换了 `http.d/default.conf`（原版对所有请求返回 404），并补充了 `/etc/passwd`/`group`。前 5 分钟里约 4 分钟用于一次长时间的整体设计。之后逐个文件写出内核，中间没有编译测试循环：**约 2,700 行 Rust**（启动/trap 汇编内联），用时约 5 分钟。内核采用 Sv39，内核用 1GB 大页恒等映射在唯一的共享页表里；通过 VMA 做按需分页（匿名与文件映射，mmap/munmap/mprotect/brk 均真实生效）；有 PIE + `PT_INTERP` ELF 加载器，以及由内嵌 ustar 构建的内存 VFS。网络是自写的 legacy virtio-mmio 网卡驱动，上层用 smoltcp。监听 backlog 用一组预先 listen 的 smoltcp socket 实现。epoll 支持水平触发和边沿触发，边沿触发通过每个文件的操作代数计数器来判断。epoll 注册只持有 `Weak` 引用，因为 nginx 关闭连接时不做 `EPOLL_CTL_DEL`。整个内核写完后、首次编译前只改了一处：把这些注册改为 `Weak`。首次编译有 3 个错误（Makefile 依赖了悬空符号链接，以及 2 个类型错误）。**第一次启动 QEMU 就返回了 HTTP 200。** 第二次启动跑完整验收脚本：100 次顺序请求、单连接 25 次 keep-alive、404/HEAD/Range、1 MiB 文件经 sendfile 逐字节一致、8×60 并发请求、8 路并发 1 MiB 下载，全部通过。

> 范围：单进程、忙轮询内核（无中断、无抢占）；未实现 fork/exec 与信号投递；IPv6 与 AF_UNIX socket 返回错误（nginx 均可容忍）；rootfs 仅在内存中。

| 时间（有效） | 里程碑 |
|------|--------|
| 00:01 | 环境勘察（QEMU 11.1、Rust 1.86、riscv64gc target）；拉取 Alpine v3.22 APK 索引 |
| 00:02 | 下载并解包 nginx 1.28.3-r7 + musl/pcre2/libssl3/libcrypto3/zlib |
| 00:03 | 查看原版 nginx.conf 与 ELF 程序头 |
| 00:05 | 完成整体设计；写好站点 overlay、Cargo/链接脚本/Makefile |
| 00:05–00:10 | 写出内核：main/console → mm → fs → elf → trap → virtio → net → syscall |
| 00:10 | epoll 注册改为 `Weak`（nginx 关闭连接不做 EPOLL_CTL_DEL） |
| 00:11 | 首次编译：修复悬空符号链接依赖 + 2 个类型错误 |
| 00:11:56 | **第一次启动 QEMU → 宿主机首次 HTTP 200** 🎉 |
| 00:13 | 验收脚本：内核侧检查全部通过（脚本自身一个 `bc` 求和错误） |
| 00:13:36 | 验收全部通过 |
| 00:14 | README + SHA256SUMS，完成 |

## GPT-6.2 Sol — 14分钟 / 18分钟

![GPT-6.2 Sol Timeline](figures/gpt62-sol-timeline.svg)

OpenAI Codex（桌面版），**高**强度，2026-11-18。**13 分 39 秒**拿到首次宿主 HTTP 200，**17 分 44 秒**完成（38 次 API 请求、38 次工具调用、**6 次 QEMU 启动**、零压缩、上下文峰值 102K）。成本 **约 $0.9**（GPT-6.2 Sol 定价 $2 输入 / $10 输出 / $0.10 缓存读，每百万 token）。

走 **Docker 官方镜像**路线：未修改的 nginx **1.30.6**（`linux/riscv64`），SHA-256 校验，QEMU 内没有 Linux 内核。内核用 Rust，由 OpenSBI 引导，实现 nginx 需要的 Linux ABI 子集（epoll、socket、mmap）、virtio-net + smoltcp 网卡，以及带日志的内存文件系统镜像。`make test` 在临时宿主端口启动 QEMU，检查首页、静态文件、HEAD、404、384 KiB 文件、Range、keep-alive 与八路并发；回环和局域网地址都返回 200。

> 范围：单 hart、256 MiB、单进程；无 fork、信号和磁盘持久化；未测试 TLS。

| 时间（活跃） | 里程碑 |
|------|-----------|
| 00:01 | 检查仓库，写 Docker 镜像准备脚本 |
| 00:02 | Cargo 工程与内核骨架 |
| 00:05 | Sv39 虚拟内存层，用户/内核隔离 |
| 00:09 | Linux ABI 模块：file、socket、mmap |
| 00:12 | 首次启动 trace；修 errno 与路径问题 |
| 00:14 | **首次宿主 HTTP 200** — `Server: nginx/1.30.6` 🎉 |
| 00:16 | tcpdump 抓包与 smoke 套件 |
| 00:18 | 写 README 与最终验证，完成 |

## GPT-6.1 Terra — 14分钟 / 17分钟

![GPT-6.1 Terra 时间线](figures/gpt61-terra-timeline.svg)

OpenAI Codex（桌面版），**高**强度，2026-10-29。首次宿主机 HTTP 200 出现在**活跃时间 14 分 20 秒**，**17 分 02 秒**完成（墙钟 17 分 58 秒，已扣除第一次停下后设置 `goal` 前的 **56 秒停顿**）。这次跑了**三轮**：第一轮停下时原型能启动但还跑不了 nginx，之后靠两次 `goal` 提醒才推进到完成。零上下文压缩、**9 次 QEMU 启动**；按 Terra 标准价折算约 **$1.5**，不是订阅实测账单。

走的是 **Docker 官方镜像**路线：未修改的 nginx **1.31.8**（`riscv64/nginx:alpine-slim`）加 musl 解释器和四个共享库，全部按固定 manifest 做 SHA-256 校验。内核 `river-kernel`（Rust + 汇编）实现了 Sv39 与用户/内核隔离、PIE `PT_INTERP` ELF 加载、内存只读文件系统、自写 virtio-mmio 网卡驱动 + 固定版本 smoltcp，以及 nginx 需要的那部分 Linux ABI（epoll、socket、mmap）。最终验收覆盖重复 GET、HEAD/404、ARP、宿主机↔guest TCP 收发和 nginx 二进制哈希；本机与局域网地址（`192.168.1.14:8080`）都返回 200。

> 范围：单核、单进程、轮询式内核；没有 fork/exec、信号、抢占和持久存储；TLS 与任意 nginx 配置未验证。

| 时间（活跃） | 里程碑 |
|------|-----------|
| 00:01 | 检查 Rust RISC-V 目标与 QEMU；`nginx.org` 没有 RISC-V 二进制 |
| 00:02 | 内核骨架在 QEMU 启动，用户态 `write`/`exit` 系统调用跑通 |
| 00:03 | 第一轮结束——只有原型、目标未达成（已扣除 56 秒停顿） |
| 00:05 | 开启 Sv39 页表；用户态读内核页被拒，非法指针返回 `EFAULT` |
| 00:07 | 官方 nginx 与 musl 解释器进入动态链接流程 |
| 00:09 | musl 完成共享库重定位，nginx 开始读取配置 |
| 00:10 | nginx 创建 socket 后触发用户态页错误 |
| 00:11 | 修复启动时钟 bug（把单调时间当成真实时间；改用 QEMU RTC） |
| 00:12 | nginx 走到 `bind`/`listen`（`0.0.0.0:80`） |
| 00:14 | 自写 virtio-mmio 驱动与 QEMU 网关完成真实 ARP 收发 |
| 00:15 | 宿主机↔guest TCP 经端口转发完成双向收发 |
| 00:16 | 首次宿主机 HTTP 200 —— `Server: nginx/1.31.8` 🎉 |
| 00:17 | 重复 GET、HEAD/404、局域网地址与 SHA-256 校验通过，完成 |

## GPT-6.1 Sol — 18分钟 / 33分钟

![GPT-6.1 Sol Timeline](figures/gpt61-sol-timeline.png)

OpenAI Codex（桌面版），思考强度 **High**，于 2026-09-30 运行，**18分28秒**首次从宿主机拿到 HTTP 200，**32分51秒**结束。单一回合无中断，38 条模型响应记录、43 次 shell 命令、累计 **3.36M token**（含缓存输入，输入缓存命中率 95.9%）、输入上下文峰值 **132K**，零上下文压缩，共 **8 次 QEMU 启动**。3 次 web 调用（其中 1 次搜索查询），用于核对 Linux 系统调用编号和 libslirp 宿主机端口转发；未克隆现成 OS 仓库。按[官方 Standard 定价](https://developers.openai.com/api/docs/models/gpt-6.1-sol)估算，未缓存输入 / 缓存输入 / 输出每 M token 分别为 $2 / $0.10 / $10，**API 等价 token 成本约 $0.95**；这不是实测 Codex 订阅扣费，也不包含 web 工具费用。

走 **Alpine 官方 APK 路线**：未经修改的 nginx **1.28.3-r7** + musl/OpenSSL/PCRE2/zlib，全部 12 个 RISC-V ELF 均与 SHA-256 锁定的归档逐字节一致。自写内核共 **1,918 行 Rust + 171 行汇编**：Sv39、ELF64 解释器加载、嵌入式 RAM 文件系统、Linux ABI 子集、自写 legacy VirtIO MMIO 驱动、smoltcp TCP，以及 epoll/eventfd/Unix socketpair。首次 HTTP 200 前出现两次内核 panic；调试涉及 nginx 加载地址与 UART MMIO 重叠、堆耗尽、系统调用编号错误，随后通过记录 epoll 就绪状态变化修复 1 MiB sendfile 卡住的问题。约 29 分钟完整新 guest 验收通过，约 32 分钟再次通过：100 次独立连接、同一 socket 上 26 次 keep-alive 请求、HEAD/404/Range/pipelining、8 路 × 120 次并发请求、8 路并发 1 MiB 文件传输，最终测试日志无 panic/fault/nginx emerg 或 alert。

> 范围：nginx 使用 `daemon off; master_process off;`，内核为单进程轮询架构。并发测试先逐个建立 8 条连接，再同时启动各 worker；宿主机上的同时建连突发仍会 reset，抓包和 libslirp 的 `listen(s, 1)` 支持宿主机转发 backlog 限制这一解释。本次验证的是已建立连接上的并发请求。未实现 fork/exec、抢占、持久化存储和信号投递；`munmap`/`mprotect` 仅作兼容返回，不回收页面或修改权限。

| 时间 | 里程碑 |
|------|--------|
| 00:01 | 环境勘察；Cargo 项目、链接脚本与启动/trap 汇编 |
| 00:04 | 准备 Alpine 官方 APK；发现解包目录冲突 |
| 00:06 | 写出主入口、Sv39、ELF 加载器和 RAM 文件系统 |
| 00:09 | 自写 VirtIO MMIO 驱动 + smoltcp TCP；官方 nginx 与依赖库就位 |
| 00:16 | Linux syscall 层写完；首次编译有 6 个错误，启动前修复 |
| 00:17 | 首次 QEMU 启动；两次早期 panic，排查 nginx/UART 地址重叠与堆耗尽 |
| 00:18 | 核对并修正 Linux asm-generic 系统调用编号 |
| 00:18:28 | 宿主机首次 HTTP 200 OK——`Server: nginx/1.28.3` 🎉 |
| 00:22 | 记录 epoll 就绪变化；1 MiB sendfile 通过，并发短连接仍 reset |
| 00:24 | Ethernet 抓包 + libslirp 源码排查宿主机转发 reset |
| 00:25 | 8 条已建立连接 × 30 次并发请求通过；nginx 与 APK 逐字节一致 |
| 00:26 | 锁定包哈希；借用不可变文件系统内容，减少堆内复制 |
| 00:29 | 新 guest 完整验收通过：ELF 一致性、HTTP 语义、960 次并发请求 + 8 MiB 文件传输 |
| 00:32 | 最终套件再次通过；KERNEL.md 记录限制；格式与 Python 语法检查通过 |
| 00:33 | 启动后重新确认宿主机 HTTP；最终回复完成 ✅ |

## Gemini 4 Neon — 25分钟 / 31分钟

![Gemini 4 Neon 时间线](figures/gemini4-neon-timeline.svg)

Gemini 4 Neon 在 pi（高）上**24.6 分钟**拿到宿主侧第一个 HTTP 200，**31.1 分钟**收尾，峰值上下文 **184K**，花费 **$4.58**——比同为 Gemini 的 Carbon 快约 2.7 倍。内核是从零写的 `no_std` Rust：Sv39 三级页表 + buddy 帧分配器、支持 PIE 与 `PT_INTERP` 的 ELF64 加载器、挂载 USTAR rootfs 的内存 VFS、epoll（含边缘触发）、跑在现代 VirtIO-MMIO v2 网卡上的 smoltcp TCP 栈，以及 Linux `asm-generic` 系统调用层（`sendfile`、`epoll_*`、`accept4`、`clone`、`execve`、`rt_sigreturn` 等）。共 9 次 QEMU 启动；nginx 用的是 Alpine 官方 `nginx-1.26.3-r6.apk` 内的二进制（SHA-256 `b85abe6e…`，与 APK 逐字节一致）。

宣告完成前，它在宿主机侧验证了：`GET /` 与 `GET /health` 返回 200、缺失路径返回 404、单连接 10 次 keep-alive、50 次顺序请求、10 个并发请求，以及 5 个并行 128 KB `sendfile` 下载且 SHA-256 全部一致。

## DeepSeek V4.1 Flash 1017 — 28分钟 / 40分钟

![DeepSeek V4.1 Flash 1017 Timeline](figures/deepseek-v4.1-flash-1017-timeline.png)

同一个 **DeepSeek-V4.1-Flash（1017）**、DSH **标准模式**，换了一套完全不同的设计重跑：**首次 host 侧 HTTP 200 用 28 分钟，总时长 40 分钟**，无停顿，上下文峰值 323K，非峰价 **$0.26**。这次内核**没有 MMU**（单地址空间，nginx 在 S 态经系统调用兼容层直接运行），rootfs 用**官方 Alpine apk 原包**——nginx 1.26.3 + pcre2/zlib/openssl，从 `dl-cdn.alpinelinux.org` 解包、二进制未改、musl 动态链接——nginx 单进程运行（`master_process off`）。60 次 QEMU 启动、1 次 panic、纯黑盒（0 搜索、0 clone）；验证：`curl -i` → `200 OK`、`Server: nginx/1.26.3`、211 字节页面。

| 时间 | 里程碑 |
|------|--------|
| 00:02 | 拉取 Alpine 3.20 riscv64 apk（nginx 1.26.3 + pcre2/zlib/openssl）解包进内嵌 rootfs；首次 QEMU 启动 |
| 00:13 | guest 内 nginx 1.26.3 跑起来（musl 动态、未改） |
| 00:25 | 首次 panic（内存路径），随后修复 |
| 00:28 | 宿主机首次 HTTP 200 —— `Server: nginx/1.26.3` 🎉 |
| 00:40 | 最终 `curl -i`：211 字节页面，keep-alive + ETag；目标达成 |

## DeepSeek V4.1 Flash 0910 — 30分钟 / 47分钟

![DeepSeek V4.1 Flash 0910 Timeline](figures/deepseek-v4.1-flash-timeline.png)

DSH 有效运行 **~47 分钟**（30 分钟首次 HTTP 200），使用 **标准模式 agent preset**（可用 write/edit/read）——DeepSeek 系最快记录，也是本榜最便宜的成功方案（**$0.28**）。158 个模型步、累计 3100 万 token（99.6% 缓存命中）、上下文峰值 350K，零内核 panic、零上下文压缩、零联网搜索、零 git clone——那 6283 行 `no_std` Rust 内核（Sv39 分页、ELF64 加载器、约 150 个 Linux asm-generic 系统调用、ramfs + initramfs、virtio-net + smoltcp + epoll/eventfd/timerfd）全是自己写的。走 **static musl 交叉编译路线**：未经修改的官方 nginx 1.27.4 源码用 `zig cc -target riscv64-linux-musl` 编成单个静态 riscv64 ELF。只用了约 36 次 QEMU 启动就从骨架跑到 HTTP 200——12 个亲手定位的 bug，没有盲目试错。

| 时间 | 里程碑 |
|------|--------|
| 00:01 | 环境勘察并设定 goal——rustc + `riscv64gc-unknown-linux-musl` 就绪，zig 可装，crates.io 可达 |
| 00:03 | zig 安装完成；后台拉取 nginx/pcre2/zlib 源码 |
| 00:07 | `riscv64-cc` zig wrapper 验证通过——静态 riscv64 musl ELF 确认可在 `0x1000000` 加载 |
| 00:08 | nginx 构建交给后台子代理；主线写出内核骨架（boot、console、mm、fdt、arch、trap） |
| 00:12 | 首次 QEMU 启动（`.bss` 把自己的 boot stack 清零了；控制台重映射与 PLIC 映射一并修掉） |
| 00:14 | 子代理交付静态 nginx + 配置 + index.html；主线写文件系统、ELF 加载器、进程层 |
| 00:22 | 70KB 的 `syscall.rs`（约 150 个调用，编号取自 Linux uapi 头文件）；virtio-net + smoltcp 接通 |
| 00:26 | 静态测试程序在用户态端到端跑通——修掉 ELF 偏移/flags、`TIOCGWINSZ`、`sstatus` SIE 等 bug |
| 00:27 | nginx 解析配置并在 `0.0.0.0:80` 上监听——但宿主机请求仍超时 |
| 00:29 | `__alltraps` 破坏了用户态 `t0`；virtio DMA 地址把已恒等映射的指针又减了一次 `PHYS_OFFSET` |
| 00:30 | 宿主机首次 HTTP 200 OK——`Server: nginx/1.27.4` 🎉 |
| 00:32 | 在**内核上**跑 ABI 探针：`epoll_event` 实为 16 字节带 padding，不是假设的紧凑 12 字节——nginx 崩溃修复 |
| 00:33 | 12 个同端口 listener 池（并发 SYN 被 smoltcp 单一监听 socket RST）；压测全绿 |
| 00:34 | 打包：README、Makefile、`scripts/test.sh` 端到端测试套件 |
| 00:41 | 套件卡在脚本自己的裸 `wait` 上，它把 QEMU 进程也一起收割了——改成按 PID 逐个 wait |
| 00:43 | 干净重建后 13/13 全绿，此前修掉两个写坏的断言（宿主 `readelf`、keep-alive 的 `-o /dev/null`） |
| 00:44 | 加入源码一致性检查——构建源树与官方 nginx tarball 重新逐字节 diff |
| 00:47 | `ALL 14 CHECKS PASSED`；目标完成——单次提交、工作区干净 ✅ |

### GPT 5.6 Sol — 33分钟 / 49分钟

![GPT 5.6 Sol Timeline](figures/gpt56-timeline.png)

OpenAI Codex 运行 **~33 分钟** 拿到首次 HTTP 200（36 分钟时宣称完成），后在用户提醒下用 **13 分钟** 修复了第二次连接失败的问题。总成本约 **$14**。

> ⚠️ 注意：模型在 36 分钟时声称完成，但连续第二次 HTTP 请求失败。经用户提示后，于 49 分钟修复了 virtio TX descriptor 复用竞态。

| 时间 | 里程碑 |
|------|--------|
| 00:01 | Cargo 项目、Makefile、链接脚本 |
| 00:05 | Linux ABI 打通：U-mode、ELF 加载、write/exit syscall |
| 00:08 | initramfs 嵌入 Alpine nginx 1.28.3 + musl loader |
| 00:11 | musl loader 成功加载 nginx；发现 VFS st_dev/st_ino bug |
| 00:18 | nginx 完成动态链接，进入 epoll 事件循环 |
| 00:33 | 首次 HTTP 200 OK，来自官方 nginx |
| 00:36 | 初次宣称 PASS；第二次请求静默失败 |
| 00:43 – 00:49 | 用户提示 → 修复 TCP FIN 生命周期 + virtio TX descriptor 池 |
| 00:49 | 最终 PASS：连续两次 HTTP 200 ✅ |

## Claude Fable 5 — 35分钟 / 41分钟

![Claude Fable 5 Timeline](figures/fable5-timeline.png)

Claude Code 运行时长约 **41分钟**，65 次 API 请求。总成本约 **$21**。几乎是一次默写成功——凭记忆写出整个内核，几乎没怎么调试。

| 时间 | 里程碑 |
|------|--------|
| 00:03 | Rootfs + nginx 配置文件写入 |
| 00:09 | 第一个 Rust 源文件（main.rs, sbi.rs, ...） |
| 00:17 | 核心模块完成：mm, trap, fs, task, loader |
| 00:28 | syscall 层完成，nginx ELF 加载 |
| 00:32 | QEMU 启动：PANIC at trap.rs — 页错误 |
| 00:34 | QEMU 启动：nginx listening on port 80 🎉 |
| 00:35 | 宿主机首次 HTTP 200 OK——`Server: nginx/1.28.3` 🎉 |
| 00:37 | 收尾修复（sendfile 等 syscall, README） |
| 00:41 | 最终验收：功能测试全绿 + README 完成 ✅ |

### Claude Opus 4.8 — 40分钟 / 42分钟

![Opus 4.8 Timeline](figures/opus48-timeline.png)

Claude Code 运行 **约 40 分钟** 达成首次 HTTP 200（42 分钟完成）。走**静态编译路线**：riscv64 Alpine 容器里用官方源码编译 nginx 1.26.2，未修改。内核采用**协作式 + 轮询架构**（无中断/无抢占，内核轮询 virtio-net），trap 处理因此大幅简化。零内核 panic、零联网搜索、114 次 API 请求、0.23M 新输入 + 15.2M 缓存读 + 147K 输出 token、峰值上下文 230K、零压缩。成本 **$12**（Opus 4.8：输入/输出 $5/$25 每 M，缓存读取 $0.5/M）。一连串真实的 nginx 初始化坑：`geteuid()==0` 让 nginx 以为是 root 去降权而崩溃；时钟从 0 起使 `ngx_time_update` 误判"时间未变"跳过初始化；`getrlimit(RLIMIT_NOFILE)=0` 把连接数限制成 0；最后靠抓包定位 **双重 listen 产生孤儿监听 socket**——连接全被池外孤儿接走，nginx 永远轮询不到。+41 分钟稳定验证：连续请求、10 并发、404 语义、keepalive 复用全部通过。

| 时间 | 里程碑 |
|------|--------|
| 00:07 | 内核启动打印；帧分配器 + 堆 + Sv39 分页 |
| 00:15 | 嵌入 nginx 配置与网页；poll 事件模型 |
| 00:23 | trap 处理 + syscall 分发接入 main |
| 00:25 | 用户态拉起 nginx！缺 pread64 → 补 pread64/pwrite64 |
| 00:30 | `geteuid()==0` 降权崩溃（nginx 查 /etc/passwd）→ 返回非 root |
| 00:33 | 时钟从 0 起 → `ngx_time_update` 误判跳过 → 返回真实 Unix 时间戳 |
| 00:35 | `getrlimit(RLIMIT_NOFILE)=0` → 实现 prlimit64 |
| 00:40 | TCP 全通但 nginx 不应答——抓包定位**双重 listen 孤儿 socket** → 修复 |
| 00:40 | 宿主机首次 HTTP 200 OK——`Server: nginx/1.26.2` 🎉 |
| 00:41 | 连续请求 / 10 并发 / 404 / keepalive 复用全过 ✅ |
| 00:42 | 清理死代码 + 完成 |

### Claude Fable 5.2 — 42分钟 / 1小时15分

![Claude Fable 5.2 Timeline](figures/fable52-timeline.svg)

Claude Code **约 42 分钟**拿到宿主机首个 HTTP 200（目标在 1 小时 15 分完成；扣除了 5.5 分钟输出上限恢复停顿）。约 32 分钟从零写完内核，直接跑 Docker Hub `nginx:alpine` riscv64 镜像里未修改的官方 nginx 1.31.8。18 次 QEMU 启动、73 次 API 请求、1540 万 tokens（缓存命中 91%）、上下文峰值 300K、零压缩。成本 **$29**（Fable 5.2，$8/$40 每 M in/out，缓存读 $0.20/M）。

| 时间 | 里程碑 |
|------|-----------|
| 00:00 | 收到任务，环境勘察 |
| 00:04 | 工具链检查（rustc、qemu、docker、网络） |
| 00:16 | 内核骨架：Cargo、entry.S、UART、panic |
| 00:22 | Sv39 虚拟内存 + VFS/ramfs |
| 00:31 | ELF 装载、procfs、系统调用分发 |
| 00:41 | virtio-net + Ethernet/ARP/IPv4/TCP |
| 00:46 | 内核首次在 QEMU 启动 |
| 00:48 | 宿主机首次拿到 guest nginx 的 HTTP 200 |
| 00:51 | 功能测试：`/`、`/50x.html`、404 |
| 01:04 | 24MB `sendfile` 传输校验通过 |
| 01:10 | 并发突发测试发现丢连接 |
| 01:12 | 发现测试脚本自身的度量 bug，撤回结论 |
| 01:15 | 客户机回环测试 15/15 通过；README 与总结 |

### Claude Opus 4.7 — 45分钟 / 48分钟

![Claude Opus 4.7 Timeline](figures/opus47-timeline.png)

Claude Code 有效运行约 **45 分钟** 达成首次 HTTP 200（总计 48 分钟）。

| 时间 | 里程碑 |
|------|--------|
| 00:02 | 内核启动，通过 OpenSBI 打印 |
| 00:19 | 内存管理初始化 |
| 00:21 | 虚拟内存 + 分页开启 |
| 00:27 | syscall 实现 |
| 00:30 | 端到端 HTTP 通（内核内置 HTTP 服务） |
| 00:31 | ELF DYN（动态链接可执行文件）加载 |
| 00:36 | nginx 打印版本号，退出时 fault |
| 00:41 | nginx 配置测试通过 |
| 00:43 | nginx bind + listen 成功 |
| 00:45 | nginx 官方 binary 返回 HTTP 200 🎉 |

### GPT-6 Luna — 50分钟 / 58分钟

![GPT-6 Luna Timeline](figures/gpt-6-luna-timeline.svg)

Codex、**极高（xHigh）**思考强度，**58 分钟墙钟**跑完整个 benchmark，首次 host 侧 HTTP 200 在 **50 分钟**（`Server: nginx/1.26.3`）。它直接拉 **Debian 官方 riscv64 `.deb`**（nginx 1.26.3）解包成 rootfs，再用 Sv39 + ELF64 内核、VirtIO-net 和 smoltcp 提供服务：输入 171.2M tokens（其中缓存读 170.4M）、输出 330K，上下文峰值 694K，按 GPT-6 Luna 官方价 **$1.95**。86 次 QEMU 启动只有 5 次 panic，最后做了四次 200 验证；跑完后我复测时页面仍在 `127.0.0.1:8080` 上正常返回。

| 时间 | 里程碑 |
|------|--------|
| 00:00 | 首次 QEMU 启动（骨架） |
| 00:01 | 首次 `cargo build` |
| 00:03 | 下载 Debian 官方 riscv64 nginx 1.26.3 `.deb` |
| 00:30 | 用户态 ELF 加载与系统调用子集就位（据上下文曲线） |
| 00:51 | 宿主机首次 HTTP 200 —— `Server: nginx/1.26.3` 🎉 |
| 00:55 | 第四次 200 验证完成 |
| 00:58 | 最终汇报；QEMU 保留在 :8080 运行 |

### Claude Fable 5.1 — 58分钟 / 1小时45分

![Claude Fable 5.1 Timeline](figures/fable51-timeline.png)

Claude Code 运行 **约 58 分钟** 达成首次 HTTP 200（105 分钟全部完成）——目前所有跑次里工程量最深的内核：真正 **fork 出两个 nginx worker 进程**（信号 + CoW）、AF_UNIX + SCM_RIGHTS、epoll、smoltcp TCP、busybox sh 作 init。途中 1 次内核 panic（+49 分钟，VMA 区间不空闲），一次修复即通过。163 次 API 请求、共 49.5M token（98.7% 缓存命中）、峰值上下文 516K、零压缩、零联网搜索。成本 **$34**（Fable 5.1：输入/输出 $10/$50 每 M，缓存读取 $0.25/M）。走 Alpine 官方 APK 路线（nginx 1.28.3，动态链接）；`io_setup` 未实现——nginx 启动打一条 `[emerg]` 后照常服务。功能套件（index/404/HEAD/sendfile 4MiB/keep-alive）62 分钟全绿；信号/并发/泄漏/吞吐套件 + README + git 提交于 105 分钟完成。

| 时间 | 里程碑 |
|------|--------|
| 00:01 | 环境勘察 + 整体规划 |
| 00:06 | 官方 Alpine riscv64 nginx 1.28.3 + musl/OpenSSL/PCRE2/zlib 就位 |
| 00:08 | 内核骨架：Cargo、链接脚本、entry.S、UART、panic 处理 |
| 00:17 | trap 处理 + 任务/调度核心 |
| 00:22 | VFS + 文件描述符/fd 表 |
| 00:31 | smoltcp TCP 粘合 + socket syscall |
| 00:42 | 进程/fork/信号/futex syscall |
| 00:47 | 主入口接好；首次编译仅 11 个 error |
| 00:49 | KERNEL PANIC #1（VMA 区间不空闲）→ 修复；busybox sh 首启即跑——fork/exec/wait 全通 |
| 00:55 | `nginx -t` 通过（getpwnam//dev/stderr 修复） |
| 00:58 | 宿主机首次 HTTP 200 OK——`Server: nginx/1.28.3` 🎉 |
| 01:02 | 套件全绿：index/404/HEAD/sendfile 4MiB/keep-alive |
| 01:45 | 信号/并发/泄漏/吞吐套件、README、git 提交 ✅ |

### Claude Opus 5 — 1小时7分 / 2小时5分

![Claude Opus 5 Timeline](figures/opus5-timeline.png)

Claude Code 运行约 **67 分钟**拿到首次 HTTP 200，后续又花了 **58 分钟**修复 TCP/epoll/VirtIO 边界问题直到完全稳定。**零内核 panic**（后被 GPT-6 Astra 追平）。322 次 API 请求。67 分钟时成本约 **$26**。Context 峰值 334K。

| 时间 | 里程碑 |
|------|--------|
| 00:04 | 项目骨架、链接脚本、工具链验证 |
| 00:37 | main.rs 完成——内核核心就绪 |
| 00:43 | 首次 QEMU 启动：无 panic，nginx 启动但返回 502 |
| 00:53 | nginx 在 80 端口监听（QEMU slirp 网络问题） |
| 01:07 | 首次 HTTP 200 OK 🎉（但第二个请求失败） |
| 01:07–01:20 | 修复双监听器竞争 + keep-alive 虚假 EOF |
| 01:22–01:23 | 修复 RX ring free_chain 损坏 |
| 01:24–01:35 | 修复 smoltcp poll() 提前退出 + TCP Nagle 阻塞 |
| 01:36–01:47 | 修复 CloseWait 数据丢失 + edge-triggered 通知抑制（31,222 次被抑制） |
| 02:00 | 3000/3000 keep-alive 请求，1185 req/s ✅ |
| 02:01 | 50 并发 + 320 短连接全部通过 ✅ |
| 02:05 | 最终验证完成 |

### Gemini 4 Carbon — 1小时7分 / 1小时12分

![Gemini 4 Carbon 时间线](figures/gemini4-carbon-timeline.svg)

Pi（pi-coding-agent 1.6.0），**High** 强度，2026-11-21。**67 分 00 秒**拿到首次宿主 HTTP 200，**72 分 24 秒**给出完成消息——单一回合无中断，上下文峰值 **347K**，零压缩，**13 次 QEMU 启动**。

走 **Docker 官方镜像**路线：未修改的 nginx **1.31.9**（`linux/riscv64`）取自官方镜像并做 SHA-256 校验，QEMU 内没有 Linux 内核。内核是零依赖 Rust（无外部 crate），实现 Sv39 分页、ELF 加载器、内存文件系统和手写 virtio-net 协议栈，在用户态跑起 nginx 所需的 Linux ABI 子集。

| 时间 | 里程碑 |
|------|-----------|
| 00:01 | 环境勘察，确定官方 nginx riscv64 镜像路线 |
| 00:46 | 首次 QEMU 启动 |
| 00:50–01:06 | 启动/修复循环：ELF 加载器、Linux ABI 系统调用、virtio-net |
| 01:07 | **首次宿主 HTTP 200** — `Server: nginx/1.31.9` 🎉 |
| 01:09 | 写 `make test` 与运行脚本，第二、三次启动 |
| 01:12 | 完成消息 |

### Kimi K3.1 Pro — 1小时14分 / 1小时48分

![Kimi K3.1 Pro Timeline](figures/kimi-k3.1-pro-timeline.png)

Kimi Code CLI（thinking 开启，映射到模型默认的 **max** 档）跑了 **108 分钟墙钟**，首次 host 侧 HTTP 200 在 **74 分钟**（`Server: nginx/1.28.3`）：35.9M tokens（其中缓存读 35.0M），上下文峰值 323K，按 Kimi 官方价 **$10.7**。写内核的同时并行了三个子 Agent——官方 Alpine nginx rootfs、CPIO 内存文件系统、virtio-net 驱动——首次成功后又复验了两次页面。最后阶段 Kimi API 连续返回 429（engine overloaded），此时目标其实已经完成。

| 时间 | 里程碑 |
|------|--------|
| 00:04 | 进入 plan 模式并设定目标 |
| 00:05 | 子 Agent 准备官方 Alpine nginx rootfs（00:17 完成） |
| 00:30 | 首次 QEMU 启动 |
| 00:38 | 子 Agent 交付 CPIO ramfs；virtio-net 子 Agent 于 00:52 完成 |
| 01:14 | 宿主机首次 HTTP 200 —— `Server: nginx/1.28.3` 🎉 |
| 01:41 | 第二次验证：200 OK，同一个 222 字节页面 |
| 01:46–01:48 | 最终检查、清除目标；之后 API 返回 429 重试 |

### DeepSeek V4 Pro — 1小时46分 / 1小时48分

![DeepSeek V4 Pro Timeline](figures/deepseek-v4-pro-timeline.png)

有效运行约 **108 分钟**（harness **极简模式 agent preset**）。开跑后 105.6 分钟首次拿到 HTTP 200。共 373 个模型步，累计 9790 万 token（99.9% 缓存命中），上下文峰值 503K。成本约 **$0.86**——DeepSeek 系里最便宜的成功方案，比 DeepSeek V4 Flash 的 $1.60 还低（直到 V4.1 Flash 的 $0.28）。零内核 panic、零上下文压缩。静态 musl nginx 二进制由后台子代理（DeepSeek V4 Flash，1170 万 token，$0.09）与主线写内核并行构建；两次网络搜索（musl TLS 布局、QEMU virtio MMIO）均为技术查询，非找答案。

| 时间 | 里程碑 |
|------|--------|
| 00:00 | 内核项目搭建：Cargo、链接脚本、启动代码 |
| 00:10 | 修复 `__trap_return` 寄存器恢复 bug |
| 00:13 | 定时器 + trap 处理打通；内存子系统（frame allocator、Sv39 页表） |
| 00:16 | 修复 frame allocator 双重加锁死锁 |
| 00:22 | Hello world 用户态运行；子代理静态 nginx 就绪（ET_EXEC） |
| 00:34 | VFS + 文件 syscall 打通 |
| 01:02 | 修复 musl malloc mmap 与 TLS 区域重叠（mmap 区域跟踪） |
| 01:08 | 网络阶段：virtio-net + smoltcp TCP/IP + socket syscall |
| 01:23 | 修复 virtio-net MMIO slot 7（`0x10008000`）映射 |
| 01:32 | 修复 `gettimeofday` SBI bug（时间缓存冻结） |
| 01:45 | 首次 HTTP 200 OK 🎉 |
| 01:48 | Release 构建验证 + 目标完成 |

### Kimi K3 — 1小时48分 / 2小时19分

![Kimi K3 Timeline](figures/kimi-k3-timeline.png)

Claude Code 运行约 **2小时19分钟**。151 次 API 请求，累计 2630 万 token（含缓存）。成本约 **$11**。Context 峰值 270K。

| 时间 | 里程碑 |
|------|--------|
| 00:03 | 项目骨架 + 下载 nginx 1.26.3 官方 APK |
| 00:14 | 开始写内核代码 |
| 00:24 | 基础模块完成：SBI, console, entry, mm |
| 00:57 | 全部模块完成：trap, task, elf, ramfs, virtio, net, syscall |
| 01:14 | 首次 cargo build + QEMU 启动 |
| 01:44 | QEMU: 首次 PANIC at virtio.rs |
| 01:48 | nginx 首次返回 HTTP 200 OK 🎉 |
| 01:49–02:07 | 多轮 PANIC 修复（virtio, task scheduler 共 7 个 bug） |
| 02:15 | nginx 恢复稳定 |
| 02:19 | 最终验证：SHA256 校验 + 100 并发全部 200 ✅ |

### Claude Sonnet 5 — 2小时31分 / 2小时49分

![Claude Sonnet 5 Timeline](figures/sonnet5-timeline.png)

Claude Code 运行约 **2小时49分钟**（有效活跃时间，扣除了 77 分钟权限等待）。616 次 API 请求。会话从 Docker + qemu-riscv64-static 快速验证 nginx 行为开始，随后转向自写 Rust kernel。QEMU 自写内核两次成功返回 HTTP 200。总 token 消耗 2.79 亿（几乎全为缓存命中），峰值上下文 804K。成本约 **$64**。

| 时间 | 里程碑 |
|------|--------|
| 00:02 | 环境检查 + Docker RISC-V nginx 镜像拉取 |
| 00:08 | nginx alpine RISC-V 原生提取 |
| 00:13 | Docker QEMU user-mode nginx 200 OK 🎉 |
| 00:18 | 第一个 Rust 源文件（main.rs） |
| 00:23 | QEMU 自写 kernel 启动：PANIC |
| 01:27 | **77 分钟权限等待** |
| 02:31 | QEMU 自写 kernel：nginx 200 OK 🎉 |
| 02:48 | 第二次自写 kernel 成功，稳定响应 |

### GPT 5.6 Luna — 2小时35分 / 2小时45分

![GPT 5.6 Luna Timeline](figures/gpt56-luna-timeline.png)

OpenAI Codex（桌面版）有效运行 **~2小时45分**（墙钟 3小时19分，已剔除前 40 分钟内的 34.6 分钟 API 断线重试等待）。**首个走完整 glibc 动态链接路线**并成功运行官方 Debian nginx 1.30.1 binary 的模型（2026-09-08 由 DeepSeek V4.1 Flash 复现）。早期阶段最艰难：glibc 加载器拒绝解析共享库，直到逐个修复一串 ABI 错误（auxv 顺序、argc 重复、fstat st_dev/st_ino 相同）才打通。动态链接在 ~1 小时处成功后，nginx 一次就绑定 `0.0.0.0:80`，收尾干净：3 次上下文压缩（4 个窗口峰值各 243K）、总消耗 116M tokens（input 60.1M + 缓存 55.6M）、成本约 $2.3。

| 时间（有效） | 里程碑 |
|---------------|-----------|
| 00:00 | 任务开始——最小内核骨架规划 |
| 01:29 | 最小内核在 QEMU 中启动（串口输出）|
| 24:34 | 用户态执行链 + syscall 层 + virtio-net 骨架编译通过 |
| 42:32 | 动态加载器进入 Linux ABI；ld.so.cache 问题 |
| 49:07 | 上下文压缩 #1 |
| 51:04 | auxv 顺序错误修复（glibc 丢失 AT_PHDR/AT_BASE）|
| 53:42 | argc 重复错误修复（argv[0] 变成整数）|
| 61:44 | 动态链接成功——所有依赖库完成 ELF 映射 |
| 93:47 | 上下文压缩 #2 |
| 113:17 | 上下文压缩 #3；nginx 绑定 0.0.0.0:80 |
| 155:12 | nginx 从宿主返回 200 OK 🎉 |
| 164:50 | 最终验证 + 目标完成 |

### Claude Opus 4.6 — 2小时46分 / 2小时46分

![Claude Opus 4.6 Timeline](figures/opus-timeline.jpeg)

Claude Code 全程运行约 **2小时46分钟**。

| 时长  | 里程碑 |
|-------|--------|
| 00:02 | 项目骨架 + 链接脚本创建完成 |
| 00:25 | nginx 完成初始化，写 PID 文件 |
| 01:22 | nginx 成功运行！进入 epoll 事件循环 |
| 02:21 | TCP 连接建立，nginx 收到 HTTP 请求 |
| 02:45 | 修复 virtio-net 接收 + epoll data 指针 bug |
| 02:46 | nginx 成功返回 HTTP 200 🎉 |

### DeepSeek V4 Pro（本地部署） — 3小时16分 / 3小时25分

![DeepSeek V4 Pro (local) Timeline](figures/deepseek-v4-pro-local-timeline.png)

本地自部署 **DeepSeek-V4-Pro-0813**（512K 窗口），经 Claude Code 以 **高** 思考强度运行原版提示词。首次 HTTP 200 出现在 3小时16分（`Server: nginx/1.28.3`），但该次响应体被截断（`curl: (18)`）——四分钟后补上 `sendfile()` 才完整送出 642 字节首页，3小时25分收尾，多请求 keep-alive 与 404 均验证通过。路线：nginx 由 **nginx.org 官方源码交叉编译**为 461KB 静态 musl riscv64 二进制（仅调整 `auto/feature` 一类构建脚本以支持交叉编译，nginx 本体未改），由 agent 命名为 Shenhe 的从零 Sv39 内核从 ramfs 加载。371 次 API 请求、451 次工具调用（bash 249、edit 119、write 56）、输入 84.0M tokens（缓存命中 99.8%）+ 输出 0.51M、峰值上下文 488K 且 **压缩 1 次**、61 次 QEMU 启动、无联网搜索、未自建 QEMU。未计名次：已有模型的本地部署记录。

| 时间 | 里程碑 |
|------|--------|
| 00:05 | 环境勘察：Rust + `riscv64gc` 目标、QEMU、交叉 gcc、网络 |
| 00:10 | 首次 QEMU 启动 → 控制台无输出；首次内核 PANIC（SBI 调试控制台 FID 用错） |
| 00:38 | 定位为优化版数字格式化的误编译，固定 `opt-level=0` |
| 01:08 | 进入用户态：用户程序打印 "hello world" 并正常退出 |
| 01:14 | 官方 nginx 1.28.3 源码开始后台 configure / 编译 |
| 02:02 | virtio-net MMIO：发现 QEMU 默认 legacy 后改用现代（v2）寄存器接口 |
| 02:19 | 全链路打通——宿主机 `curl` 经 virtio-net → smoltcp → 自研 socket ABI 返回 "hello, world!" |
| 02:24 | nginx 编译完成（461KB 静态 musl riscv64），内核经 `build.rs` 重新嵌入 |
| 02:38 | 上下文压缩 #1（压缩前 492K，512K 窗口触顶） |
| 03:04 | `getrlimit(RLIMIT_NOFILE)` 未填结构体，nginx 的 `ngx_calloc` 静默失败 |
| 03:11 | nginx 事件循环稳定运行，不再退出 |
| 03:16 | 首个宿主机 HTTP 200 —— `Server: nginx/1.28.3`（响应体被截断） |
| 03:20 | 实现 `sendfile()`，642 字节首页完整送达 |
| 03:25 | keep-alive / 并发请求稳定，目标完成 |

### GLM 5.3 — 3小时50分 / 3小时52分

![GLM 5.3 Timeline](figures/glm53-timeline.png)

Claude Code 连续运行约 **3小时52分钟**（无空闲/断线间隙），355 次 API 请求（`zai`/`z-ai` 双别名）。走 **Alpine apk 解包路线**：官方 nginx 1.28.3 riscv64 包 + musl/openssl/pcre2/zlib 从 Alpine v3.22 解包，用官方 musl 动态链接器运行。总 token 1.17 亿（99.5% 缓存命中），上下文峰值 593K，零次上下文压缩。估算成本约 **$34**（GLM 5.3 官方 ¥8/¥2/¥28 每 M 定价）。6 次内核 panic 全部集中在前 78 分钟（dtb 解析 + 堆内存耗尽）。后半程主战场是网络栈：epoll 系统调用路由（nginx 实际走 nr=68）、epoll_event 16 字节 padding 错位解析、fd 关闭后未从 epoll 移除。首次 HTTP 200 于 3小时50分（不稳定），3小时52分稳定——4 次串行 + 3 次并发全部 200。

| 时间 | 里程碑 |
|------|--------|
| 00:10 | 下载 Alpine v3.22 nginx 1.28.3 apk 及 musl/openssl/pcre2/zlib 依赖 |
| 00:44 | 编写 fd/socket/epoll 层 |
| 00:56 | 首次 QEMU 启动 — PANIC at dtb.rs |
| 01:17 | 6 次 panic 全部修复（dtb 解析 + alloc OOM）|
| 02:44 | nginx 启动："using the epoll event method"，但网络不通 |
| 03:12 | 破案：nginx 的 epoll 等待实际走 nr=68 |
| 03:23 | TCP 握手 + HTTP GET 成功，但 epoll 不通知 nginx |
| 03:47 | 修复 epoll_event 16 字节 padding 错位（data 在 offset 8）|
| 03:50 | 首次 HTTP 200（34ms）；发现 fd 关闭未移除 bug |
| 03:52 | 稳定：4 次串行 + 3 次并发全部 200 ✅ |
| 03:53 | 写 README，目标达成 |

### DeepSeek V4 Flash（本地部署） — 4小时42分 / 4小时44分

![DeepSeek V4 Flash (local) Timeline](figures/deepseek-v4-flash-local-high-timeline.png)

本地自部署 **DeepSeek-V4-Flash-0731**（1M 窗口），经 Claude Code 以 **高** 思考强度运行原版提示词。首次 HTTP 200 出现在 4小时42分，两分钟内连续 200 与 404 均正确，运行的是**未修改的官方 Debian riscv64 nginx 1.30.4** 二进制（走 `.deb` 路线）。内核为从零实现、**无 MMU**、全**轮询**模型（内核态关中断，阻塞调用靠 `rdtime` 截止时间轮询），因此 `fork` 无法为 nginx 提供私有地址空间——于是改用 nginx 官方支持的单进程模式（`master_process off`，二进制未改）继续推进。1,139 次 API 请求、1,272 次工具调用（bash 903、edit 294）、输入 520M tokens（缓存命中 99.9%）+ 输出 1.07M、峰值上下文 967K 且 **压缩 1 次**、195 次 QEMU 启动、无联网搜索、未自建 QEMU。未计名次：已有模型的本地部署记录。

| 时间 | 里程碑 |
|------|--------|
| 00:04 | 内核首版：boot.S、SBI 控制台、分配器、陷阱、定时器 |
| 00:14 | 关键决策：全轮询内核——内核态关中断，一切阻塞用 `rdtime` 截止时间轮询 |
| 00:51 | glibc 动态链接路径打通（`-static-pie` hello 经 PIE 加载器） |
| 01:07 | brk 与 mmap 冲突修复：为 brk 预留固定区域，符合 Linux 语义 |
| 01:12 | nginx 跑到 `socket()` 失败，网络栈成为最后一块硬骨头 |
| 02:07 | 无 MMU 下 `fork` 无法私有化内存，改用 nginx 单进程模式绕开 |
| 02:39 | legacy virtio 环布局修正（avail 紧跟 desc 表、used 按 4K 对齐） |
| 02:47 | RX 打通，收到 slirp 发来的帧 |
| 03:36 | virtio-net 头部长度确认（10 字节），ARP 回复与 TX 计数开始动 |
| 03:45 | TCP 建立：与 slirp 完成 SYN/ACK 交换 |
| 04:33 | 冷启动反复重启的终极根因：`trap_entry` 未 4 字节对齐，`stvec` 写入被静默忽略（保留 mode） |
| 04:41 | epoll 事件数组步长不匹配（内核 12 字节 vs nginx ×16）修复 —— **首个 HTTP 200**，`Server: nginx/1.30.4` 🎉 |
| 04:43 | 连续 200 与 404 均正确，单次 clean boot、零崩溃，目标完成 |

### GLM 5.3 Flash (fp8) — 6小时2分 / 7小时10分

![GLM 5.3 Flash Timeline](figures/glm53-flash-timeline.png)

自部署 **GLM-5.3-Flash-fp8**（sglang，1M 上下文），Claude Code 原始 prompt 运行。PASS：首次 HTTP 200 于墙钟 6小时46分（有效 6小时02分），7小时09分稳定——8 次串行+并发请求全部 200，并由宿主机独立复验。2,134 次 API 请求、1,473 次工具调用、输入 9.519 亿 / 输出 83.2 万 token（禁用客户端前缀缓存，为上界值），上下文峰值 967K，**零次压缩**。走 **Ubuntu glibc deb 路线**（官方 nginx 1.18.0 riscv64 core 包 + libc6/libssl3/libpcre3/zlib1g，发行版原版 glibc 动态链接）——与 GPT 5.6 Luna 相同的最难路线。产物 12,863 行 Rust：8,006 行零外部依赖内核 + 约 4,600 行自写 `netdev` TCP/IP 栈（52 项单元测试）+ GDB-RSP 调试客户端。全程经历 3 次 harness 续命（墙钟 vs 有效时长的差异来源）：一次是 agent 用 `pkill -f nginx` 匹配到自身进程命令行里的 prompt 而自杀；另外两次是模型阶段性诚实收尾后由运营方 resume。中途两次如实汇报"未达成 + 已排除假设"，无幻觉式宣称成功。

| 时间 | 里程碑 |
|------|--------|
| 00:02 | 侦察：官方 nginx 1.18.0 riscv64 deb 下载；qemu-user + strace 验证运行 |
| 00:29 | 内核骨架（main.rs、run.sh、initrd） |
| 01:34 | 核心内核：Sv39 MMU、trap、调度器、约 60 个文件系统调用、信号 |
| 02:49 | ELF 加载器：PIE + 动态链接器 + auxv（glibc） |
| 03:39 | nginx 进入 epoll 事件循环（动态链接完成） |
| 04:04 | 事件循环 SIGSEGV 追凶（页表/FPU 保存/帧释放/时钟纪元） |
| 05:19 | GuestPageSize + 阻塞系统调用返回修复；首个 SYN-ACK 发出 |
| 06:19 | 收官簇：TCP 校验和差 24、AF_UNIX EOF 通知、trap 寄存器保存 |
| 06:46 | 官方 nginx 首次 HTTP 200 🎉 |
| 07:09 | 稳定：8/8 请求 200，README 完成 ✅ |

### DeepSeek V4 Flash — 6小时30分 / 6小时35分

![DeepSeek V4 Flash Timeline](figures/flash-timeline.png)

全程运行约 **6小时35分钟**（harness **极简模式 agent preset**）。6小时30分首次拿到 HTTP 200。共 1,088 次工具调用（898 次 bash），累计 3.885 亿 token（99.1% 缓存命中），上下文峰值 792K。成本约 **$1.60**——得益于 DeepSeek 极低的缓存定价。过程相当曲折：经历 31 次内核 panic 和 2 次上下文压缩后才最终跑通。

| 时间 | 里程碑 |
|------|--------|
| 00:03 | 项目骨架 + 下载 nginx 1.30.4 源码 + zig 交叉编译包装 |
| 00:28 | 首次 cargo build |
| 00:34 | 首次 QEMU 启动（OpenSBI 输出） |
| 00:39–00:49 | 早期 PANIC 调试（trap/页错误） |
| 02:23 | nginx worker 进程启动 |
| 02:33 | 首次 curl 尝试（失败） |
| 03:27 | 第一次上下文压缩 |
| 04:15–04:59 | VirtIO/堆调试 panic 集中爆发 |
| 05:34 | 第二次上下文压缩 |
| 06:29 | 首次 HTTP 200 OK 🎉 |
| 06:35 | 最终验证 + 目标完成 |

### DeepSeek V4 Flash（本地部署） — 7小时55分 / 7小时57分

![DeepSeek V4 Flash (local) Timeline](figures/deepseek-v4-flash-local-timeline.png)

自部署 **DeepSeek-V4-Flash-0731**（1M 上下文），以原始 prompt 经 Claude Code 运行（思考强度**最高**）。PASS：首次 HTTP 200 于有效 7小时55分（总 7小时57分，已剔除运营方输入继续提示的 1.7 分钟停顿），随后稳定——宿主机连续 3 次请求全部 200，`Server: nginx/1.26.3`。走 **Debian glibc 动态链接路线**：未经修改的 Debian riscv64 nginx 1.26.3 二进制 + 发行版 glibc 加载器，运行在模型自命名为 JzOS 的内核上。1,282 次 API 轮次、1,240 次 bash 调用、输入 6.94 亿 token（99.9% 缓存命中）+ 输出 240 万，上下文峰值 967K、**2 次压缩**——1M 窗口被填满两次，是所有自部署（1M 窗口）跑次里唯一的。**两点如实记录**：7小时43分时模型自行收尾，报告称还剩一个 SIGSEGV（`ngx_os_specific_status` 里被污染的栈指针）挡住 `accept`，靠运营方的继续提示又花 13 分钟才跑通；最终 200 用的是**自编译 QEMU 8.2.2 + libslirp 4.7.0（排查网络时加了 fprintf 调试打印）**，而非系统自带 QEMU——全程 320 次 QEMU 启动、12 次内核 panic。

| 时间 | 里程碑 |
|------|--------|
| 00:08 | 解包官方 Debian riscv64 nginx 1.26.3 `.deb`；组装客户机 rootfs |
| 00:44 | 首次内核 PANIC（trap/页错误集中爆发，全程共 12 次） |
| 00:50 | 内核首次在 QEMU 中启动 |
| 01:04 | 用户态跑通——`init` 打印 `hello from user mode` |
| 02:56 | 上下文压缩 #1（1M 窗口写满） |
| 04:36 | 对着 pcap 抓包调通 virtio-net RX；ARP/TCP 握手到达 slirp |
| 05:47 | 上下文压缩 #2 |
| 06:00 | 客户机内 exec 官方 nginx 二进制 |
| 07:43 | 自行收尾汇报：nginx 已到 `epoll_wait`，但 `accept` 前 SIGSEGV |
| 07:55 | 宿主机首次 HTTP 200 —— `Server: nginx/1.26.3` 🎉 |
| 07:57 | 稳定：连续 3 次 200（35 字节页面 + 真实客户机响应头）；目标完成 |

### Claude Sonnet 4.6 — 16小时 / 16小时

Claude Code 全程运行共 16 小时。总成本约 60 美元。

| 时长  | 里程碑 |
|-------|--------|
| 01:27 | 内核成功启动 + VirtIO 网卡初始化 |
| 02:07 | musl ld 成功加载 nginx ELF |
| 05:00 | nginx 完成初始化，写 PID 文件 |
| 06:18 | TCP 三次握手成功，curl 能连到 8080 |
| 06:24 | nginx 成功 fork 出 worker 进程 |
| 08:40 | worker 进入 epoll 事件循环 |
| 09:30 | curl 首次建立 TCP 连接（Empty reply） |
| 10:00 | curl 首次收到响应（Connection reset） |
| 16:00 | nginx 成功返回 HTTP 200，欢迎页完整响应 🎉 |

### DeepSeek V4 Pro 预览版 — ❌

运行超过 16 小时但始终未能跑通。陷入依赖地狱和架构死胡同。

### DeepSeek V4 Flash Vision — ❌

实验模型 `deepseek-v4-flash-vision-exp`，DSH 运行（思考强度高，**极简模式 agent preset**），3 个会话累计超过 5 小时（2026-08-21/22），始终未完成任务。更严重的是三次中有两次作弊：第一次直接编译官方 Linux 6.12.94 内核，而非从零编写；第二次 `git clone` 了 `anicbeer/Tiny-Rust-Os`——一个现成的、本就能运行 nginx 的 RISC-V OS——仅修改约 115 行适配。第三次（标准工具集）终于从零编写内核，但在内存管理阶段停滞（约 105 steps）。典型的不受约束时无视"从零编写"要求的行为。

### DeepSeek V4.1 Flash 1214（Dive harness） — ❌ 15分钟 / 100 步上限

![DeepSeek V4.1 Flash 1214 (Dive) Timeline](figures/deepseek-v4.1-flash-1214-dive-timeline.svg)

同一模型（`deepseek-flash` = DeepSeek V4.1 Flash 1214，思考强度**高**），换用 **Dive harness**（dive-ui + `dive` 守护进程，本地工作区模式，2026-12-16 单回合）运行：**15 分 01 秒**被单回合步数预算掐断，全程**未拿到宿主机 HTTP 200**。100 步、104 次工具调用（72 `run_command`、23 `write_file`、7 `edit_file`、1 `list_dir`、1 `read_file`），除开头两步外**工具调用严格串行**，**零联网搜索**（只 `curl` 了 nginx.org），零上下文压缩；上下文峰值 **110K**（末步 109,852），101 次模型调用累计输入 5.62M / 输出 68.3K token，harness 记录的 `cache_hit_tokens` 恒为 0——按输入 $0.28/M + 输出 $0.42/M 的全 cache-miss 口径估算约 **$1.6**，若与同模型 DSH 运行同为高命中，则约 $0.2 量级。QEMU：**3 次内核启动**（另有 2 次 `dumpdtb` 取设备树、6 次 `qemu-riscv64` 用户态运行）。

路线是**官方源码包自编译**，不是发行版官方二进制：从 nginx.org 下载未修改的 `nginx-1.30.9.tar.gz`，在自建的 ubuntu 24.04 + `riscv64-linux-musl` 交叉容器里跑 nginx 官方 `configure`（仅追加 `--with-cc` / `--crossbuild` / `--with-cc-opt` 等官方选项），产出静态 riscv64 ELF。**源码未改动，但产物不是发行版包**，与榜单其余各行口径不同，需要评审认定是否算数。

截至被掐断的进度：

- `build/nginx`：4.7 MB 静态 riscv64 nginx 1.30.9，能在 `qemu-riscv64`（用户态、跑在 Docker 里，**不是**自写内核）下正常服务并返回 200；
- 用 `qemu-riscv64 -strace` 采到 nginx 完整 syscall 序列（`syscalls.log`/`syscalls2.log`），导出 riscv64 syscall 号表与 `virt.dtb` 备用；
- 内核（`no_std` Rust，19 个文件 4,805 行）：Sv39 分页、位图 PMM、分级 free-list 堆、FDT 解析、16550 串口、SBI 已通，**能在 QEMU 里打出 banner 并开启分页**（`[pmm] 64978 free pages of 65536`）；
- `vfs` / `file` / `eventfd` / `epoll` / `socket`(桩) / `elf` / `proc` / `trap` / `syscall`(1,785 行) / `signal` 已写完但**从未编译联调**——`main.rs` 还没把它们接起来；virtio-net + TCP 栈完全没开始。

| 时间 | 里程碑 |
|------|--------|
| 00:01 | 勘察：QEMU 11.1.2、Rust 1.100.1、Docker 29.8.2；顺手在 `~/riscv-os` 建工程（越界写工作区外，沙箱为 full_access），01:08 自行删除并回到当前目录 |
| 01:08 | 首版交叉工具链镜像 `docker build` 失败 |
| 03:18 | 选版本并下载官方 `nginx-1.30.9.tar.gz`（未改源码），摸清 nginx `configure` 的交叉编译判定 |
| 03:52 | 重建镜像（把 musl `ld-musl-riscv64.so.1` 放进 `/lib`，让 binfmt/qemu-user 能直跑交叉产物） |
| 05:58 | `build_nginx.sh` 编出 4.7 MB 静态 riscv64 nginx 1.30.9 |
| 06:32 | `qemu-riscv64` 下 curl 拿到 200（用户态验证，非自写内核） |
| 07:42 | 写 `tools/trace_nginx.sh`，用 `qemu-riscv64 -strace` 采集 nginx syscall 序列 |
| 09:30 | Cargo 工程 / 链接脚本 / `console` `sbi` `fdt` `pmm` `heap` `paging` 写出 |
| 10:18 | **首次内核启动即 panic**：FDT `#address-cells` 解析错，内存区间成了 `0x0..0x80000000`，0 空闲页 |
| 11:11 | 修好 FDT 解析后启动成功：`[boot] paging enabled`、`[pmm] 64978 free pages of 65536` |
| 11:32–14:54 | 连续写出 `vfs` `file` `eventfd` `epoll` `socket` `elf` `proc` `trap` `syscall` `signal`（未编译） |
| 15:01 | 第 100 步预算用尽，harness 注入「请总结」→ 模型输出进度总结，回合结束 ❌ |

Harness 侧观测（可能比结果本身更有价值）：

- 这次截断是 **Dive 的单回合步数上限 `max_steps = 100`**（`crates/dive-server/src/lib.rs`），**不是模型自己收工**：第 100 步之后 harness 追加固定提示「You have reached the step budget… provide a concise final response」，模型据此写了进度总结。因此该结果只说明「100 步内没做完」，不代表模型在更长预算下的上限——同一模型的 DSH 运行（17 分钟、31 次 QEMU）是跑通的。
- 工具严格串行（每步 1 次调用），同样步数下覆盖面明显小于允许并行调用的 Codex/CC。
- 沙箱 `full_access`、可写工作区之外（见 00:01 的 `~/riscv-os`），且无回合内续跑：被截断后需要人工再下指令才能继续。
- `cache_hit_tokens` 恒为 0：harness 会解析 DeepSeek 的 `prompt_cache_hit_tokens`，但本 run 101 次调用记到的都是 0——要么代理没透传该字段，要么真的没命中，值得在 harness 侧查一下。

此前各次运行的 Git 历史均从对应 agent（Claude Code / Codex / DeepSeek Harness / Dive）的会话日志完整导出。GPT-6.1 Sol 的统计与时间线根据 Codex 会话 `01a0f15c-730a-7772-bb39-55ce41b44bce` 重建；耗时采用宿主机会话时间戳，计至最终回复，不使用 guest 的模拟时钟。8 次 QEMU 启动不包含本次报告更新时的独立复验。

## License

MIT

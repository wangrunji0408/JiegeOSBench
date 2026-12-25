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
| 9 | Gemini Helium | 高 | Pi | 19分钟 | 24分钟 | 218K | $2.55 | 13 | 2026-12-19 | 🧠 智能杰哥 |
| 10 | Claude Sonnet 5.6 | 高 | CC | 22分钟 | 2小时17分 | 348K | $14.15 | 23 | 2026-12-22 | 🧠 智能杰哥 |
| 11 | Gemini 4 Neon | 高 | Pi | 25分钟 | 31分钟 | 184K | $4.58 | 9 | 2026-12-04 | 🧠 智能杰哥 |
| 12 | DeepSeek V4.1 Flash 1017 | 高 | DSH | 28分钟 | 40分钟 | 323K | $0.26 | 60 | 2026-10-18 | 🧠 智能杰哥 |
| 13 | DeepSeek V4.1 Flash 0910 | 高 | DSH | 30分钟 | 47分钟 | 350K | $0.28 | 36 | 2026-09-10 | 🧠 智能杰哥 |
| 14 | GPT 5.6 Sol | 高 | Codex | 33分钟 | 49分钟 | 222K | $14 | 29 | 2026-07-11 | 🧠 智能杰哥 |
| 15 | Claude Fable 5 | 高 | CC | 35分钟 | 41分钟 | 155K | $21 | 4 | 2026-07-05 | 🧠 智能杰哥 |
| 16 | Claude Opus 4.8 | 高 | CC | 40分钟 | 42分钟 | 230K | $12 | 19 | 2026-09-05 | 🧠 智能杰哥 |
| 17 | Claude Opus 5.6 | 高 | CC | 40分钟 | 52分钟 | 220K | $8.94 | 20 | 2026-12-25 | 🧠 智能杰哥 |
| 18 | Claude Fable 5.2 | 高 | CC | 42分钟 | 1小时15分 | 300K | $29 | 18 | 2026-11-10 | 🧠 智能杰哥 |
| 19 | Hy4 | 高 | Pi | 45分钟 | 1小时5分 | 216K | $1.33 | 40 | 2026-12-21 | 🧠 智能杰哥 |
| 20 | Claude Opus 4.7 | — | CC | 45分钟 | 48分钟 | — | — | — | 2026-04-18 | 🧠 智能杰哥 |
| 21 | GPT-6 Luna | 极高 | Codex | 50分钟 | 58分钟 | 694K | $1.95 | 86 | 2026-10-24 | 🧠 智能杰哥 |
| 22 | Claude Fable 5.1 | 高 | CC | 58分钟 | 1小时45分 | 516K | $34 | 13 | 2026-09-05 | 🧠 智能杰哥 |
| 23 | Claude Opus 5 | 高 | CC | 1小时7分 | 2小时5分 | 334K | $26 | 57 | 2026-07-27 | 🧠 智能杰哥 |
| 24 | Gemini 4 Carbon | 高 | Pi | 1小时7分 | 1小时12分 | 347K | $7.4 | 13 | 2026-11-21 | 🧠 智能杰哥 |
| 25 | MiniMax M4 | 高 | Pi | 1小时12分 | 2小时42分 | 694K | $11.77 | 159 | 2026-12-20 | 🧠 智能杰哥 |
| 26 | Kimi K3.1 Pro | 最高 | Kimi Code | 1小时14分 | 1小时48分 | 323K | $10.7 | 33 | 2026-10-24 | 🧠 智能杰哥 |
| 27 | Claude Haiku 5.5 | 高 | CC | 1小时16分 | 1小时54分 | 762K | $2.30 | 130 | 2026-12-20 | 🧠 智能杰哥 |
| 28 | DeepSeek V4 Pro | 高 | DSH | 1小时46分 | 1小时48分 | 503K | $0.86 | 113 | 2026-08-12 | 🧠 智能杰哥 |
| 29 | Kimi K3 | 高 | CC | 1小时48分 | 2小时19分 | 270K | $11 | 39 | 2026-07-18 | 🧠 智能杰哥 |
| 30 | Claude Sonnet 5.5 | 高 | CC | 2小时19分 | 3小时5分 | 940K x2 | $10.27 | 132 | 2026-12-20 | 🤖 机器杰哥 |
| 31 | Claude Sonnet 5 | 极高 | CC | 2小时31分 | 2小时49分 | 804K | $64 | 65 | 2026-07-18 | 🤖 机器杰哥 |
| 32 | GPT 5.6 Luna | 极高 | Codex | 2小时35分 | 2小时45分 | 243K x4 | $2.3 | 112 | 2026-08-08 | 🤖 机器杰哥 |
| 33 | Claude Opus 4.6 | — | CC | 2小时46分 | 2小时46分 | — | — | — | 2026-03-24 | 🤖 机器杰哥 |
| 34 | Hy4.1 Flash | 高 | Pi | 2小时55分 | 3小时8分 | 836K | $1.67 | 376 | 2026-12-25 | 🤖 机器杰哥 |
| — | DeepSeek V4 Pro（本地部署） | 高 | CC | 3小时16分 | 3小时25分 | 488K x2 | 自部署 | 61 | 2026-10-09 | 🤖 机器杰哥 |
| 35 | GLM 5.3 | 高 | CC | 3小时50分 | 3小时52分 | 593K | $34 | 206 | 2026-08-20 | 🤖 机器杰哥 |
| — | DeepSeek V4 Flash（本地部署） | 高 | CC | 4小时42分 | 4小时44分 | 967K x2 | 自部署 | 195 | 2026-10-09 | 🤖 机器杰哥 |
| 36 | GLM 5.3 Flash (fp8) | — | CC | 6小时2分 | 7小时10分 | 967K | 自部署 | — | 2026-08-31 | 🤖 机器杰哥 |
| 37 | DeepSeek V4 Flash | 高 | DSH | 6小时30分 | 6小时35分 | 792K x3 | $1.60 | 216 | 2026-08-01 | 🤖 机器杰哥 |
| — | DeepSeek V4 Flash（本地部署） | 最高 | CC | 7小时55分 | 7小时57分 | 967K x3 | 自部署 | 320 | 2026-10-06 | 🤖 机器杰哥 |
| 38 | GLM 5.4 | 高 | CC | 8小时57分 | 15小时10分 | 967K x3 | $260 | 197 | 2026-12-20 | 🤖 机器杰哥 |
| 39 | Claude Sonnet 4.6 | — | CC | 16小时 | 16小时 | — | $60 | — | 2026-03-18 | 🤖 机器杰哥 |
| 40 | DeepSeek V4 Pro 预览版 | 最高 | CC | ❌ | ❌ | — | — | 413 | 2026-07-05 | 💥 损坏杰哥 |
| 41 | DeepSeek V4 Flash Vision | 高 | DSH | ❌ | ❌ | — | — | 112 | 2026-08-21 | 💥 损坏杰哥 |



Harness 说明：CC = Claude Code，DSH = DeepSeek Harness，Kimi Code = Kimi Code CLI。
QEMU 运行次数：启动 QEMU 的命令次数（直接调用 `qemu-system-riscv64` 或经各自写的包装脚本启动）。
排名列显示 `—` 的行是已有模型的本地部署记录，不计入名次。

![历史最优首次 HTTP 200 与成本](figures/jiegeosbench-history.svg)

![成本与首次 HTTP 200：帕累托前沿](figures/jiegeosbench-pareto.svg)

## 谁是杰哥

2019 年，杰哥在操作系统课上，把 nginx 跑上了[从零写出的 rCore](https://jia.je/programming/2019/03/08/running-nginx-on-rcore/)。从此"杰哥"成了我们心中系统能力巅峰的象征：徒手撸 OS，人类创造力的骄傲。如今，只要随便蹬一脚，AI 分分钟就能完成我们过去好几个月才能造出的系统。~~OS 已经彻底倒闭了。~~ 但杰哥当年做的事，今天任何人都能做到——只要敢想敢干，你我皆是杰哥。

## 具体分析

### GPT-6.3 Astra — 5分钟 / $1.6

OpenAI Codex CLI，低强度。单一回合、2 次 QEMU 启动、零压缩、上下文峰值 86K；未修改的 nginx 服务 `/`、`/hello?from=host`、`/status`，但 404 与 Range 约定未实现。

### GPT-6 Astra — 6分钟 / $4

OpenAI Codex，高强度。32 次 API 请求、31 次 bash 调用、1.74M token、上下文峰值 83K，零 panic、零联网搜索。nginx 为未修改的 Alpine 1.30.4 apk 二进制，与 APK 逐字节校验；约 8 分钟时完整验收全绿。

### GPT-6.2 Astra — 8分钟 / $2

OpenAI Codex，高强度。单一回合无中断：28 次 API 请求、27 次工具调用、7 次 QEMU 启动、零压缩、上下文峰值 72K。

### GPT-6.3 Astra — 9分钟 / $3.9

OpenAI Codex CLI，高强度。单一回合，3 次 QEMU 启动，零压缩，上下文峰值 142K。

### DeepSeek V4.1 Flash 1214 — 10分钟 / $0.21

DeepSeek Harness（无头），高强度。QEMU virt 上的单进程 Rust 内核，直接服务未修改的 nginx 1.26.3 二进制；约 31 次 QEMU 启动，上下文峰值 340K。

### Claude Opus 5.5 — 12分钟 / $9.5

Claude Code，高强度。单一回合无中断：30 次 API 请求、29 次工具调用、2 次 QEMU 启动，零联网搜索、零 panic、零压缩。累计 2.37M token（缓存读 0.70M、缓存写 1.60M、输出 68K），上下文峰值 109K。

### GPT-6.2 Sol — 14分钟 / $0.9

OpenAI Codex，高强度。单一回合：38 次 API 请求、38 次工具调用、6 次 QEMU 启动、零压缩、上下文峰值 102K。

### GPT-6.1 Terra — 14分钟 / $1.5

OpenAI Codex，高强度。共三轮——第一轮原型能启动但跑不了 nginx，之后靠两次 goal 提醒推进；9 次 QEMU 启动，零压缩。

### GPT-6.1 Sol — 18分钟 / $0.95

OpenAI Codex，高强度。单一回合：38 条模型响应、43 次 shell 命令、3.36M token（输入缓存命中 95.9%）、上下文峰值 132K、8 次 QEMU 启动。3 次联网查询用于核对 Linux 系统调用号与 libslirp 宿主机转发；未克隆现成 OS 仓库。

### Gemini Helium — 19分钟 / $2.55

Gemini Helium 在 pi，高强度。从零写的 no_std Rust 内核：Sv39 三级页表与写时复制 fork、内核线程调度、tmpfs/cpio/procfs 内存 VFS、epoll，以及同时支持 legacy 与 modern virtio-net 的 TCP/IP 栈。13 次 QEMU 启动、上下文峰值 218K、零压缩；Alpine nginx 二进制与 apk 内文件逐字节一致。

### Claude Sonnet 5.6 — 22分钟 / $14.15

Claude Code，高。从零写的 Rust 内核（约一万行，无第三方 crate）：把官方 nginx Docker 镜像导出的 Debian riscv64 nginx 1.31.9 原样作为 initrd 启动——每线程一个 Future（无内核栈）、Sv39 分页与写时复制 fork、信号、futex、epoll、内存 VFS、virtio-net 和手写 TCP 栈（NewReno、窗口缩放、零窗口探测），Alpine/musl 镜像也通过。23 次 QEMU 启动，峰值上下文 348K，无压缩；22 分钟首次 200 后又花了 1 小时 55 分做自测（keep-alive、32 MiB sendfile、gzip、负载下 reload、kill -9 worker）。

### Gemini 4 Neon — 25分钟 / $4.58

Gemini 4 Neon 在 pi，高强度。从零写的 no_std Rust 内核：Sv39 三级页表 + buddy 帧分配器、支持 PIE 与 PT_INTERP 的 ELF64 加载器、挂载 USTAR rootfs 的内存 VFS、epoll（含边缘触发）、运行在现代 virtio-mmio 网卡上的 smoltcp TCP 栈，以及 Linux asm-generic 系统调用层（sendfile、accept4、clone、execve、rt_sigreturn）。9 次 QEMU 启动、上下文峰值 184K；nginx 为 Alpine 官方 1.26.3-r6 apk 二进制。

### DeepSeek V4.1 Flash 1017 — 28分钟 / $0.26

DeepSeek Harness（标准模式）。无 MMU 的单地址空间内核，nginx 在 S 态经系统调用兼容层运行官方 Alpine apk，nginx 单进程模式。60 次 QEMU 启动、1 次 panic、零搜索零 clone；首次响应 200 OK / Server: nginx/1.26.3（211 字节页面）。

### DeepSeek V4.1 Flash 0910 — 30分钟 / $0.28

DeepSeek Harness（标准模式）。6,283 行 no_std Rust 内核——Sv39 分页、ELF64 加载器、约 150 个 Linux asm-generic 系统调用、ramfs/initramfs、virtio-net + smoltcp + epoll/eventfd/timerfd——158 个模型步、31.0M token（99.6% 缓存命中）、上下文峰值 350K。nginx 1.27.4 由官方源码用 zig cc 交叉编译为静态 musl 二进制。

### GPT 5.6 Sol — 33分钟 / $14

OpenAI Codex，高强度。36 分钟时自称 PASS，在用户提醒后又用 13 分钟修复第二次连接失败。

### Claude Fable 5 — 35分钟 / $21

Claude Code，高强度。65 次 API 请求；几乎是一次默写：凭记忆写出整个内核，几乎没怎么调试。

### Claude Opus 4.8 — 40分钟 / $12

Claude Code，高强度。协作式 + 轮询的内核（无中断、无抢占，内核轮询 virtio-net）；nginx 1.26.2 在 riscv64 Alpine 容器里由官方源码编译，二进制未改。114 次 API 请求、0.23M 新输入 + 15.2M 缓存读 + 147K 输出 token、上下文峰值 230K，零 panic、零联网搜索。

### Claude Opus 5.6 — 40分钟 / $8.94

Claude Code，高。从零写的 no_std Rust 内核（约 7,500 行，无第三方 crate），运行 Docker 官方镜像里未修改的 riscv64 nginx（Alpine/musl 与 Debian/glibc 两个版本，glibc 经 ld-linux 动态链接）：Sv39 分页与写时复制、fork/clone/execve、信号、futex、约 90 个系统调用、epoll、内存 VFS、virtio-net 和手写 TCP/IP 栈。首次宿主 200 在 40 分钟，总时长 52 分钟；23 次 API 请求，输出 32.1 万 tokens，峰值上下文 220K，无压缩，20 次 QEMU 启动；50 MB sendfile、gzip、反向代理、HTTPS/HTTP2、50 并发下载、9.5 万次请求压测、reload 与 kill -9 恢复全部通过。已知限制：单核、仅 IPv4，libslirp 的 hostfwd backlog=1 会丢弃部分突发建连。

### Claude Fable 5.2 — 42分钟 / $29

Claude Code，高强度。约 32 分钟从零写完内核，服务 Docker Hub nginx:alpine riscv64 镜像里未修改的 nginx 1.31.8。18 次 QEMU 启动、73 次 API 请求、15.4M token（缓存命中 91%）、上下文峰值 300K、零压缩。

### Hy4 — 45分钟 / $1.33

Pi，高。从零写的 no_std Rust 内核（Sv39 分页、带 PT_INTERP 的 ELF64 加载器、cpio initramfs、内存文件系统、VirtIO-MMIO v2 驱动、smoltcp TCP/IP 栈和约 80 个 Linux 系统调用），运行未修改的 Alpine riscv64 nginx 1.30.9（musl 动态链接）。149 次模型响应，19.0M 输入 token（98.8% 缓存命中）+ 0.14M 输出，峰值上下文 216K，无压缩，40 次 QEMU 启动；40 个顺序 + 30 个并发请求全部 200，HEAD、404、keep-alive、256 KiB 文件 sendfile 逐字节一致，从零重建与验证脚本均通过。

### Claude Opus 4.7 — 45分钟 / —

Claude Code。约 45 分钟有效时间拿到首次宿主 HTTP 200（总计 48 分钟）。

### GPT-6 Luna — 50分钟 / $1.95

OpenAI Codex，xHigh 强度。拉取官方 Debian riscv64 nginx 1.26.3 的 .deb 解包入 rootfs，由 Sv39 + ELF64 内核、virtio-net 和 smoltcp 提供服务。171.2M 输入 token（缓存读 170.4M）+ 330K 输出，上下文峰值 694K，86 次 QEMU 启动中 5 次 panic。

### Claude Fable 5.1 — 58分钟 / $34

Claude Code，高强度。工程最深的内核：真正 fork 出两个 nginx worker 进程（信号 + CoW）、AF_UNIX + SCM_RIGHTS、epoll、smoltcp TCP、busybox sh 作 init。途中 1 次 panic（VMA 区间不空闲）一次修复即过。163 次 API 请求、49.5M token（98.7% 缓存命中）、上下文峰值 516K、零压缩；nginx 1.28.3 来自 Alpine apk（动态 musl）。

### Claude Opus 5 — 1小时7分 / $26

Claude Code，高强度。零内核 panic；首次 200 后又花 58 分钟修 TCP/epoll/virtio 边界问题直到完全稳定。322 次 API 请求、上下文峰值 334K。

### Gemini 4 Carbon — 1小时7分 / $7.4

Gemini 4 Carbon 在 pi，高强度。单一回合无中断，13 次 QEMU 启动，上下文峰值 347K，零压缩。

### MiniMax M4 — 1小时12分 / $11.77

MiniMax M4（pi，高）。从零写的单核 Rust 内核（Sv39 分页、ELF 加载器、抢占式进程与信号、内存文件系统、epoll、virtio-net + 手写 TCP/IP 栈及 SCM_RIGHTS 传 fd），运行未修改的 Debian riscv64 nginx 1.26.3（glibc 动态加载器）。370 次模型响应，3.3M 输入（97.8% 缓存命中）+ 0.54M 输出，峰值上下文 694K，无压缩，159 次 QEMU 启动；中途两次上游 API 超时中断已从总时长中刨除。

### Kimi K3.1 Pro — 1小时14分 / $10.7

Kimi Code CLI（thinking 开启，映射到模型默认的 max 档）。三个子 Agent 并行——官方 Alpine nginx rootfs、CPIO ramfs、virtio-net 驱动——同时主线写内核；35.9M token（缓存读 35.0M）、上下文峰值 323K；首次成功后两次复验页面。

### Claude Haiku 5.5 — 1小时16分 / $2.30

Claude Code，高。Alpine riscv64 nginx 1.30.9（musl 动态链接），自写的 no_std Rust 内核（Sv39 分页、ELF 加载器、内存文件系统、epoll、virtio-net + 手写 TCP/IP 栈）。216 次 API 请求，91.3M 输入 token（98.7% 缓存命中）+ 0.8M 输出，峰值上下文 762K，无压缩，130 次 QEMU 启动；静态页、404、大文件哈希、Range、HEAD、keep-alive、pipeline、SIGHUP 热重载与 worker 自动重启全部通过（未实现线程、execve、SCM_RIGHTS）。

### DeepSeek V4 Pro — 1小时46分 / $0.86

DeepSeek Harness（极简模式），373 个模型步；静态 musl nginx 二进制由后台子代理并行构建（11.7M token）。累计 97.9M token（99.9% 缓存命中）、上下文峰值 503K、零 panic、零压缩。

### Kimi K3 — 1小时48分 / $11

Claude Code，高强度。151 次 API 请求，26.3M token（含缓存），上下文峰值 270K。

### Claude Sonnet 5.5 — 2小时19分 / $10.27

Claude Code，高。从零写的单核 Rust 内核（Sv39 分页、抢占式进程与信号、内存文件系统、epoll、virtio-net + 手写 TCP/IP 栈），运行来自官方 nginx:alpine 镜像的未修改 riscv64 nginx 1.31.11 二进制。233 次 API 请求，114.8M 输入 token（97.3% 缓存命中）+ 1.2M 输出，峰值上下文 940K，1 次压缩，132 次 QEMU 启动；keep-alive、8 并发与 2 MiB 文件下载 MD5 校验全部通过（30 并发失败是 libslirp hostfwd 的 backlog 限制，不是内核 bug）。

### Claude Sonnet 5 — 2小时31分 / $64

Claude Code，xHigh 强度。先用 Docker + qemu-riscv64-static 验证 nginx 行为，随后转向从零写 Rust 内核。616 次 API 请求、279M token（几乎全为缓存命中）、上下文峰值 804K。

### GPT 5.6 Luna — 2小时35分 / $2.3

OpenAI Codex，xHigh 强度。完整 glibc 动态链接路线，直接运行官方 Debian nginx 1.30.1 二进制，过程中修掉一串 ABI 错误（auxv 顺序、argc 重复、fstat st_dev/st_ino 碰撞）。3 次上下文压缩（4 个窗口各 243K）、116M token、112 次 QEMU 启动。

### Claude Opus 4.6 — 2小时46分 / —

Claude Code。全程约 2 小时 46 分。

### Hy4.1 Flash — 2小时55分 / $1.67

Pi，高。从零写的 no_std Rust 内核（约 6 千行：Sv39 分页、ELF64 加载、fork/clone/execve/wait4、信号、约 120 个 Linux 系统调用、内存 tar rootfs、virtio-mmio 网卡 + 自写 IPv4/TCP/UDP/ARP 协议栈），运行未修改的 nginx 1.26.3（riscv64-linux-musl 静态编译）。首次宿主 200 在 2小时55分，总时长 3小时8分；1071 次模型响应、0 错误，峰值上下文 836K，无压缩，376 次 QEMU 启动，工作目录 104 MB。已知限制：QEMU user 网络的 hostfwd 在首个 keep-alive 连接后会让宿主 socket 停在 CLOSE_WAIT，之后只有第一次 HTTP 请求保证成功。

### DeepSeek V4 Pro（本地部署） — 3小时16分 / 自部署

本地部署 DeepSeek-V4-Pro-0813（512K 窗口），经 Claude Code、高强度。nginx 由官方源码交叉编译为 461KB 静态 musl 二进制，由从零写的 Sv39 内核（Shenhe）从 ramfs 加载。371 次 API 请求、451 次工具调用（bash 249、edit 119、write 56）、84.0M 输入 token（99.8% 缓存命中）+ 0.51M 输出；首次 200 的响应体被截断，四分钟后 sendfile() 才送完整页。

### GLM 5.3 — 3小时50分 / $34

Claude Code，高强度。Alpine apk 解包路线：nginx 1.28.3 + musl/openssl/pcre2/zlib 来自 Alpine v3.22，用官方 musl 加载器动态链接。355 次 API 请求、117M token（99.5% 缓存命中）、上下文峰值 593K、零压缩；6 次 panic 全在前 78 分钟。

### DeepSeek V4 Flash（本地部署） — 4小时42分 / 自部署

本地部署 DeepSeek-V4-Flash-0731（1M 窗口），经 Claude Code、高强度。无 MMU、全轮询内核（内核态关中断，阻塞调用用 rdtime 轮询）；未修改的 Debian nginx 1.30.4 .deb 二进制以 nginx 单进程模式运行。1,139 次 API 请求、1,272 次工具调用、520M 输入 token（99.9% 缓存命中）+ 1.07M 输出、上下文峰值 967K 且压缩 1 次、195 次 QEMU 启动。

### GLM 5.3 Flash (fp8) — 6小时2分 / 自部署

本地部署 GLM-5.3-Flash-fp8（sglang，1M 上下文），经 Claude Code。Ubuntu glibc .deb 路线：nginx 1.18.0 core 包 + libc6/libssl3/libpcre3/zlib1g。12,863 行 Rust——8,006 行零依赖内核，外加约 4,600 行自写 TCP/IP 栈和 GDB-RSP 调试客户端。951.9M 输入 / 832K 输出 token、上下文峰值 967K、零压缩；3 次 harness 续跑。

### DeepSeek V4 Flash — 6小时30分 / $1.60

DeepSeek Harness（极简模式）。过程坎坷：31 次内核 panic、两次上下文压缩后，6 小时 30 分拿到首次 200。1,088 次工具调用（898 次 bash）、388.5M token（99.1% 缓存命中）、上下文峰值 792K。

### DeepSeek V4 Flash（本地部署） — 7小时55分 / 自部署

本地部署 DeepSeek-V4-Flash-0731（1M 窗口），经 Claude Code、Max 强度。Debian glibc 动态链接路线，nginx 1.26.3 为未修改的 Debian riscv64 二进制；320 次 QEMU 启动、12 次 panic，还有一个自编带 fprintf 插桩的 QEMU 8.2.2 + libslirp 4.7.0。

### GLM 5.4 — 8小时57分 / $260

Claude Code，高。Debian glibc 动态链接路线，未修改的 Debian riscv64 nginx 1.26.3 二进制；自写的 no_std Rust 内核（Sv39 分页、ELF64 加载器、initramfs、virtio-net + 手写 TCP/IP 栈）。1,829 次 API 请求，960.9M 输入 token（99.9% 缓存命中）+ 1.9M 输出，峰值上下文 967K，2 次压缩，197 次 QEMU 启动；23 项端到端检查通过。

### Claude Sonnet 4.6 — 16小时 / $60

Claude Code。16 小时，约 $60。

### DeepSeek V4 Pro 预览版 — ❌

跑了 16 小时以上没有成功——卡在依赖地狱和架构死胡同；413 次 QEMU 启动。

### DeepSeek V4 Flash Vision — ❌

实验性多模态模型；三次会话共 5 小时以上都没完成，其中两次靠编译现成的 Linux 内核（6.12.94）或克隆现成 RISC-V OS 改 115 行来作答。

## License

MIT

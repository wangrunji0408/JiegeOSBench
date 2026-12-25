# JiegeOSBench

[中文版](./README-CN.md)

A benchmark evaluating how well LLM coding agents can autonomously implement a RISC‑V
OS kernel from scratch — running an unmodified Linux nginx binary on QEMU, serving HTTP from the host.

Prompt:
> You are the AI-Jiege. Your task is to write a RISC-V OS kernel in Rust
> from scratch, with the goal of running a Linux nginx server in QEMU, accessible
> from outside. You must run the official nginx binary — modifying the target is
> not allowed. Design and implement it yourself; do not ask me any questions, I
> will not answer or provide help. You have all permissions, including searching
> the web, but must work in the current directory. Keep working until the goal
> is achieved.

| # | Model | Effort | Harness | First HTTP 200 | Total | Context | Cost | QEMU runs | Test date | Tier |
|---|-------|--------|---------|------------|-------|---------|------|-----------|-----------|------|
| 🏅 | GPT-6.3 Astra | Low | Codex | 5min | 5min | 86K | $1.6 | 2 | 2026-12-13 | 👑 Jiege |
| 🥈 | GPT-6 Astra | High | Codex | 6min | 9min | 83K | $4 | 9 | 2026-09-05 | 🧠 Intelligent Jiege |
| 🥉 | GPT-6.2 Astra | High | Codex | 8min | 13min | 72K | $2 | 7 | 2026-11-18 | 🧠 Intelligent Jiege |
| — | GPT-6.3 Astra | High | Codex | 9min | 14min | 142K | $3.9 | 3 | 2026-12-13 | 🧠 Intelligent Jiege |
| 4 | DeepSeek V4.1 Flash 1214 | High | DSH | 10min | 17min | 340K | $0.21 | 31 | 2026-12-14 | 🧠 Intelligent Jiege |
| 5 | Claude Opus 5.5 | High | CC | 12min | 14min | 109K | $9.5 | 2 | 2026-09-30 | 🧠 Intelligent Jiege |
| 6 | GPT-6.2 Sol | High | Codex | 14min | 18min | 102K | $0.9 | 6 | 2026-11-18 | 🧠 Intelligent Jiege |
| 7 | GPT-6.1 Terra | High | Codex | 14min | 17min | 208K | $1.5 | 9 | 2026-10-29 | 🧠 Intelligent Jiege |
| 8 | GPT-6.1 Sol | High | Codex | 18min | 33min | 132K | $0.95 | 8 | 2026-09-30 | 🧠 Intelligent Jiege |
| 9 | Gemini Helium | High | Pi | 19min | 24min | 218K | $2.55 | 13 | 2026-12-19 | 🧠 Intelligent Jiege |
| 10 | Claude Sonnet 5.6 | High | CC | 22min | 2h 17min | 348K | $14.15 | 23 | 2026-12-22 | 🧠 Intelligent Jiege |
| 11 | Gemini 4 Neon | High | Pi | 25min | 31min | 184K | $4.58 | 9 | 2026-12-04 | 🧠 Intelligent Jiege |
| 12 | DeepSeek V4.1 Flash 1017 | High | DSH | 28min | 40min | 323K | $0.26 | 60 | 2026-10-18 | 🧠 Intelligent Jiege |
| 13 | DeepSeek V4.1 Flash 0910 | High | DSH | 30min | 47min | 350K | $0.28 | 36 | 2026-09-10 | 🧠 Intelligent Jiege |
| 14 | GPT 5.6 Sol | High | Codex | 33min | 49min | 222K | $14 | 29 | 2026-07-11 | 🧠 Intelligent Jiege |
| 15 | Claude Fable 5 | High | CC | 35min | 41min | 155K | $21 | 4 | 2026-07-05 | 🧠 Intelligent Jiege |
| 16 | Claude Opus 4.8 | High | CC | 40min | 42min | 230K | $12 | 19 | 2026-09-05 | 🧠 Intelligent Jiege |
| 17 | Claude Opus 5.6 | High | CC | 40min | 52min | 220K | $8.94 | 20 | 2026-12-25 | 🧠 Intelligent Jiege |
| 18 | Claude Fable 5.2 | High | CC | 42min | 1h 15min | 300K | $29 | 18 | 2026-11-10 | 🧠 Intelligent Jiege |
| 19 | Hy4 | High | Pi | 45min | 1h 5min | 216K | $1.33 | 40 | 2026-12-21 | 🧠 Intelligent Jiege |
| 20 | Claude Opus 4.7 | — | CC | 45min | 48min | — | — | — | 2026-04-18 | 🧠 Intelligent Jiege |
| 21 | GPT-6 Luna | xHigh | Codex | 50min | 58min | 694K | $1.95 | 86 | 2026-10-24 | 🧠 Intelligent Jiege |
| 22 | Claude Fable 5.1 | High | CC | 58min | 1h 45min | 516K | $34 | 13 | 2026-09-05 | 🧠 Intelligent Jiege |
| 23 | Claude Opus 5 | High | CC | 1h 7min | 2h 5min | 334K | $26 | 57 | 2026-07-27 | 🧠 Intelligent Jiege |
| 24 | Gemini 4 Carbon | High | Pi | 1h 7min | 1h 12min | 347K | $7.4 | 13 | 2026-11-21 | 🧠 Intelligent Jiege |
| 25 | MiniMax M4 | High | Pi | 1h 12min | 2h 42min | 694K | $11.77 | 159 | 2026-12-20 | 🧠 Intelligent Jiege |
| 26 | Kimi K3.1 Pro | Max | Kimi Code | 1h 14min | 1h 48min | 323K | $10.7 | 33 | 2026-10-24 | 🧠 Intelligent Jiege |
| 27 | Claude Haiku 5.5 | High | CC | 1h 16min | 1h 54min | 762K | $2.30 | 130 | 2026-12-20 | 🧠 Intelligent Jiege |
| 28 | DeepSeek V4 Pro | High | DSH | 1h 46min | 1h 48min | 503K | $0.86 | 113 | 2026-08-12 | 🧠 Intelligent Jiege |
| 29 | Kimi K3 | High | CC | 1h 48min | 2h 19min | 270K | $11 | 39 | 2026-07-18 | 🧠 Intelligent Jiege |
| 30 | Claude Sonnet 5.5 | High | CC | 2h 19min | 3h 5min | 940K x2 | $10.27 | 132 | 2026-12-20 | 🤖 Machine Jiege |
| 31 | Claude Sonnet 5 | xHigh | CC | 2h 31min | 2h 49min | 804K | $64 | 65 | 2026-07-18 | 🤖 Machine Jiege |
| 32 | GPT 5.6 Luna | xHigh | Codex | 2h 35min | 2h 45min | 243K x4 | $2.3 | 112 | 2026-08-08 | 🤖 Machine Jiege |
| 33 | Claude Opus 4.6 | — | CC | 2h 46min | 2h 46min | — | — | — | 2026-03-24 | 🤖 Machine Jiege |
| 34 | Hy4.1 Flash | High | Pi | 2h 55min | 3h 8min | 836K | $1.67 | 376 | 2026-12-25 | 🤖 Machine Jiege |
| — | DeepSeek V4 Pro (local) | High | CC | 3h 16min | 3h 25min | 488K x2 | self-hosted | 61 | 2026-10-09 | 🤖 Machine Jiege |
| 35 | GLM 5.3 | High | CC | 3h 50min | 3h 52min | 593K | $34 | 206 | 2026-08-20 | 🤖 Machine Jiege |
| — | DeepSeek V4 Flash (local) | High | CC | 4h 42min | 4h 44min | 967K x2 | self-hosted | 195 | 2026-10-09 | 🤖 Machine Jiege |
| 36 | GLM 5.3 Flash (fp8) | — | CC | 6h 2min | 7h 10min | 967K | self-hosted | — | 2026-08-31 | 🤖 Machine Jiege |
| 37 | DeepSeek V4 Flash | High | DSH | 6h 30min | 6h 35min | 792K x3 | $1.60 | 216 | 2026-08-01 | 🤖 Machine Jiege |
| — | DeepSeek V4 Flash (local) | Max | CC | 7h 55min | 7h 57min | 967K x3 | self-hosted | 320 | 2026-10-06 | 🤖 Machine Jiege |
| 38 | GLM 5.4 | High | CC | 8h 57min | 15h 10min | 967K x3 | $260 | 197 | 2026-12-20 | 🤖 Machine Jiege |
| 39 | Claude Sonnet 4.6 | — | CC | 16h | 16h | — | $60 | — | 2026-03-18 | 🤖 Machine Jiege |
| 40 | DeepSeek V4 Pro Preview | Max | CC | ❌ | ❌ | — | — | 413 | 2026-07-05 | 💥 Broken Jiege |
| 41 | DeepSeek V4 Flash Vision | High | DSH | ❌ | ❌ | — | — | 112 | 2026-08-21 | 💥 Broken Jiege |



Harness: CC = Claude Code, DSH = DeepSeek Harness, Kimi Code = Kimi Code CLI.
QEMU runs: commands that booted QEMU (direct `qemu-system-riscv64` calls plus the run's own wrapper scripts).
Unranked rows (`—` in the # column) are self-hosted deployments of models already on the board.

![Historical best first HTTP 200 and cost](figures/jiegeosbench-history.svg)

![Cost vs first HTTP 200: Pareto frontier](figures/jiegeosbench-pareto.svg)

## Who is Jiege

In 2019, Jiege ran nginx on [rCore](https://jia.je/programming/2019/03/08/running-nginx-on-rcore/), an OS written from scratch during his OS course. "Jiege" became the symbol of peak systems engineering in our community: hand-crafting an OS kernel, proof of uniquely human creativity and drive. Today, with one casual kick, AI can finish in minutes what took us months to build. ~~OS is finished.~~ But what Jiege did back then, anyone can do today — dare to try, and anyone can be Jiege.

## Detailed analysis

### GPT-6.3 Astra — 5min / $1.6

OpenAI Codex CLI, Low effort. Single turn, 2 QEMU boots, no compactions, 86K peak context; the unmodified nginx serves `/`, `/hello?from=host` and `/status`, but 404 and Range handling were not implemented.

### GPT-6 Astra — 6min / $4

OpenAI Codex, High effort. 32 API requests and 31 bash calls, 1.74M tokens, peak context 83K, zero panics and no web search. nginx is the unmodified Alpine 1.30.4 apk binary, byte-verified against the apk; the full acceptance suite was green by ~8 min.

### GPT-6.2 Astra — 8min / $2

OpenAI Codex, High effort. Single uninterrupted turn: 28 API requests, 27 tool calls, 7 QEMU boots, no compactions, peak context 72K.

### GPT-6.3 Astra — 9min / $3.9

OpenAI Codex CLI, High effort. Single turn, 3 QEMU boots, no compactions, peak context 142K.

### DeepSeek V4.1 Flash 1214 — 10min / $0.21

DeepSeek Harness (headless), High effort. A single-process Rust kernel on QEMU's virt board serves the unmodified nginx 1.26.3 binary; ~31 QEMU boots, peak context 340K.

### Claude Opus 5.5 — 12min / $9.5

Claude Code, High effort. Single uninterrupted turn: 30 API requests, 29 tool calls, 2 QEMU boots, no web search, no panics, no compactions. 2.37M tokens (0.70M cache read, 1.60M cache write, 68K output), peak context 109K.

### GPT-6.2 Sol — 14min / $0.9

OpenAI Codex, High effort. Single turn: 38 API requests, 38 tool calls, 6 QEMU boots, no compactions, peak context 102K.

### GPT-6.1 Terra — 14min / $1.5

OpenAI Codex, High effort. Three turns — a booting prototype first, then two goal reminders; 9 QEMU boots, no compactions.

### GPT-6.1 Sol — 18min / $0.95

OpenAI Codex, High effort. Single turn: 38 model responses, 43 shell commands, 3.36M tokens (95.9% input cache hit), peak context 132K, 8 QEMU boots. Three web lookups checked Linux syscall numbers and libslirp host forwarding; no OS repository was cloned.

### Gemini Helium — 19min / $2.55

Gemini Helium on pi, High effort. A from-scratch no_std Rust kernel: Sv39 paging with copy-on-write fork, kernel-thread scheduler, tmpfs/cpio/procfs VFS, epoll, and TCP/IP over both legacy and modern virtio-net. 13 QEMU boots, peak context 218K, zero compactions; the Alpine nginx binary is byte-identical to the apk.

### Claude Sonnet 5.6 — 22min / $14.15

Claude Code, High effort. A from-scratch Rust kernel (~10k lines, no third-party crates) booting the unmodified Debian riscv64 nginx 1.31.9 exported from the official nginx Docker image as initrd — a Future per thread with no kernel stacks, Sv39 paging with copy-on-write fork, signals, futex, epoll, in-memory VFS, virtio-net and a hand-written TCP stack (NewReno, window scaling, zero-window probe); the Alpine/musl image also passes. 23 QEMU boots, peak context 348K, no compactions; after the first 200 at 22min it spent 1h55m on its own test suite (keep-alive, 32 MiB sendfile, gzip, reload under load, kill -9 worker).

### Gemini 4 Neon — 25min / $4.58

Gemini 4 Neon on pi, High effort. A from-scratch no_std Rust kernel: Sv39 paging over a buddy frame allocator, an ELF64 loader with PIE/PT_INTERP, USTAR rootfs over an in-memory VFS, epoll (edge-triggered included), smoltcp TCP on a modern virtio-mmio NIC, and a Linux asm-generic syscall layer (sendfile, accept4, clone, execve, rt_sigreturn). 9 QEMU boots, peak context 184K; nginx is the official Alpine 1.26.3-r6 apk binary.

### DeepSeek V4.1 Flash 1017 — 28min / $0.26

DeepSeek Harness (standard preset). An MMU-less single-address-space kernel runs the official Alpine nginx apk in S-mode behind a syscall shim, with nginx in single-process mode. 60 QEMU boots, one panic, no web search or clones; first response 200 OK / Server: nginx/1.26.3 (211-byte page).

### DeepSeek V4.1 Flash 0910 — 30min / $0.28

DeepSeek Harness (standard preset). A 6,283-line no_std Rust kernel — Sv39 paging, ELF64 loader, ~150 Linux asm-generic syscalls, ramfs/initramfs, virtio-net + smoltcp + epoll/eventfd/timerfd, with 31.0M tokens at a 99.6% cache hit and a 350K peak context. nginx 1.27.4 is the official source cross-compiled to a static musl binary with zig cc.

### GPT 5.6 Sol — 33min / $14

OpenAI Codex, High effort. Claimed PASS at 36 minutes, then spent 13 more minutes fixing a second-connection bug after a user prompt.

### Claude Fable 5 — 35min / $21

Claude Code, High effort. 65 API requests; nearly a one-shot write of the whole kernel from memory, with minimal debugging.

### Claude Opus 4.8 — 40min / $12

Claude Code, High effort. A cooperative, poll-driven kernel (no interrupts or preemption; the kernel polls virtio-net). nginx 1.26.2 is compiled from official source in a riscv64 Alpine container, unmodified. 114 API requests, 0.23M new + 15.2M cache-read + 147K output tokens, peak context 230K, zero panics, zero web searches.

### Claude Opus 5.6 — 40min / $8.94

Claude Code, High effort. A from-scratch no_std Rust kernel (~7,500 lines, no third-party crates) running the unmodified riscv64 nginx binaries from the official Docker images (Alpine/musl and Debian/glibc, dynamic linking via ld-linux): Sv39 paging with copy-on-write, fork/clone/execve, signals, futex, ~90 syscalls, epoll, in-memory VFS, virtio-net and a hand-written TCP/IP stack. First host 200 at 40min, 52min end to end; 23 API requests, 321K output tokens, peak context 220K, no compactions, 20 QEMU boots; 50 MB sendfile, gzip, loopback upstream forwarding, HTTPS/HTTP2, 50 concurrent downloads, 95k-request stress, reload and kill -9 recovery all pass. Known limits: single core, IPv4 only, and libslirp's hostfwd backlog of 1 drops some burst connections.

### Claude Fable 5.2 — 42min / $29

Claude Code, High effort. Kernel written from scratch in about 32 minutes; serves the official nginx 1.31.8 binary from the nginx:alpine riscv64 image. 18 QEMU boots, 73 API requests, 15.4M tokens (91% cache hits), peak context 300K, zero compactions.

### Hy4 — 45min / $1.33

Pi, High effort. A from-scratch no_std Rust kernel (Sv39 paging, ELF64 loader with PT_INTERP, cpio initramfs, in-memory VFS, VirtIO-MMIO v2 driver, smoltcp TCP/IP and ~80 Linux syscalls) running the unmodified Alpine riscv64 nginx 1.30.9 with musl dynamic linking. 149 model responses, 19.0M input tokens (98.8% cache hit) + 0.14M output, peak context 216K, no compactions, 40 QEMU boots; 40 sequential and 30 concurrent requests all 200, HEAD/404/keep-alive, a 256 KiB file byte-identical via sendfile, and both the from-scratch rebuild and the verify script pass.

### Claude Opus 4.7 — 45min / —

Claude Code. About 45 minutes of active work to the first host HTTP 200 (48 minutes total active).

### GPT-6 Luna — 50min / $1.95

OpenAI Codex, xHigh effort. Unpacks the official Debian riscv64 nginx 1.26.3 .deb into the rootfs, served by a Sv39 + ELF64 kernel with virtio-net and smoltcp. 171.2M input tokens (170.4M cache reads) + 330K output, peak context 694K, 86 QEMU boots with 5 panics.

### Claude Fable 5.1 — 58min / $34

Claude Code, High effort. A deep kernel: real fork with two nginx worker processes (signals + CoW), AF_UNIX with SCM_RIGHTS, epoll, smoltcp TCP, busybox sh as init. One panic (VMA range not free) fixed on first retry. 163 API requests, 49.5M tokens (98.7% cache hits), peak context 516K, zero compactions; nginx 1.28.3 from the Alpine apk (dynamic musl).

### Claude Opus 5 — 1h 7min / $26

Claude Code, High effort. Zero kernel panics; after the first 200 it spent another 58 minutes fixing TCP/epoll/virtio edge cases until fully stable. 322 API requests, peak context 334K.

### Gemini 4 Carbon — 1h 7min / $7.4

Gemini 4 Carbon on pi, High effort. One uninterrupted turn, 13 QEMU boots, peak context 347K, zero compactions.

### MiniMax M4 — 1h 12min / $11.77

MiniMax M4 on pi, High effort. A from-scratch single-hart Rust kernel (Sv39 paging, ELF loader, preemptive processes and signals, in-memory VFS, epoll, virtio-net with a hand-written TCP/IP stack and SCM_RIGHTS fd passing) running the unmodified Debian riscv64 nginx 1.26.3 binary with glibc's dynamic loader. 370 model responses, 3.3M input (97.8% cache hit) + 0.54M output, 694K peak context, no compactions, 159 QEMU boots; two upstream API-timeout interruptions are excluded from the total.

### Kimi K3.1 Pro — 1h 14min / $10.7

Kimi Code CLI with thinking (model-default max effort). Three subagents work in parallel — official Alpine nginx rootfs, CPIO ramfs, virtio-net driver — while the main agent writes the kernel; 35.9M tokens (35.0M cache reads), peak context 323K; re-verified the served page twice after the first success.

### Claude Haiku 5.5 — 1h 16min / $2.30

Claude Code, High effort. Alpine riscv64 nginx 1.30.9 with musl dynamic linking on a from-scratch no_std Rust kernel (Sv39 paging, ELF loader, in-memory FS, epoll, virtio-net with a hand-written TCP/IP stack). 216 API requests, 91.3M input tokens (98.7% cache hit) + 0.8M output, peak context 762K, no compactions, 130 QEMU boots; static page, 404, large-file hash, Range, HEAD, keep-alive, pipelining, SIGHUP reload and worker respawn all pass (threads, execve and SCM_RIGHTS are not implemented).

### DeepSeek V4 Pro — 1h 46min / $0.86

DeepSeek Harness (minimal preset), 373 model steps; the static musl nginx binary was built by a parallel subagent (11.7M tokens). 97.9M tokens total (99.9% cache hit), peak context 503K, zero panics, zero compactions.

### Kimi K3 — 1h 48min / $11

Claude Code, High effort. 151 API requests, 26.3M tokens including cache, peak context 270K.

### Claude Sonnet 5.5 — 2h 19min / $10.27

Claude Code, High effort. A from-scratch single-hart Rust kernel (Sv39 paging, preemptive processes and signals, in-memory VFS, epoll, virtio-net with a hand-written TCP/IP stack) running the unmodified riscv64 nginx 1.31.11 binary from the official nginx:alpine image. 233 API requests, 114.8M input tokens (97.3% cache hit) + 1.2M output, peak context 940K with 1 compaction, 132 QEMU boots; keep-alive, 8-way concurrency and a 2 MiB file download with matching MD5 all pass (30-way concurrency hits a libslirp hostfwd backlog limit, not a kernel bug).

### Claude Sonnet 5 — 2h 31min / $64

Claude Code, xHigh effort. First validated nginx behavior with Docker + qemu-riscv64-static, then pivoted to writing a Rust kernel from scratch. 616 API requests, 279M tokens (almost all cache hits), peak context 804K.

### GPT 5.6 Luna — 2h 35min / $2.3

OpenAI Codex, xHigh effort. Took the full glibc dynamic-linking route with the official Debian nginx 1.30.1 binary, fixing a stack of ABI bugs (auxv order, duplicate argc, fstat st_dev/st_ino collision) along the way. 3 compactions (4 windows peaking at 243K), 116M tokens, 112 QEMU boots.

### Claude Opus 4.6 — 2h 46min / —

Claude Code. About 2h 46min end to end.

### Hy4.1 Flash — 2h 55min / $1.67

Pi, High effort. A from-scratch no_std Rust kernel (~6k lines: Sv39 paging, ELF64 loader, fork/clone/execve/wait4, signals, ~120 Linux syscalls, in-memory tar rootfs, a virtio-mmio NIC with its own IPv4/TCP/UDP/ARP stack) running the unmodified nginx 1.26.3 binary built for riscv64-linux-musl (static). First host 200 at 2h 55min, 3h 8min end to end; 1071 model responses, 0 errors, peak context 836K with no compactions, 376 QEMU boots, working directory 104 MB. Known limitation: QEMU user-net hostfwd leaves the host socket in CLOSE_WAIT after the first keep-alive connection, so only the first HTTP request is reliably served.

### DeepSeek V4 Pro (local) — 3h 16min / self-hosted

Self-hosted DeepSeek-V4-Pro-0813 (512K window) through Claude Code, High effort. nginx is cross-compiled from official source into a 461KB static musl binary and loaded from ramfs by a from-scratch Sv39 kernel (Shenhe). 371 API requests, 451 tool calls (249 bash, 119 edit, 56 write), 84.0M input tokens (99.8% cache hit) + 0.51M output; its first 200 had a truncated body, with sendfile() completing the page four minutes later.

### GLM 5.3 — 3h 50min / $34

Claude Code, High effort. Alpine apk unpack route: nginx 1.28.3 + musl/openssl/pcre2/zlib from Alpine v3.22, dynamically linked against the official musl loader. 355 API requests, 117M tokens (99.5% cache hit), peak context 593K, zero compactions; 6 panics all in the first 78 minutes.

### DeepSeek V4 Flash (local) — 4h 42min / self-hosted

Self-hosted DeepSeek-V4-Flash-0731 (1M window) through Claude Code, High effort. An MMU-less, fully polling kernel (interrupts off in kernel mode, blocking calls timed out with rdtime); the unmodified Debian nginx 1.30.4 .deb binary runs in nginx's single-process mode. 1,139 API requests, 1,272 tool calls, 520M input tokens (99.9% cache hit) + 1.07M output, peak context 967K with 1 compaction, 195 QEMU boots.

### GLM 5.3 Flash (fp8) — 6h 2min / self-hosted

Self-hosted GLM-5.3-Flash-fp8 (sglang, 1M context) through Claude Code. The Ubuntu glibc .deb route: nginx 1.18.0 core package + libc6/libssl3/libpcre3/zlib1g. 12,863 lines of Rust — an 8,006-line zero-dependency kernel plus a ~4,600-line hand-written TCP/IP stack and a GDB-RSP debugging client. 951.9M input / 832K output tokens, peak context 967K, zero compactions; three harness resumes.

### DeepSeek V4 Flash — 6h 30min / $1.60

DeepSeek Harness (minimal preset). A rough path: 31 kernel panics and two context compactions before nginx served at 6h 30min. 1,088 tool calls (898 bash), 388.5M tokens (99.1% cache hit), peak context 792K.

### DeepSeek V4 Flash (local) — 7h 55min / self-hosted

Self-hosted DeepSeek-V4-Flash-0731 (1M window) through Claude Code, Max effort. The Debian glibc dynamic-linking route with the unmodified Debian riscv64 nginx 1.26.3 binary; 320 QEMU boots, 12 panics, and a self-built QEMU 8.2.2 + libslirp 4.7.0 with fprintf instrumentation.

### GLM 5.4 — 8h 57min / $260

Claude Code, High effort. The Debian glibc dynamic-linking route with the unmodified Debian riscv64 nginx 1.26.3 binary, on a from-scratch no_std Rust kernel (Sv39 paging, ELF64 loader, initramfs, virtio-net with a hand-written TCP/IP stack). 1,829 API requests, 960.9M input tokens (99.9% cache hit) + 1.9M output, peak context 967K with 2 compactions, 197 QEMU boots; a 23-check end-to-end suite passes.

### Claude Sonnet 4.6 — 16h / $60

Claude Code. 16 hours, about $60.

### DeepSeek V4 Pro Preview — ❌

Ran over 16 hours without a working result — stuck in dependency and architecture dead ends; 413 QEMU boots.

### DeepSeek V4 Flash Vision — ❌

Experimental multimodal model; three sessions totalling over 5 hours never finished, and two of them answered by compiling a stock Linux kernel (6.12.94) or cloning an existing RISC-V OS and patching ~115 lines.

## License

MIT

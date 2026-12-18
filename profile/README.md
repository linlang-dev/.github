<div align="center">

<img src="https://raw.githubusercontent.com/linlang-dev/lin/main/site/assets/mascot.svg" alt="Lin Mascot" width="96" />

# Lin Programming Language

**One clean language, across the entire native stack.**

[**Website & Playground**](https://linlang-dev.github.io/lin/) · [**User Guide**](https://linlang-dev.github.io/lin/guide/) · [**API Docs**](https://linlang-dev.github.io/lin/docs/) · [**Packages**](https://linlang-dev.github.io/packages/) · [**Awesome Lin**](https://github.com/lin-community/awesome-lin) · [**Releases**](https://github.com/linlang-dev/lin/releases)

</div>

---

## About Lin

**Lin** is a fast-compiling, ergonomic, general-purpose native programming language — **100% self-hosted in Lin** with zero external `gcc`, `clang`, NDK, Xcode, or system linker required.

- **Zero-Toolchain Cross-Compilation**: A single binary builds executables, shared libraries (`--shared`), and static libraries (`--static`) for **22 targets** — Windows, Linux (default zero-libc static ELF64), macOS, FreeBSD, Android, OpenHarmony, iOS, WASM32, ES Module JS, RISC-V 32/64, and ARM Cortex-M.
- **Ergonomic & Concurrent**: Value semantics with concurrent tri-color GC, `?T` / `T ! E`, exhaustive `match`, generics, source generators, and work-stealing M:N coroutines with `Channel` / `select` and async `IOCP` / `epoll` / `kqueue`.
- **Zero-JIT Hybrid Hot Update**: Opt in per package via `--hot-update` to ship ABI-verified, KB-sized `.lbc` delta patches for games and interactive apps.
- **Explicit Low-Level Escape Hatch**: Drop into `unsafe`, `@NoGC`, `pin`, `@Extern`, `@Embed`, and `bare` mode whenever deterministic hot paths, FFI, or MCU firmware are needed.

**Lin** 是一门编译快、心智简洁、已完成纯 Lin 自举的全栈原生编程语言。无需安装外部 C 编译器或链接器，单个二进制即可交叉编译至 22 个目标平台，覆盖桌面、零 libc 后端、移动与 Web（WASM32 / JS）、可热更新游戏客户端以及裸机嵌入式。

## Official Repositories

| Repository | Description |
| :--- | :--- |
| [**`linlang-dev/lin`**](https://github.com/linlang-dev/lin) | Self-hosted compiler, runtime, `core` & `std` libraries, CLI toolchain (`build`/`test`/`bench`/`fmt`/`doc`/`lsp`), VS Code extension, and website. |
| [**`linlang-dev/packages`**](https://github.com/linlang-dev/packages) | Official static package registry powering `lin search`, `lin info`, `lin add`, and `lin publish`. |

## Community & Ecosystem

- [**`lin-community`**](https://github.com/lin-community) — Community-maintained packages, bindings, tools, and shared stewardship.
- [**`awesome-lin`**](https://github.com/lin-community/awesome-lin) — Curated ecosystem directory, showcase projects, and industry-wide *Are We Ready Yet?* matrix.
- **QQ Group**: `344360090`

---

*Licensed under Apache-2.0 unless noted otherwise. Please see our [Code of Conduct](https://github.com/linlang-dev/.github/blob/main/CODE_OF_CONDUCT.md) and [Security Policy](https://github.com/linlang-dev/.github/blob/main/SECURITY.md).*

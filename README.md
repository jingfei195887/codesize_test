# RTOS Minimal System Benchmark — ThreadX / Zephyr / NuttX

在 GitHub Actions 上**真实编译**三大开源 RTOS 的「最小系统」，并自动量出 ROM/Flash 与 RAM 占用，用实测数字替换文献引用值。

## 目标

| RTOS | 复刻方式 | 对齐对象 |
|------|----------|----------|
| **Zephyr** | 官方 `samples/basic/minimal` 五组配置 + `rom_report`（`reel_board` / ARM） | 官方 README 的 2–3KB ~ 7–8KB |
| **NuttX** | vendor **railab** 的 `mini_hello` / `mini_hello_opt`（fork + 自定义 app，`nucleo-f302r8-mini`） | railab 原文 ~16KB → ~13KB |
| **ThreadX** | 单线程最小 app + 官方 `cortex_m4` 链接脚本 + `--gc-sections` | 官方 ~2KB 内核代码声明 |

## 一键运行

三条 workflow 都是 `workflow_dispatch` 手动触发：

1. 打开仓库 **Actions** 页签
2. 分别运行：
   - `zephyr-minimal`
   - `nuttx-mini-hello`
   - `threadx-size`
3. 在各 job 日志末尾查看 `size` / `Used Size` 输出

## 目录结构

```
.
├── docs/
│   └── RTOS-minimal-system-comparison.md   # 三方对比分析（CI 后用实测值更新）
├── threadx/
│   ├── app/tx_minimal_demo.c               # 单线程最小 app（体积测量）
│   └── scripts/build_threadx_min.sh        # 构建 + 逐符号尺寸分析
└── .github/workflows/
    ├── zephyr-minimal.yml
    ├── nuttx-mini-hello.yml
    └── threadx-size.yml
```

## 测量口径说明（重要）

三者**测的不是同一样东西**，数字不可直接横比：

- **Zephyr**：空 `main()` + 内核，`rom_report` 统计，最干净的 1:1 复刻。
- **NuttX**：含 POSIX 层、启动、控制台的**可运行系统**基线（railab 自定义 app）。
- **ThreadX**：脚本输出**两个口径** —— ① 完整 `.bin` 烧录镜像字节数；② `tx_*` 内核净贡献（才是与官方 2KB 直接可比的口径）。

详见 `docs/RTOS-minimal-system-comparison.md`。

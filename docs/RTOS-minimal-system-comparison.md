# ThreadX / Zephyr / NuttX 最小系统对比分析

> 分析对象：三大开源嵌入式 RTOS 在「最小可运行系统」(minimal footprint)下的资源占用、构建方式与架构差异。
> 本文档的「引用数字」将在 CI 跑通后替换为本仓库实测值（见各 workflow）。
>
> 资料来源：
> - Eclipse ThreadX 仓库(README、`samples/demo_threadx.c`、`ports/cortex_m4/gnu/example_build`)
> - Zephyr `samples/basic/minimal/README.rst`(官方最小占用示例)
> - railab.me《Apache NuttX and small systems – Hello, World》(2024-11)及《NuttX Core Size》(2024-12)

---

## 1. 背景与对比目标

「最小系统」指剥离一切可选功能后，RTOS 仍能启动并运行所需的**最小 ROM/Flash 与 RAM 占用**。
这是衡量一个 RTOS 是否适合资源受限 MCU(几十 KB Flash / 几 KB RAM)的关键指标。

需要特别强调：**三者的测量口径并不完全一致**，直接比较数字会有误导，必须结合"测的是什么"来看(见第 6 节)。

---

## 2. 三个 RTOS 基本信息

| 维度 | Eclipse ThreadX | Zephyr | Apache NuttX |
|------|-----------------|--------|--------------|
| 治理基金会 | Eclipse Foundation | Linux Foundation | Apache Software Foundation |
| 许可证 | MIT(原 Azure RTOS) | Apache 2.0 | Apache 2.0 |
| 内核架构 | Picokernel(极简单体内核) | 模块化内核(支持 SMP) | 类 Linux 单体内核(模块化、可选内核/用户态分离) |
| 调度器 | 抢占式 + 优先级 + 抢占阈值(preemption-threshold) | 抢占式/协作式可配，优先级，支持 SMP | 抢占式优先级 + 可选时间片轮转，支持 SMP |
| POSIX 兼容 | 极弱(有少量封装层) | 部分(pthread/mutex/sem 子集) | **最强(以 POSIX 兼容为设计目标)** |
| 定位 | 极致小巧、确定性、易认证(医疗/工业/IoT) | IoT、可穿戴、强网络协议栈、生态广 | MCU 上的"类 Linux"，强 POSIX、文件系统、shell |

---

## 3. 最小系统 Footprint(文献值，待 CI 实测替换)

### 3.1 Eclipse ThreadX
- 官方长期宣传的最小内核占用：**约 2 KB Flash / 1 KB RAM**(ARM Cortex-M，仅核心调度 + 线程服务)。
- 该数字是"按需链接"的结果：只用到的服务才会被链入。本仓库用 `--gc-sections` + 单线程 app 复刻该口径。
- 仓库自带的 `demo_threadx.c` 并非最小系统，而是**功能演示**(8 线程 + queue/semaphore/mutex/event-flags/byte-pool/block-pool)。

### 3.2 Zephyr(官方 `minimal` 示例，reel_board / ARM，README 参考值)

| 配置组合 | 含义 | 参考 ROM 大小 |
|----------|------|---------------|
| `common.conf mt.conf arm.conf` | 多线程 | 7–8 KB |
| `common.conf mt.conf no-preempt.conf arm.conf` | 多线程，无抢占 | 7–8 KB |
| `common.conf mt.conf no-preempt.conf no-timers.conf arm.conf` | 多线程，无抢占，无定时器 | 3–4 KB |
| `common.conf no-mt.conf arm.conf` | 单线程，有定时器 | 4–5 KB |
| `common.conf no-mt.conf no-timers.conf arm.conf` | 单线程，无定时器(最小) | 2–3 KB |

裁剪开关：`mt.conf`/`no-mt.conf`(多线程)、`no-preempt.conf`(关抢占)、`no-timers.conf`(`CONFIG_SYS_CLOCK_EXISTS=n`)、`arm.conf`、`no-sw-isr-table.conf`。

### 3.3 Apache NuttX(railab，nucleo-f302r8-mini / STM32F302R8)

| 构建 | Flash(约) | RAM(约) | 说明 |
|------|-----------|----------|------|
| 最小 "Hello, World"(mini_hello) | ~16 KB | ~5 KB | `CONFIG_DEFAULT_SMALL=y`，关 NSH/文件系统/多数驱动 |
| 优化版(mini_hello_opt) | ~13 KB | ~3.3 KB | 额外 `CONFIG_LTO_FULL=y` + `CONFIG_ARCH_MINIMAL_VECTORTABLE=y` |
| 纯核心 OS 最小值(core follow-up) | ~11 KB | ~3.9 KB | 无 shell/文件系统/应用，仅能启动的最小内核 |

> 注意：railab 使用其**自身 fork**(`small_systems_tests` 分支)+ 自定义 app(`CONFIG_RAILAB_MINIMAL_HELLO`)。直接用上游 apache/nuttx 无法复现，故本仓库 vendoring railab fork 以忠实对齐原文。

---

## 4. 三者最小占用横向汇总(文献值)

| RTOS | 最小 ROM/Flash | 最小 RAM | 测量基准 |
|------|----------------|----------|----------|
| **ThreadX** | ~2 KB | ~1 KB | 最小内核(仅核心调度/线程，按需链接) |
| **Zephyr** | ~2–3 KB | 数百 B 级 | 空 `main()` + 裁剪后内核(reel_board / ARM) |
| **NuttX** | ~11 KB(核心) / ~13–16KB(含 hello) | ~3.9–5 KB | 含 POSIX 层、启动、控制台的可运行系统 |

---

## 5. 架构与调度差异

- **ThreadX — Picokernel + 抢占阈值**：独有 *preemption-threshold*，线程可屏蔽低于阈值的抢占，减少上下文切换；内置优先级继承；手写汇编上下文切换，确定性强、易认证。
- **Zephyr — 模块化、可配置**：抢占/协作可混合，支持 SMP；通过 Kconfig 大量裁剪开关"按需构建"；网络/蓝牙/设备树生态完整。
- **NuttX — 类 Linux / 强 POSIX**：提供文件系统、设备节点、socket、NSH shell、可选内核/用户��隔离；基线天然更高，换来接近 Linux 的开发体验。

---

## 6. 关键洞察：为什么不能只看数字

1. **测量口径不同**：ThreadX ~2KB 是"仅核心内核 + 按需服务"；Zephyr ~2–3KB 是"空 main() + 内核"；NuttX ~11KB 已含 POSIX 层/启动/控制台。三者并非 apples-to-apples。
2. **设计哲学决定下限**：ThreadX/Zephyr 追求"极小内核 + 增量"，下限极低；NuttX 追求"类 Linux 完整语义"，基线更高是定位的必然。
3. **"最小系统"≠"实用系统"**：Zephyr 2KB 是空 main()，加入实际驱动/网络后会显著上升。

---

## 7. 选型建议

| 场景 | 推荐 | 理由 |
|------|------|------|
| 极端资源受限(<32KB Flash)、需确定性与安全认证 | ThreadX | 内核最小、延迟低、抢占阈值、易认证 |
| IoT/可穿戴、需要丰富网络/蓝牙生态与广泛板级支持 | Zephyr | 模块化裁剪 + 完整协议栈生态 |
| 需要 POSIX/类 Linux 模型、文件系统、shell、移植 *nix 代码 | NuttX | POSIX 兼容度最高，开发体验最接近 Linux |

**一句话总结**：最小内核体积 **ThreadX ≈ Zephyr(裁剪后) < NuttX**；但 NuttX 用更高基线换取最强 POSIX 兼容性。三者"大小差异"本质是**设计取向差异**，而非单纯优劣。

---

## 8. 实测复刻(本仓库)

| Workflow | 复刻内容 | 关键输出 |
|----------|----------|----------|
| `.github/workflows/zephyr-minimal.yml` | 五组配置 + `rom_report` | 每组 FLASH/RAM Used Size |
| `.github/workflows/nuttx-mini-hello.yml` | railab `mini_hello` / `mini_hello_opt` | `arm-none-eabi-size nuttx` |
| `.github/workflows/threadx-size.yml` | 单线程最小 app + `--gc-sections` | `.bin` 字节数 + `tx_*` 内核净贡献 |

> CI 跑通后，将本文档第 3/4 节的"参考值"替换为上述实测值，并补充逐符号归因分析。

# PT1500 (RTL9617C) 内核随机崩溃 — 背景与任务

这份文件是本分支自带的问题说明，供没有原机器环境的人/agent 接手时使用。
崩溃现场原始文件在同目录 `*.cmcc`，源码树就是本仓库这个分支。

历史背景与五次崩溃的完整判定表见 `2026-12-13-kernel-memory-corruption.md`，
构建与刷机记录见 `2026-12-14-wgnatmap-firmware.md`。

---

## 环境

- 源码树：本仓库（OpenWrt SNAPSHOT r0+207-c25400bd6，Linux 6.18.64，
  board `rtl9617c/generic`，profile `youhua_pt1500_h01_2p5g`）
- 硬件：Youhua PT1500 / Realtek RTL9617C (Taurus)，4× Cortex-A53，475MB 内存
  交叉编译器：`staging_dir/toolchain-aarch64_cortex-a53_gcc-15.3.0_musl/bin/`
  构建并发经验值：`-j32` 会在容器内被 OOM 杀，用 `-j12` + `nice -n 10`
- 两台实机（同一套固件，主备 HA）：
  - #1 PT1500-UNICOM 192.168.1.97（主，持 VIP 192.168.1.1）
  - #2 PT1500-CMCC 192.168.1.98（备）
  - 两台都在跑家庭生产业务。**必须先备机后主机，严禁先动 #1。**
  - 刷机保留配置：`sysupgrade <image>.itb`，绝不加 `-n`

## 证据

### Crash A — 五次，软转发高负载复现（固件 c25400bd6）

| # | 崩溃点 | Oops | 特征 |
|---|---|---|---|
| 1 | `ip_rcv_core+0x1b4` | 86000006 | pc=0x0，skb->destructor 为 0 |
| 2 | `nft_do_chain+0xc4` | 96000004 | expr->ops = 0x4402000005a8（用户空间值） |
| 3 | `__check_object_size+0x140` | 96000005 | 指针未对齐 `...9702`，pgd/p4d/pud 全 0 |
| 4 | 硬挂 | — | 连 pstore 都没写下来 |
| 5 | `__arch_copy_to_user+0x50` | 96000004 | tcp recvmsg 拷贝目标地址无效 |

### Crash B — 2026-12-14 12:41，#2 完成 sysupgrade 并接管后 20.8s

```
Unable to handle kernel NULL pointer dereference at virtual address 0000000000000000
ESR = 0x0000000096000006   (EC=0x25 DABT, FSC=0x06 level 2 translation fault, WnR=0 读)
pc : mas_next_slot+0x44/0xb20
lr : mas_find+0x80/0x1d4
Call trace:
 mas_next_slot+0x44/0xb20 (P)
 mas_find+0x80/0x1d4
 mmput+0x68/0x1d8
 do_exit+0x218/0x9f0
 do_group_exit+0x30/0x8c
 invoke_syscall.constprop.0+0x44/0xa8
CPU: 1  PID: 2884  Comm: jshn  Tainted: G  O  6.18.64
内核 panic 后 3 秒自动重启，重启后系统正常，HA 接管逻辑正确执行。
```

当时加载的 OOT 模块：`nft_fullcone(O)` `rtl9617c_dpi(O)` `rtl9617c_pe(O)`
`gpio_button_hotplug(O)`。

### 关键观察

崩点跨子系统完全无关：收包（ip_rcv_core）、netfilter（nft_do_chain）、
usercopy（__check_object_size / __arch_copy_to_user）、进程退出（maple tree
`mas_next_slot`）。这不是单点 bug 的形态，是内存被随机改写后在不同位置撞出来的。

Crash A 里常数 `0x5a8`（=1448）在两次无关崩溃的寄存器中重复出现：
崩溃 2 `x0 = 0x4402000005a8`，崩溃 3 `x19/x20` 差值 `0x5a8`、`x23 = 0x5a8`。
崩溃 3 的 `x2 = 0xfffffffac02c7600` 形似 `ffffff80_c02c7600` 被左右各移一位，
是 DMA 地址被当作 CPU 指针使用的典型形态。

## 已排除（都有实测依据，不要重跑）

| 假设 | 实验 | 结果 |
|---|---|---|
| RPS/RFS 引起 | `rps_cpus=0` 压测 | 仍崩，排除 |
| fullcone 引起 | uci 关 fullcone 压测 | 仍崩，排除 |
| 硬件流表卸载 | `flow_offloading_hw=0` | 仍崩，排除 |
| 闭源 `rtl9617c_pe.ko` | rmmod 到 refcnt=0，网络正常 | 仍崩，排除 |
| slab 越界/UAF | KFENCE 511 对象 + 50ms 采样 | `total bugs: 0`，零捕获 |
| `rx_zerocopy` | 已默认 false + rc.local 兜底 | 本次崩溃时确为 N，仍崩 |

## 当前推论及其弱点

排除法指向 DMA 缓冲区被硬件或驱动写坏、vmalloc 区域、或物理内存被外设直接改写；
收包路径上直接碰 skb 和 DMA 的只剩 `rtl9617c_ni` 主驱动，重点 `ni_qm.c` 的 RX
（`rtl_ni_qm_slot_*` 线性探测表、`napi_alloc_skb`/`skb_put_data`、`sync_len` DMA 回写）。

**但这个推论靠的是排除，不是正向证据，而且 Crash B 已经动摇了它**：maple tree 在
进程退出路径上崩，与收包无关。接手时请重新审视，不要直接沿用。

静态审查未发现明确越界：`QM_DATA_SIZE=1600`、`sync_len<=1600`、
`HEADROOM+sync_len=1728 < BUF_SIZE=2048`，slot 索引被 mask 约束在 1024 内。
也就是说光看代码不够，需要运行时证据。

## 旁证

- 崩溃时 `nf_tables` 模块引用计数读到过 `2211841194`（非正常值），本身即结构被写坏的迹象
- #2 频繁接管/释放 VIP 时 pppoe 反复 reconnect，CM1/CM2 短时间大量 up/down
- 内存 475MB，可用约 335MB，非内存不足类问题

## 任务

1. 先独立核对崩溃现场（本目录 `*.cmcc` 是原始 ramoops），不要直接采信本文结论。
2. 判断 Crash A 与 Crash B 是同一根因还是两个问题，给出判据；
   不要凭"都像内存破坏"就合并。
3. 设计能真正抓到破坏源的手段，而不是再跑一遍 KFENCE。候选方向自己评估并说明选/不选理由：
   - `CONFIG_DMA_API_DEBUG` / `DMA_API_DEBUG_SG`（抓 DMA 越界与错误同步）
   - `slub_debug=P`（poison，看 UAF 后 poison 是否被覆盖）
   - KASAN（评估 arm64 上的内存与性能代价，这块板子是否跑得动）
   - 给 `rtl9617c_ni` RX ring 加校验和/金丝雀（改驱动，skb 交付前检查 DMA 缓冲区完整性）
   - 反查 `0x5a8` 对应什么结构偏移（vmlinux 里找，或用 pahole 看候选结构）
   - 硬件侧：L3FE 流表、PON、PE 的 DMA 描述符是否可能写到 RX buffer 之外
4. 给出可复现的压测方法（软转发高负载是历史复现条件），
   并严格区分"能复现"与"验证了修复"。
5. 任何改动先出方案和回滚路径，等确认后再动；先只读诊断，不要直接改生产机。

## 交付要求

- 结论分三类写清：已证实 / 假设 / 无法判定
- 下一步实验清单按性价比排序，每条写清预期能区分什么
- 要改代码就给 diff 和验证方法
- 不要编造概率、根因或未实测的数据；拿不到证据就明说卡在哪

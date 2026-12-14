# PT1500 内核随机内存破坏 —— 排查结论（2026-12-13 终版）

## 结论

固件 `r0+207-c25400bd6` 在**软转发高负载**下稳定复现内核崩溃，共 5 次，崩点各不相同。
属于内核内存被随机破坏，**不是单点 bug，也不在可审计的内核代码里**。

## 判定表：逐项排除

| 假设 | 实验 | 结果 |
|---|---|---|
| RPS/RFS 引起（原假设） | rps_cpus=0 压测 | **仍崩**，排除 |
| fullcone 引起 | uci 关 fullcone 后压测 | **仍崩**，排除 |
| HW offload 引起 | flow_offloading_hw=0 | **仍崩**，排除 |
| 闭源 `rtl9617c_pe.ko` 引起 | rmmod 后压测（refcnt=0，网络正常） | **仍崩**，排除 |
| slab 越界/UAF | KFENCE 511 对象 + 50ms 采样 | **total bugs: 0**，零捕获 |
| 665 补丁能修 | RPS 关闭仍崩 | 不成立 |

## 五次崩溃

| # | 崩溃点 | Oops | 特征 |
|---|---|---|---|
| 1 | `ip_rcv_core+0x1b4` | 86000006 | pc=0x0，skb->destructor 为 0 |
| 2 | `nft_do_chain+0xc4` | 96000004 | expr->ops = 0x4402000005a8（用户空间值）|
| 3 | `__check_object_size+0x140` | 96000005 | 指针未对齐 `...9702`，pgd/p4d/pud 全 0 |
| 4 | （无记录，硬挂） | — | 连 pstore 都没写下来 |
| 5 | `__arch_copy_to_user+0x50` | 96000004 | tcp recvmsg 拷贝目标地址无效 |

## 硬证据：0x5a8 (=1448)

崩溃 2：`x0 = 0x4402000005a8`，低 12 位 `0x5a8`
崩溃 3：`x19 = ffffff800b1d9702`，`x20 = ffffff800b1d9caa`，差值 `0x5a8`；`x23 = 0x5a8`
崩溃 3：`x2 = 0xfffffffac02c7600` —— 形似 `ffffff80_c02c7600` 被左移右移各一位

同一常数在两个无关崩溃里反复出现，指向同一处被破坏的结构。
`0xfffffffac0...` 这种形态是 DMA 地址被当 CPU 指针用的典型特征。

## 为什么 KFENCE 没用

KFENCE 只能监控 **slab 分配**。5 次崩溃无一被捕获，说明破坏源在别处：

- DMA 缓冲区被硬件/驱动写坏
- vmalloc 区域
- 物理内存被外设直接改写

## 嫌疑定位

排除 pe 之后，收包路径上直接碰 skb 和 DMA 的只剩 `rtl9617c_ni` 主驱动。
其 `ni_qm.c` 的 RX 路径（`rtl_ni_qm_slot_*` 线性探测表、`napi_alloc_skb`/`skb_put_data`、
`sync_len` DMA 回写）是唯一剩下的候选。

静态审查未发现明确越界：`QM_DATA_SIZE=1600`、`sync_len ≤ 1600`、`HEADROOM+sync_len=1728 < BUF_SIZE=2048`，
数值核对自洽；slot 索引全程被 mask 约束在 1024 内。

## 环境事实

- `skbuff_head_cache` object_size = 224 字节
- 内存 475MB，可用 335MB
- `nf_tables` 模块引用计数曾读到 `2211841194`，非正常值，本身即结构被写坏的旁证
- 本版固件已开 KFENCE（4MB / 511 对象），首次启动统计 `total allocations: 1459`

## 现有状态

- `.98` (PT1500-CMCC)：**KFENCE 调试固件**，日常可用但高负载仍崩
- `.97` (PT1500-UNICOM)：**旧固件 r21-fe6378c2e，稳定，承载生产业务，全程未动**
- 备份目录：
  - `backup/cmcc-pre-upgrade-20261213/`（刷机前原始 /etc/config 51 项 + sysupgrade 58 项）
  - `backup/cmcc-before-0634/`
  - `backup/cmcc-before-kfence-20261213/`

## 建议

1. **短期**：`.98` 刷回 `r21-fe6378c2e` 保持一致；或保留新固件但不上高负载
2. **中期**：向项目作者 / Realtek 报告 NI 驱动 DMA 路径的疑似内存破坏，
   附本文件与 pstore 原文（`crash-*.txt`）
3. **若继续自研**：需要 KASAN（覆盖 vmalloc/非 slab），475MB 内存吃紧，且闭源模块不受插桩监控

## 复现方法

`.97 → .98` iperf3 TCP 32 流，端口 5210-5220。
`.98` 关闭 `flow_offloading_hw`（`uci set firewall.@defaults[0].flow_offloading_hw=0`）才会走软件路径。
RPS 开不开都会崩。

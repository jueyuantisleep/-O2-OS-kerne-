# 04 地址翻译与 TLB

## 一句话结论

TLB 是**"页表翻译结果的缓存"**，它把 4 次内存查表压成 1 次比较。存储管理的性能几乎全部由 TLB 命中率决定，而命中率由**局部性与页大小**决定——这两句话能解释绝大部分内存性能问题。

## 机制

### 一次访存的完整路径

```
CPU 发 VA
 → L1 TLB 查（并行查多个 set）
   ├─ 命中 → 得到 PA（或 PA 高位）→ 继续访存
   └─ 未命中 → 硬件 page walker 逐级查表（4 次内存访问）
              → 结果填入 TLB（可能淘汰一项）
              → 若某级 PTE 的 P=0 → 触发缺页异常 → 交给内核
```

要点：**TLB 未命中本身不是异常**，只是慢；**只有 PTE 无效才陷入内核**。所以"缺页数少但性能差"完全可能是 TLB 抖动。

### 三个关键设计

1. **ASID / PCID**：给每个地址空间一个标签，切换进程时不必全表 flush。没有它，每次 `context_switch` 都要清 TLB，多进程性能会塌。
2. **VIPT / PIPT**：L1 数据缓存常与 TLB 并行查，靠"页内偏移不参与翻译"这一性质避免串行等待。页大小因此不能太小。
3. **TLB reach（覆盖范围）**：`条目数 × 页大小`。典型 L1 TLB 64 项 × 4K = 256KB，远小于工作集，所以要靠大页扩 reach。

### 大页为什么有效

- 一次映射覆盖 2MB，同样的 TLB 条目能覆盖 512 倍地址空间。
- page walk 从 4 级降为 3 级甚至 2 级。
- 代价：内部碎片（分配 2MB 只用 100KB）、分配需要连续物理内存、压缩/迁移变难、`munmap` 部分释放困难。

Linux 的两种做法：**THP**（`khugepaged` 后台合并 + `madvise(MADV_HUGEPAGE)` 建议）、**hugetlbfs**（预留池，`MAP_HUGETLB` 显式申请）。前者"自动但可能突然卡一下"，后者"要预留但可控"。

### 多核下的一致性：shootdown

改一个 PTE 后，其他核的 TLB 里可能还留着旧翻译。必须发 IPI 让它们失效（`flush_tlb_mm_range`）。两种优化：

- **只刷受影响范围**（按页/按范围，而不是整表）。
- **lazy TLB mode**：判断该核当前没在跑这个 mm，就只记一笔，等它下次切进来再刷。

`munmap` 大块内存慢、`mprotect` 抖动、容器里频繁 `fork/exec` 卡顿，很多时候根因就是 shootdown 风暴，而不是"内存不够"。

### 缓存层级要一起看

TLB 未命中 → page walk → 访问的又是内存（可能 L1/L2/L3 命中）。所以"页表是否缓存友好"也影响性能：页表节点分布越散，page walk 越容易 miss。这就是为什么分配器要尽量让页表页聚集。

## 代码入口

- Linux：`arch/x86/mm/tlb.c`（`switch_mm_irqs_off`、`flush_tlb_mm_range`、`native_flush_tlb_others`）、`include/asm-generic/tlb.h`（`tlb_gather_mmu`、`tlb_finish_mmu`）
- xv6：`kernel/vm.c` 的 `walk`（软件模拟翻译，借此理解硬件在干什么）；`sfence.vma` 在 `kvmmap` 后刷新

## 自检问题

1. TLB 未命中与缺页是不是一回事？分别由谁处理？
2. 为什么 `context_switch` 后不必清空 TLB？靠什么机制？
3. 64 项 4K 页的 L1 TLB，能覆盖多大工作集？改用 2MB 大页呢？
4. `munmap` 1GB 内存为什么可能很慢？怎么优化？
5. 大页的三条代价各是什么？在什么场景下不该用？

## 我的补充

<!-- 用 perf 测 dtlb 相关事件的实测值写这里 -->

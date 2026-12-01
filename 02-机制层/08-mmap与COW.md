# 08 mmap、COW 与共享

## 一句话结论

`mmap` 只是"把一段虚拟地址挂到一个对象上"，真正干活的是缺页。**COW 是私有映射 + 只读 PTE 的组合技**，共享是"多个 PTE 指向同一物理页"，两者都不复制数据——省下的正是拷贝。

## 机制

### mmap 的四个维度

| 维度 | 取值 | 含义 |
| --- | --- | --- |
| 匿名 / 文件 | `MAP_ANONYMOUS` / 有 fd | 背后是零页或 page cache |
| 私有 / 共享 | `MAP_PRIVATE` / `MAP_SHARED` | 写是否对他人可见、是否回写文件 |
| 固定地址 | `MAP_FIXED` | 覆盖已有映射（危险，可破坏运行时） |
| 建议 | `MAP_POPULATE` | 提前全部实例化（省缺页但慢启动） |

组合出来的四种语义：匿名私有（堆/栈/malloc 大块）、匿名共享（`shm_open`、进程间共享内存）、文件私有（可执行文件、COW 库）、文件共享（数据库 mmap、`/dev/shm`）。

### COW 的三步

1. `fork`：父子 PTE 都指向同一物理页，**都把 RW 清掉**，页的 `mapcount` 加一。
2. 任一方写：触发保护性缺页 → `do_wp_page` 检查 `mapcount`。
3. 若 `mapcount == 1`（另一方已退出或从未共享），**直接恢复可写，不拷贝**；否则分配新页、拷贝内容、改 PTE、减引用计数。

第 3 步的优化很关键：它让"fork 后父进程大量写"不至于产生无用拷贝。

### 共享的两个层次

- **物理页共享**（COW、只读代码段、共享库）：靠 PTE 指同一页 + 引用计数。
- **逻辑共享**（`MAP_SHARED` 文件映射）：多个进程的 PTE 指向 page cache 的同一页，写直接改缓存页，由回写线程刷盘。所以共享内存不需要"拷贝"，只需要"映射"。

**陷阱**：`MAP_SHARED` 写不会立刻落盘，掉电会丢；要持久化得 `msync`。而 `MAP_PRIVATE` 写永远不回文件，改动只在内存里。

### 值得知道的三个进阶

- **THP**：`khugepaged` 后台把连续的 4K 页合并成 2MB，可能造成瞬时延迟尖刺；`madvise(MADV_NOHUGEPAGE)` 可局部关掉。
- **`MADV_DONTNEED`**：匿名页立刻丢弃（下次访问回零）；文件页只是"可以丢"，不保证。用它来"主动还内存"比等回收更可控。
- **`userfaultfd`**：把缺页事件交给用户态处理，可实现用户态换页、热迁移、快照。代价是每次缺页两次上下文切换。

### 映射的生命周期（容易记错的部分）

`munmap` 只拆 PTE 与 vma，**页的释放要等 `mapcount` 归零**；文件页留在 page cache 里（可回收但不清除）。所以"`munmap` 之后 `free` 没变"是正常的——`Cached`/`Slab` 里的东西要等回收才还。

## 代码入口

- Linux：`mm/mmap.c`（`do_mmap`、`mmap_region`、`do_munmap`）、`mm/memory.c`（`do_wp_page`、`do_anonymous_page`、`do_fault`）、`mm/huge_memory.c`（`khugepaged`、`do_huge_pmd_wp_page`）、`mm/madvise.c`
- xv6：`kernel/vm.c` 的 `uvmcopy`（全拷贝，无 COW）；COW 是它的 lab，要在 PTE 里找空闲位（RSW）做标记

## 自检问题

1. `fork` 之后父进程立刻写，会拷贝吗？为什么？
2. `MAP_SHARED` 与 `MAP_PRIVATE` 写同一文件，最终文件内容有什么不同？
3. `munmap` 之后物理页立刻释放吗？谁决定？
4. `MADV_DONTNEED` 对匿名页与文件页的效果为什么不同？
5. `userfaultfd` 的每次缺页为什么要两次上下文切换？能优化吗？

## 我的补充

<!-- 实验 11 里 smaps 的 Shared_Clean/Private_Dirty 数据贴这里 -->

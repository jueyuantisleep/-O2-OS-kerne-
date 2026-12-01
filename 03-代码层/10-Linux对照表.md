# 10 Linux 内存管理对照表

## 一句话结论

读完 xv6 再看 Linux，只做"找对应物 + 找多出来的那几层"：**`struct page` / `folio`、rmap、page cache 统一、回收器、cgroup** 是 Linux 多出来的五层，每一层都对应一个 xv6 解决不了的真实问题。

## 机制

### 核心对照

| 概念 | xv6 | Linux（6.x） |
| --- | --- | --- |
| 地址空间 | `pagetable_t` | `mm_struct`（`pgd`、`mmap` 树、`rss_stat`） |
| 区域描述 | 无（连续一块） | `vm_area_struct`（vma，按地址排序，现为 maple tree） |
| 页表 | Sv39 三级 | 4 级 / 5 级，`pgd/p4d/pud/pmd/pte` |
| 物理页元数据 | 无 | `struct page`（每 4K 一个，约几十字节）→ `struct folio`（按复合页组织） |
| 分配器 | `kalloc` freelist | buddy（`page_alloc.c`）+ slab/slub（`slub.c`） |
| 缺页 | 打印并杀进程 | `do_user_addr_fault` → `handle_mm_fault` |
| 反向映射 | 无 | `anon_vma` / `address_space` + rmap 链 |
| 回收 | 无 | LRU 双链 / MGLRU，`kswapd` + direct reclaim |
| 换出 | 无 | swap、zswap、zram |
| 共享 | `uvmcopy` 全拷贝 | COW + page cache + `mapcount` |
| 大页 | 无 | THP / hugetlbfs |
| 超量承诺 | 无（`kalloc` 拿不到就 panic/返回 0） | overcommit 三模式 + OOM killer |
| 记账与隔离 | 无 | `rss_stat`、cgroup v2 `memory.*`、NUMA |

### 五层各解决什么

1. **`struct page` / `folio`**：要给"每一个物理页"记账（引用计数、映射数、LRU 链、所属地址空间），否则无法回收、无法共享判断。folio 是"一组页"的抽象，减少大页场景下逐页管理的开销。
2. **rmap**：回收一页前必须找到所有指向它的 PTE，否则没法清映射。这是 xv6 完全缺失的能力。
3. **page cache 统一**：文件数据只有一份内存副本，`read`/`mmap`/回写共用，避免双缓存。
4. **回收器**：内存不够时必须有"选谁牺牲"的机制，且要能在不可睡眠上下文里做有限回收。
5. **cgroup + NUMA**：资源按组限额、按节点就近分配，这两者把"全局一个池"拆成多个层级池，回收与均衡都要重写。

### 三个容易读错的地方

- **`struct page` 不是页表项**，它是物理页的元数据；PTE 才是翻译项。
- **`mm->pgd` 是页表根的虚拟地址**，物理地址在 `pgd` 页的控制结构里（`pgd_t` 的编码随版本变化，5 级页表后不再直接等于物理地址）。
- **`RSS` 是统计值不是真相**：共享页在每个进程里都计入 RSS，所以多进程 RSS 相加会大于实际占用；要看 `PSS`。

## 代码入口（按主题查）

- `mm/memory.c`：缺页、COW、匿名页（`handle_mm_fault`、`do_wp_page`）
- `mm/mmap.c`：vma 增删查（`do_mmap`、`find_vma`）
- `mm/page_alloc.c`：buddy（`__alloc_pages`、`rmqueue`）
- `mm/slub.c`：对象缓存
- `mm/vmscan.c`：回收（`shrink_node`、`get_scan_count`）
- `mm/rmap.c`：反向映射（`page_referenced`、`try_to_unmap`）
- `mm/swapfile.c`、`mm/zswap.c`：换出
- `mm/huge_memory.c`：THP
- `arch/x86/mm/fault.c`：x86 缺页入口
- `include/linux/mm_types.h`：`mm_struct`、`vm_area_struct`、`struct page`、`folio`

## 自检问题

1. 没有 `struct page` 会缺哪些能力？至少说三条。
2. rmap 在回收流程中的哪一步被调用？找不到映射会怎样？
3. 为什么"多进程 RSS 之和 > 实际物理占用"？该用哪个指标？
4. page cache 统一之后，`read` 的一次拷贝发生在哪？
5. cgroup 限额下，`kswapd` 是全局还是 per-cgroup？为什么？

## 我的补充

<!-- 挑两行深挖，写出你找到的具体函数与自己的理解 -->

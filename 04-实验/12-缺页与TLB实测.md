# 12 实验：缺页与 TLB 实测

## 目的

用数字验证两个论断：**缺页是"每次触达都在收费"的税**，**局部性与页大小决定 TLB 命中率**。

## 步骤

**1. 统计缺页数量与类型**

```bash
/usr/bin/time -v ./m 2>&1 | grep -E 'Maximum resident|Minor|Major'
perf stat -e page-faults,minor-faults,major-faults ./m
```

**2. 观察缺页随触达量增长**

把 `m.c` 改成参数化：映射 `N` MB，只碰 `k` 页。跑几组（k = 1 / 100 / 全量），记录 minor-faults。

**3. 顺序 vs 随机访问**

```c
/* 大数组按页跳，比较顺序与随机 */
```

```bash
perf stat -e cycles,instructions,cache-misses,dtlb_load_misses.walk_completed \
          dtlb_load_misses.walk_active ./seq
```

要点：`walk_active` 涨 → 说明 translation 成了瓶颈；`walk_completed` 是真正走完的页表遍历次数。

**4. 大页对比**

```bash
cat /sys/kernel/mm/transparent_hugepage/enabled    # 当前策略
sudo sh -c 'echo madvise > /sys/kernel/mm/transparent_hugepage/enabled'
```

程序里用 `madvise(p, len, MADV_HUGEPAGE)` 前后各跑一次，对比 `dtlb_load_misses` 与总时间。

**5. 记录 THP 效果**

```bash
grep -E 'AnonHugePages|HugePages' /proc/meminfo
```

## 要看到什么

- 触达页数越多，minor-faults 线性增长——**缺页成本与"碰了多少页"成正比，与"映射了多大"无关**。
- 顺序访问的 `cache-misses` 远低于随机；随机访问的 TLB 相关事件暴涨。
- 开启 THP 后 `dtlb_load_misses` 明显下降、时间缩短；但在稀疏访问下可能变差（大页内部碎片 + 合并开销）。

## 要写下的结论

1. 每组触达量的 minor-faults 与耗时，画一张表，拟合斜率说明"单次缺页成本"。
2. 随机访问下 TLB 事件与 cache 事件的比例，说明瓶颈在哪一级。
3. THP 在什么访问模式下收益最大？在你测的稀疏场景里为什么可能更慢？
4. `major-faults` 在你的实验里有出现吗？若没有，怎么构造出一次（提示：swap 或首次读大文件）。

## 常见坑

- `perf` 在容器/云主机常被 `perf_event_paranoid` 限制：`cat /proc/sys/kernel/perf_event_paranoid`，需要 ≥1 才允许普通用户测部分事件。
- 首次运行包含冷缓存，务必跑两次取第二次。
- 编译器优化会把"没用的写"优化掉，`volatile` 或 `-O0` 保证触达真实发生。
- THP 的 `always/madvise/never` 在部分发行版路径不同（`/sys/kernel/mm/transparent_hugepage/`）。

## 我的补充

<!-- 贴 perf 输出，写下你对"瓶颈到底是 TLB 还是 cache"的判断 -->

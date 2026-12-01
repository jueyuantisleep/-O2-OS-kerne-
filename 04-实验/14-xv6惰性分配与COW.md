# 14 实验：xv6 实现惰性分配 / COW

## 目的

这两件事是 xv6 内存章节的"毕业设计"。做完任何一个，你就能说清"缺页处理到底在补哪一步"。

## 准备

```bash
git clone https://github.com/mit-pdos/xv6-riscv.git
cd xv6-riscv
sudo apt install git build-essential gdb-multiarch qemu-system-misc \
     gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu
make qemu
```

退出：`Ctrl-A` 再按 `X`。

## 任务一：惰性分配（Lazy Allocation）

**目标**：`sbrk` 只扩 `sz`，不真分配；首次访问触发 page fault 时补页。

改动点（漏一个就会崩）：

1. `uvmalloc`：改成只调 `growproc` 里的 `sz` 记账，不再 `kalloc`/`mappages`。
2. `usertrap`：`scause == 13`（load page fault）或 `15`（store page fault）时进入处理：
   - 判断 `r_stval()` 是否落在 `p->sz` 之内、且在堆范围内；
   - 是 → `kalloc` 一页、`memset(pa, 0, PGSIZE)`、`mappages` 映射为 `PTE_W|PTE_R|PTE_U`；
   - 否 → 打印并杀掉进程。
3. `uvmunmap`：遇到"PTE 无效"的页要 `continue`（惰性分配下页表里本来就有空洞）。
4. `uvmcopy`（fork）：也要 `continue` 跳过未分配的页；否则 fork 会 panic。

**验证**：写一个 `sbrk` 申请 100MB 但只写头尾各一页的程序，`VmRSS` 应远小于 100MB；再 `usertests`。

## 任务二：COW（更硬）

**目标**：`fork` 不拷贝物理页，只把父子 PTE 都设为只读并共享；写时复制。

改动点：

1. `uvmcopy`：不 `kalloc`，直接把父 PTE 的物理页映射给子，**清掉 `PTE_W`**，并用一个空闲位（`PTE_RSW`，RISC-V 的 bit 8/9）标记"这是 COW 页"。
2. 引入**物理页引用计数**（xv6 原本没有）：`kalloc` 时记 1，共享时 +1，`kfree` 时 -1，归零才真正回收。没有这一步要么泄漏、要么提前释放导致崩溃。
3. page fault 处理里区分：**PTE 有效但不可写 + 标记是 COW** → 分配新页、拷贝、改 PTE 可写、旧的减引用。
4. `copyout`/`copyin` 这类内核直接写用户内存的路径也要处理 COW，否则写不进去（这是这个 lab 最容易被忽略的坑）。

**验证**：fork 后父写子读、子写父读，互不影响；跑 `usertests` 全绿；观察 `kalloc` 剩余页数在 fork 后不再骤降。

## 要写下的结论

1. 惰性分配下，`sbrk` 返回后立刻 `free -m` 有没有变化？为什么？
2. 为什么 `uvmunmap` 与 `uvmcopy` 必须容忍"PTE 无效"？不放宽会出什么错？
3. COW 不引入引用计数会怎样？分别描述"泄漏"与"提前释放"两种崩溃现象。
4. `copyout` 为什么必须特殊处理 COW？内核写用户页时走的是哪条路径？

## 常见坑

- xv6 的 `walk` 在 `alloc=1` 时会建中间表，惰性分配时要用 `alloc=1`，否则映射不下去。
- `scause` 的具体值是 13（load）/ 15（store），不是 12/14（那是指令页错误）。
- COW 的标记位不能和现有 `PTE_*` 冲突，要查 `riscv.h` 里哪些位是空闲的。
- 改完必须跑 `usertests`，单跑一个 demo 掩盖不了 fork/exec 路径的 bug。

## 我的补充

<!-- 贴 diff 与 usertests 结果，写下你踩的最深的一个坑 -->

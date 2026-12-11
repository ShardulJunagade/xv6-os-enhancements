# xv6 OS Enhancements (ARM)

> **Work in progress.** These enhancements to xv6 (ARM port) were originally built across 5 separate repositories, one per feature set. This repo is an ongoing effort to combine all of those changes into a single codebase.

## Original repositories

| # | Repository | Features |
|---|------------|----------|
| 1 | [programming-assignment-1-maxsachs](https://github.com/ShardulJunagade/programming-assignment-1-maxsachs) | `uptime`, `pause`, `ps` (with per-process syscall counts), shell tab completion |
| 2 | [programming-assignment-2-maxsachs](https://github.com/ShardulJunagade/programming-assignment-2-maxsachs) | Boosted lottery scheduler, improved sleep/wakeup, `settickets` / `srand` / `getpinfo` syscalls |
| 3 | [programming-assignment-3-maxsachs](https://github.com/ShardulJunagade/programming-assignment-3-maxsachs) | Demand paging, `print_pgtbl` syscall, FIFO page replacement |
| 4 | [programming-assignment-4-maxsachs](https://github.com/ShardulJunagade/programming-assignment-4-maxsachs) | Kernel barriers, threads, userspace spinlocks, condition variables, semaphores |
| 5 | [programming-assignment-5-maxsachs](https://github.com/ShardulJunagade/programming-assignment-5-maxsachs) | Doubly-indirect blocks (larger max file size), symbolic links |

## Integration status

| Feature | Status in this repo |
|---------|---------------------|
| Demand paging | Merged into `main` |
| Boosted lottery scheduler | Merged into `main` |
| Shell tab completion | Merged into `main` |
| Threads, barriers, locks, condition variables | On the `threads-sync` branch |
| Semaphores | Pending |
| Doubly-indirect blocks, symbolic links | Pending |

---

## Demand Paging

This branch implements **demand paging** for xv6 on ARM. Physical memory is allocated only when pages are actually accessed, not when virtual memory is allocated.

### How It Works

1. `sbrk()` calls use `allocuvm_demand()` - just updates process size, no physical allocation
2. When process accesses unmapped page → page fault 
3. `dabort_handler()` catches fault and calls `handle_page_fault()`
4. Physical memory allocated and mapped to virtual address
5. Process continues execution

### Key Changes

- **`vm.c`**: Added `allocuvm_demand()` and `handle_page_fault()`
- **`trap.c`**: Modified `dabort_handler()` to handle page faults  
- **`trap_asm.S`**: Fixed PC adjustment for ARM data abort return
- **`proc.c`**: Changed `growproc()` to use demand allocation
- **`copyuvm()`**: Skip unallocated pages during fork

### Benefits

- Memory only allocated when actually used
- Faster process creation (`sbrk()` is immediate)
- Better memory utilization

### ARM-Specific Details

- Detects translation faults using FSR codes 0x5 and 0x7
- Critical PC adjustment in `trap_dabort` for instruction retry
- Proper TLB flushing after new page mappings
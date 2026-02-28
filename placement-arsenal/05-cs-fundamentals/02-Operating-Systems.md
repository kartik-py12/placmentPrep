# 💻 Operating Systems — Interview Essentials

---

## 1. Process vs Thread

```mermaid
flowchart TD
    subgraph "Process"
        P["Own memory space<br/>Own stack, heap<br/>Heavyweight<br/>IPC needed"]
    end
    subgraph "Thread"
        T["Shares process memory<br/>Own stack only<br/>Lightweight<br/>Shared memory"]
    end
    
    style P fill:#3b82f6,color:#fff
    style T fill:#22c55e,color:#000
```

| Feature | Process | Thread |
|---------|---------|--------|
| Memory | Separate | Shared (within process) |
| Creation | Slow (heavy) | Fast (lightweight) |
| Communication | IPC (pipes, sockets) | Shared memory |
| Crash | Independent | Can crash entire process |
| Context switch | Expensive | Cheaper |

---

## 2. Process States

```mermaid
stateDiagram-v2
    [*] --> New: Created
    New --> Ready: Admitted
    Ready --> Running: Scheduler dispatch
    Running --> Ready: Interrupt/Preempt
    Running --> Waiting: I/O or event wait
    Waiting --> Ready: I/O complete
    Running --> Terminated: Exit
```

---

## 3. CPU Scheduling Algorithms

| Algorithm | Type | Starvation? | Key Feature |
|-----------|------|-------------|-------------|
| **FCFS** | Non-preemptive | No | First come first served. Simple but convoy effect. |
| **SJF** | Non-preemptive | Yes | Shortest job first. Optimal avg wait time. |
| **SRTF** | Preemptive | Yes | Shortest remaining time. Preemptive SJF. |
| **Round Robin** | Preemptive | No | Time quantum. Fair. Context switch overhead. |
| **Priority** | Both | Yes | Higher priority first. Fix starvation with aging. |
| **MLFQ** | Preemptive | No | Multiple queues with different priorities/algorithms. |

### Key Terms
- **Turnaround Time** = Completion - Arrival
- **Waiting Time** = Turnaround - Burst
- **Response Time** = First execution - Arrival
- **Throughput** = Processes completed / Time
- **Convoy Effect** = Short processes wait behind long one (FCFS)
- **Starvation** = Process never gets CPU (fix: aging)

---

## 4. Process Synchronization

### Race Condition
Two+ processes access shared data concurrently → result depends on execution order.

### Critical Section
Code section accessing shared resource. Must ensure **mutual exclusion**.

### Solutions
1. **Mutex (Lock)** — Binary lock. One thread at a time. `lock()` ... `unlock()`.
2. **Semaphore** — Counter-based. Allows N threads. `wait()` / `signal()`.
   - Binary semaphore (0/1) ≈ Mutex
   - Counting semaphore (0 to N)
3. **Monitor** — High-level sync (Java `synchronized`). Encapsulates mutex + condition variables.

### Peterson's Solution
Software solution for 2 processes. Uses `flag[]` and `turn` variable.

---

## 5. Deadlock

**4 conditions (ALL must hold):**
1. **Mutual Exclusion** — Resource held by one at a time
2. **Hold & Wait** — Hold one, waiting for another
3. **No Preemption** — Can't forcefully take resource
4. **Circular Wait** — A→B→C→A chain

### Handling
| Strategy | Method |
|----------|--------|
| **Prevention** | Break one of 4 conditions |
| **Avoidance** | Banker's Algorithm (check safe state before allocation) |
| **Detection** | Resource Allocation Graph / Wait-for graph |
| **Recovery** | Kill process, resource preemption, rollback |

---

## 6. Memory Management

### Virtual Memory
- Each process gets its own **virtual address space**
- Mapped to physical memory via **page table**
- Allows running programs larger than physical RAM

### Paging
- Virtual memory divided into **pages** (fixed size, typically 4KB)
- Physical memory divided into **frames**
- Page table maps pages → frames
- **Page fault**: Page not in RAM → load from disk

### Page Replacement Algorithms
| Algorithm | Method | Optimal? |
|-----------|--------|----------|
| **FIFO** | Replace oldest page | No (Bélády's anomaly) |
| **LRU** | Replace least recently used | Near-optimal |
| **Optimal** | Replace page used farthest in future | Yes (theoretical only) |

### Segmentation
- Variable-size segments (code, data, stack, heap)
- More logical than paging
- Can cause **external fragmentation**

### Fragmentation
- **Internal**: Allocated block > needed (wasted space inside)
- **External**: Total free memory enough but not contiguous

---

## 7. Storage & File Systems

### Disk Scheduling
| Algorithm | Strategy |
|-----------|----------|
| FCFS | Service in order |
| SSTF | Shortest seek time first |
| SCAN (Elevator) | Move in one direction, reverse at end |
| C-SCAN | Move one direction, jump back to start |

### RAID Levels
| RAID | Feature |
|------|---------|
| 0 | Striping (fast, no redundancy) |
| 1 | Mirroring (redundancy, 50% capacity) |
| 5 | Striping + distributed parity |
| 10 | Mirror + stripe (best of both) |

---

## Quick Answer Bank

| Question | Answer |
|----------|--------|
| Multiprogramming vs Multitasking? | Multiprogramming: multiple programs in memory. Multitasking: rapid switching between programs (time-sharing). |
| User mode vs Kernel mode? | User: restricted, can't access hardware directly. Kernel: full access, OS operations. Syscall switches from user→kernel. |
| Thrashing? | Excessive page faults. System spends more time swapping than executing. Fix: reduce multiprogramming degree. |
| Belady's Anomaly? | More frames → more page faults (FIFO). Doesn't happen with LRU/Optimal. |
| System call? | Interface between user program and OS kernel. Examples: open(), read(), write(), fork(), exec(). |
| fork()? | Creates child process (copy of parent). Returns 0 to child, child PID to parent. |
| Zombie process? | Child terminated but parent hasn't called wait(). Still in process table. |
| Orphan process? | Parent terminated before child. Init process adopts it. |

---

#os #operating-systems #placement-arsenal

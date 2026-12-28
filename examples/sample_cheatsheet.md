### 📄 Document Cheat Sheet: `Introduction to Operating Systems (Chapter 4: Process Scheduling)`
| Field | Details |
| :--- | :--- |
| **Type** | Study Material |
| **Authors / Source** | University CS101 Lecture Notes |
| **Date / Version** | Fall 2026 |

#### 1. TL;DR
This chapter explains how an OS decides which ready process gets the CPU next. It compares scheduling algorithms (FCFS, SJF, Round Robin, Priority) across throughput, turnaround time, and response time, highlighting trade-offs between fairness and efficiency.

#### 2. Key Takeaways
- **CPU-I/O Burst Cycle:** Processes alternate between CPU execution and I/O waits; most CPU bursts are short.
- **Preemptive vs. Non-preemptive:** Non-preemptive schedulers keep the CPU until a process finishes or waits; preemptive schedulers can interrupt it (e.g., on timer expiry).
- **Round Robin (RR):** Uses a fixed time quantum `q` (typically 10–100 ms); smaller `q` improves response time but increases context-switch overhead.
- **Starvation & Aging:** Priority scheduling can starve low-priority processes; **aging** solves this by gradually increasing priority over time.

#### 3. Visual Mindmap
```mermaid
flowchart LR
    A["Process Scheduling"] --> B["Scheduling Criteria"]
    A --> C["Algorithms"]
    A --> D["Common Issues"]

    B --> B1["CPU Utilization (Keep busy)"]
    B --> B2["Throughput (Jobs/sec)"]
    B --> B3["Turnaround & Waiting Time"]
    B --> B4["Response Time (Interactive)"]

    C --> C1["FCFS (Simple, Convoy Effect)"]
    C --> C2["SJF (Optimal avg wait, hard to predict)"]
    C --> C3["Round Robin (Fair, time quantum q)"]
    C --> C4["Priority (Preemptive / Non-preemptive)"]

    D --> D1["Convoy Effect (Short jobs stuck behind long)"]
    D --> D2["Starvation (Fixed via Aging)"]
```

#### 4. Key Terms & Definitions
- **Turnaround Time:** Total time from process submission to completion.
- **Context Switch:** Saving the state of one process and loading another; pure overhead.
- **Convoy Effect:** Short processes waiting behind one long CPU-bound process in FCFS.

#### 5. Action Items / Study Checklist
- [ ] Practice calculating average waiting time for FCFS, SJF, and RR (`q = 4`) on 3 sample processes.
- [ ] Review how Linux CFS (Completely Fair Scheduler) avoids starvation.

#### 6. Caveats & Open Questions
- SJF is provably optimal for average waiting time, but exact next CPU burst length cannot be known in advance (only estimated).

,# 🎯 Mock Interview Prep — Master Dashboard

> [!quote] 🔥 **Mission:** Master these 11 topics so deeply that you can teach any of them to the class from scratch — with intuition, visuals, clean code, and confidence.

---

## 📊 Prep Tracker

| # | Topic | Category | Core Idea | Link |
|---|-------|----------|-----------|------|
| 1 | **Kosaraju's SCC** | Graph | Reverse the graph, use finish times | [[01-Kosarajus-Algorithm]] |
| 2 | **Floyd-Warshall** | Graph/DP | "Can city k be a middleman?" | [[02-Floyd-Warshall]] |
| 3 | **Islands II (Online)** | Graph/DSU | DSU for dynamic connectivity | [[03-Number-of-Islands-II]] |
| 4 | **Critical/Pseudo Edges** | MST/DSU | Skip edge → hurts? Force → harmless? | [[04-DSU-Critical-Edges]] |
| 5 | **Tarjan's Bridges** | Graph | "Can my child reach above me?" | [[05-Tarjans-Algorithm]] |
| 6 | **Regex Matching** | DP | Star = "eat one more" or "done" | [[06-Regular-Expression-Matching]] |
| 7 | **Min Cost Tickets** | DP | Each travel day: 3 doors (1/7/30) | [[07-Minimum-Cost-Buy-Tickets]] |
| 8 | **Cherry Pickup** | DP | Return trip = second person forward | [[08-Cherry-Pickup]] |
| 9 | **MCM (Range DP)** | DP | "Where do I split? Try every k" | [[09-Matrix-Chain-Multiplication]] |
| 10 | **Manacher's** | String | Mirrors inside mirrors = free info | [[10-Manachers-Algorithm]] |
| 11 | **Scramble String** | DP | MCM + swap/no-swap at each split | [[11-Scramble-String]] |

---

## 🗺️ Topic Connections

```mermaid
graph TD
    subgraph Graph_Algorithms["🔵 Graph"]
        K["Kosaraju<br>(SCCs via 2 DFS)"]
        T["Tarjan<br>(Bridges via disc/low)"]
        FW["Floyd-Warshall<br>(All-pairs shortest)"]
        I2["Islands II<br>(DSU)"]
        CE["Critical Edges<br>(MST + DSU)"]
    end
    
    subgraph DP_Algorithms["🟠 Dynamic Programming"]
        RE["Regex Matching<br>(2-string DP)"]
        MC["Min Cost Tickets<br>(Day-based DP)"]
        CH["Cherry Pickup<br>(Multi-path DP)"]
        MCM["MCM<br>(Range DP pattern)"]
        SS["Scramble String<br>(Range DP + swap)"]
        MA["Manacher's<br>(O(n) palindromes)"]
    end
    
    K -.->|"Both find SCCs"| T
    I2 -.->|"DSU shared"| CE
    MCM -.->|"Same pattern"| SS
    
    style K fill:#4ecdc4,color:#000
    style T fill:#4ecdc4,color:#000
    style FW fill:#45b7d1,color:#000
    style MCM fill:#ff6b6b,color:#fff
    style SS fill:#ff6b6b,color:#fff
```

---

## 📖 How Each Note Works

Every topic file follows the same learning journey:

> [!tip] **Progressive Chapters**
> 1. **Real-world problem/analogy** — Why does this problem exist?
> 2. **First instinct & why it fails** — Build the need for the algorithm
> 3. **Core insight chapters** — Step-by-step intuition with Mermaid diagrams
> 4. **Full code** — Clean C++ with every line justified
> 5. **Complexity** — Time & Space with reasoning
> 6. **Board Script** — Hidden collapsible section with your 4-5 min presentation

> [!warning] **How to use these notes:**
> - **DON'T** skip to the code. The chapters before it are what make you actually understand.
> - **DO** close each `🤔 Stop & Think` callout before reading. Try to answer yourself first!
> - **DO** practice the Board Script out loud at least once per topic.

---

## 🎯 Study Order (Recommended)

> [!abstract]- 📋 **Phase 1: Graph Foundation** (Start here)
> 1. [[03-Number-of-Islands-II]] — Teaches DSU from scratch
> 2. [[04-DSU-Critical-Edges]] — Builds on DSU + teaches Kruskal
> 3. [[01-Kosarajus-Algorithm]] — SCC concepts, 2 DFS passes
> 4. [[05-Tarjans-Algorithm]] — Bridges, disc/low (relates to Kosaraju)
> 5. [[02-Floyd-Warshall]] — Standalone all-pairs DP on graphs

> [!abstract]- 📋 **Phase 2: DP Patterns** (After graphs)
> 6. [[07-Minimum-Cost-Buy-Tickets]] — Easiest DP here, warm up
> 7. [[06-Regular-Expression-Matching]] — Classic 2-string DP
> 8. [[09-Matrix-Chain-Multiplication]] — Learn the Range DP PATTERN
> 9. [[11-Scramble-String]] — MCM variant (builds directly on #9)
> 10. [[08-Cherry-Pickup]] — Dimensional reduction trick

> [!abstract]- 📋 **Phase 3: Specialized**
> 11. [[10-Manachers-Algorithm]] — Standalone O(n) string algorithm

---

## 🎲 Quick Self-Test

Pick any topic. Can you answer these without looking?

1. What's the **one-sentence core idea**?
2. What's the **time and space complexity**?
3. What makes the **naive approach fail**?
4. Can you **draw the key diagram** on paper?
5. Can you **write the code** from understanding, not memory?

If you can do all 5 → you've mastered that topic. If not → re-read the chapters you're shaky on.

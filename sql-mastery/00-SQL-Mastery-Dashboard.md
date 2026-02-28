# 🎯 SQL Mastery — The 2-Day Interview Weapon

> [!quote] 🏆 Goal
> Go from "I remember SELECT and WHERE" to "I can write any query they throw at me AND explain WHY it works" in **2 focused days**. Zero chance of rejection.

---

## 🗺️ Big Picture

Open [[SQL-Mastery-Map.canvas]] for the full bird's-eye view of everything below.

---

## ⏱️ The 2-Day Battle Plan

```mermaid
flowchart TD
    subgraph "📅 DAY 1 — Learn & Visualize"
        direction TB
        D1M["🌅 Morning (3-4 hrs)<br/>01-Foundations<br/>SELECT → NULL → Exec Order"]:::blue
        --> D1A["☀️ Afternoon (3-4 hrs)<br/>01-Foundations contd.<br/>Aggregates, GROUP BY, HAVING<br/>+ 04-Visual-Thinking L1-L2"]:::green
        --> D1E["🌙 Evening (3-4 hrs)<br/>02-Masterclass Part 1<br/>ALL JOINs + Anti-join<br/>+ 04-Visual-Thinking L3-L4"]:::amber
    end
    
    subgraph "📅 DAY 2 — Master & Drill"
        direction TB
        D2M["🌅 Morning (3-4 hrs)<br/>02-Masterclass Parts 2-3<br/>Subqueries + Window Funcs<br/>+ 04-Visual-Thinking L5"]:::blue
        --> D2A["☀️ Afternoon (3-4 hrs)<br/>05-Theory-Blitz<br/>Normalization, ACID, Transactions<br/>+ 02-Masterclass Parts 4-6"]:::green
        --> D2E["🌙 Evening (4-5 hrs)<br/>03-PYQ Bank (35 problems)<br/>07-Gotchas (32 traps)<br/>+ LeetCode Easy (aim 8-10)"]:::red
    end
    
    D1E --> D2M

    classDef blue fill:#3b82f6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
```

> [!danger] 🚨 Night Before Interview
> Read [[06-SQL-Speed-Run-Cheatsheet]] + score yourself on [[07-SQL-Tricky-Gotchas]] (target 25+/32).

---

## 📁 Complete File Index

### 📖 Learning Files (Study in Order)

| # | File | What You'll Learn | Time | Status |
|---|------|-------------------|------|--------|
| 01 | [[01-SQL-Foundations]] | Execution order, DDL/DML, data types, constraints, keys, NULL, aggregates, GROUP BY, HAVING, CASE WHEN, string/date functions | ~4 hrs | ⬜ |
| 02 | [[02-SQL-Queries-Masterclass]] | JOINs, subqueries, window functions, CTEs, set operations, indexing — all through problems | ~5 hrs | ⬜ |
| 03 | [[03-SQL-Interview-PYQ-Bank]] | 35 company-tagged problems (E/M/H), "Explain this query" section, 32 LeetCode must-do | ~4 hrs | ⬜ |
| 04 | [[04-SQL-Visual-Thinking]] | Visualize GROUP BY, JOINs, WHERE vs HAVING step-by-step with colored tables. The "I finally see it" file | ~2 hrs | ⬜ |
| 05 | [[05-SQL-Theory-Blitz]] | Normalization (1NF→BCNF), ACID, transactions, isolation levels, views, stored procs, triggers, SQL injection, locks & deadlocks | ~2 hrs | ⬜ |

### ⚡ Revision & Testing Files

| # | File | Purpose | When |
|---|------|---------|------|
| 06 | [[06-SQL-Speed-Run-Cheatsheet]] | Every syntax template on one page. 30 min before interview. | Interview day |
| 07 | [[07-SQL-Tricky-Gotchas]] | 32 sneaky questions that trip people. Score yourself. | Night before |

### 🗺️ Canvas Files (Visual Maps)

| File | What it Shows |
|------|--------------|
| [[SQL-Mastery-Map.canvas]] | Full syllabus bird's-eye view with 2-day plan |
| [[SQL-Execution-Order.canvas]] | FROM→WHERE→GROUP BY→HAVING→SELECT→ORDER BY→LIMIT with gotcha notes |
| [[JOIN-Types-Map.canvas]] | All JOIN types with sample data + decision guide |

---

## 🎯 How to Use This Guide

> [!warning] 🚫 Don't Just Read
> **TYPE every single query yourself.** No copy-paste. No "I'll remember this." Open MySQL/LeetCode and EXECUTE.

```mermaid
flowchart TD
    A["📖 Read the concept<br/>speak it out loud"]:::blue
    --> B["👁️ Study the visual<br/>trace data through each step"]:::purple
    --> C["⌨️ TYPE the example query<br/>no copy-paste"]:::green
    --> D["🧪 Solve the practice problem<br/>BEFORE looking at answer"]:::amber
    --> E["🗣️ Explain to yourself<br/>'This query first does X, then Y'"]:::red
    --> F["✅ Move to next topic"]:::gray

    classDef blue fill:#3b82f6,color:#fff
    classDef purple fill:#8b5cf6,color:#fff
    classDef green fill:#22c55e,color:#000
    classDef amber fill:#f59e0b,color:#000
    classDef red fill:#ef4444,color:#fff
    classDef gray fill:#6b7280,color:#fff
```

---

## 🏋️ LeetCode SQL Strategy

> [!tip] Use Your SAME LeetCode Account
> SQL questions count toward your total. 200 DSA + 50 SQL > 200 DSA alone.

### 2-Day LeetCode Target
| Day | Problems | Focus |
|-----|----------|-------|
| Day 1 evening | 5 Easy | JOINs, GROUP BY basics |
| Day 2 evening | 5-8 Easy + 3-5 Medium | Window functions, subqueries |
| **Total** | **13-18 problems** | Enough to build muscle memory |

Full must-do list (32 problems) in [[03-SQL-Interview-PYQ-Bank]].

### Where to Practice
| Platform | Best For |
|----------|----------|
| **LeetCode** | Interview-style problems, company tags |
| **HackerRank** | Structured difficulty, certificates |
| **SQLZoo** | Interactive learning (great for beginners) |
| **StrataScratch** | Company-specific interview questions |

---

## 📈 Progress Tracker

### Day 1 Milestones
| Milestone | Check |
|-----------|-------|
| Can write execution order from memory | ⬜ |
| Can explain NULL gotchas (= NULL vs IS NULL) | ⬜ |
| Can visualize GROUP BY as "making piles" | ⬜ |
| Wrote all 4 JOIN types from memory | ⬜ |
| Can explain anti-join pattern | ⬜ |
| Solved 5 LeetCode Easy SQL | ⬜ |

### Day 2 Milestones
| Milestone | Check |
|-----------|-------|
| Can write "Top N per group" from memory | ⬜ |
| Can explain correlated vs non-correlated subquery | ⬜ |
| Can explain LAG/LEAD with an example | ⬜ |
| Can explain 1NF, 2NF, 3NF with table examples | ⬜ |
| Can explain ACID properties with bank transfer example | ⬜ |
| Scored 25+ on Gotchas quiz | ⬜ |
| Solved 13+ LeetCode SQL problems total | ⬜ |

### Interview Ready?
| Milestone | Status |
|-----------|--------|
| Can write any query from the PYQ bank | ⬜ |
| Can explain any query shown to you | ⬜ |
| Read Speed-Run Cheatsheet once | ⬜ |

---

> [!success] 💡 Remember
> SQL interviews test TWO things:
> 1. **Can you WRITE the query?** → Trained by 02-Masterclass + 03-PYQs
> 2. **Can you EXPLAIN the concepts?** → Trained by 05-Theory-Blitz + 07-Gotchas
> 
> This guide trains BOTH. In 2 days.

---

#sql #mysql #interview #placement

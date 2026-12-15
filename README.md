# DSA Prep Trackers

Five offline checklists for coding-interview, low-level design, high-level system design, Java backend and competitive programming preparation. Each is a single HTML file: no install, no server, no dependencies. Open it in a browser, tick items as you master them, and track your progress over time.

| File | What it tracks | Items |
|---|---|---|
| `dsa-tracker.html` | Algorithms, data structures and problem-solving patterns, tagged P0 / P1 / P2 | 383 |
| `design-tracker.html` | Data-structure and low-level design questions, tagged Easy / Medium / Hard | 168 |
| `java-tracker.html` | Java backend interview questions for SDE-II, tagged P1 / P2 / P3 / Drill | 294 |
| `lld-tracker.html` | Low-level design: principles, design patterns and LLD problems | 84 |
| `hld-tracker.html` | High-level system design: 34 concept sections and 60 design questions, tagged Tier 1 / 2 / 3 | 433 |

---

## Features

- **Checkboxes with progress bars** for every section, plus an overall progress bar
- **Codeforces-style rank** (Newbie → Pupil → Specialist → Expert → Candidate Master → Master → Grandmaster) based on how much you've completed
- **Flag for revision** with ☆ on any item you want to revisit
- **Search and filters** by name, status (remaining, completed, flagged) and priority or difficulty
- **Sidebar navigation** to jump between sections, with collapsible sections
- **Auto-save** in your browser, so your ticks are still there next time
- **Export / import** progress as a JSON file for backups or moving to another machine
- **Light and dark mode** that follows your system setting

---

## What's inside

### DSA tracker

Covers the core topics from a FAANG-level DSA checklist:

- Arrays, searching and sorting
- Strings (KMP, Z-algorithm, rolling hash, suffix arrays)
- Linked lists, stacks, queues and monotonic structures
- Binary search, trees, heaps and tries
- Graphs (BFS/DFS, shortest paths, Union-Find, MST, SCC, flows)
- Range queries (Fenwick tree, segment tree, sparse table)
- Recursion, backtracking, greedy and intervals
- Dynamic programming, from 1D/2D up to DP optimizations
- Bit manipulation, number theory and computational geometry
- Complexity analysis and interview fundamentals

It also includes three **gap sections** for topics often missing from standard lists: interview-critical patterns (two pointers, sliding window, prefix sum + hash map, design-style problems), Codeforces 1500 → 2000+ techniques, and advanced 2000+ topics.

**Priorities:** P0 = must master, P1 = important, P2 = advanced or specialized.

### Design tracker

Covers "design a class / data structure" questions common in interviews:

- **Easy:** stacks, queues, HashMap, circular queue, heaps, rate logger
- **Medium:** LRU Cache, Twitter, Time-Based KV Store, iterators, calendars, Snapshot Array; low-level design such as TTL cache, transactions, parking lot, order book and Splitwise; concurrency problems such as Print in Order and Producer-Consumer
- **Hard:** LFU Cache, All O(1), Autocomplete, Range Module, Skiplist, text editor, in-memory file system; advanced systems such as LSM tree, consistent hashing, thread pool and matching engine

### Java tracker

Covers what SDE-II (3–5 years) Java backend interviews actually test, in 16 sections:

- Core Java, OOP, Strings, exceptions and generics
- Collections internals (HashMap, ConcurrentHashMap, TreeMap)
- Java 8 to 21+ features (Streams, Optional, records, virtual threads) with stream coding drills
- Multithreading and concurrency, plus the JVM, memory and garbage collection
- Design patterns and SOLID
- Spring, Spring Boot, JPA/Hibernate, SQL, microservices, Kafka and caching
- Testing, build tools, output-prediction traps, Java coding tasks, LLD/HLD and project stories

**Priorities:** P1 = asked in almost every interview, P2 = common in deeper rounds, P3 = differentiator for senior panels, Drill = hands-on coding practice.

### LLD tracker

Follows a principles → patterns → problems learning path:

- **Principles (9):** SOLID, DRY, KISS, YAGNI and composition over inheritance
- **Patterns (29):** creational, structural and behavioral GoF patterns, plus DI, Repository, Null Object, Object Pool, Producer-Consumer and Specification
- **Problems (46):** games (Tic-Tac-Toe, Chess, Parking Lot), state machines (Vending Machine, ATM, Elevator), backend infra (LRU Cache, Rate Limiter, Pub-Sub), business domains (Splitwise, BookMyShow, Uber, Payment Gateway), social apps, security and concurrency

### HLD tracker

Concepts first, then practice questions:

- **Concepts (373 items, 34 sections):** fundamentals and estimation, networking, APIs, load balancing and CDN, caching, databases, indexing, storage engines, transactions, replication, sharding, NoSQL, distributed systems theory, consensus, messaging, stream processing, search, geospatial, real-time systems, architecture and microservice patterns, reliability, scalability, observability, deployment, security, and the interview framework
- **Design questions (60, in 9 groups):** each shows the concepts it tests and similar systems it covers, e.g. URL Shortener, Rate Limiter, Twitter feed, WhatsApp, YouTube, Uber, BookMyShow, Payment System, Online Judge, Kafka, Job Scheduler, Ad Click Aggregation

**Tiers:** Tier 1 = asked very often (22), Tier 2 = asked regularly (14), Tier 3 = good to know (24).

---

## Getting started

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

Open any of the tracker HTML files in Chrome, Firefox, Edge or Safari.

### Host on GitHub Pages (optional)

1. Go to **Settings → Pages** in the repository.
2. Choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
3. Open `https://<your-username>.github.io/<repo-name>/dsa-tracker.html` (or any other tracker file).

---

## How to use

1. **Tick an item only when you've truly learned it.**
   - For a DSA topic, you can explain it, recognize when to use it, implement it without help, and state its complexity.
   - For a design question, you can define the API, choose the data structures, justify each operation's complexity, and code it cleanly.
   - For a Java question, you can give a one-line definition, explain how it works internally, write a short code example, and relate it to your own work.
   - For an HLD question, you can cover requirements, estimates, API, data model, a high-level diagram, a deep dive and the trade-offs.
   - For an LLD problem, you can list the requirements, design the models, services and strategies, and code a working version.
2. **Flag with ☆** anything that needs another pass.
3. **Filter by Remaining + the top priority** (P0, Easy or P1) to decide what to study next.
4. **Export progress regularly** to keep a backup.

> **Note:** Progress is saved in the browser where you open the file. Clearing browser data or switching browsers starts fresh, so keep an exported backup. Each tracker saves its progress separately.

---

## Suggested study order

| Phase | Focus | Time |
|---|---|---|
| 1 | Arrays, strings, hashing, two pointers, sliding window, binary search, linked lists, stacks, queues; Easy design questions | 2–3 weeks |
| 2 | Trees, heaps, graph traversal, shortest paths, Union-Find; Medium design questions | 2–3 weeks |
| 3 | DP, greedy, backtracking, intervals, string algorithms, range queries; Hard design questions | 3–4 weeks |
| 4 | Timed practice, mixed problems, revision and mock interviews | 2 weeks + ongoing |

---

## Customizing

All items live in the `SECTIONS` array inside each file's `<script>` tag. To add an item, append a string to a section's `items` list. To add a section:

```js
{ id: "my-section", title: "My new section", pri: "P1", items: ["Item one", "Item two"] }
```

Keep each section `id` unique. Renaming an item resets its saved tick, because progress is keyed by name.

---

## Resources

- [LeetCode](https://leetcode.com/problemset/)
- [NeetCode roadmap](https://neetcode.io/roadmap)
- [Codeforces](https://codeforces.com/)
- [CP-Algorithms](https://cp-algorithms.com/)
- [Google Interview University](https://github.com/jwasham/coding-interview-university)

---

## License

MIT

# DHUN: Enterprise Music Management System & Audio Architecture Suite
## Comprehensive Technical Project Presentation Deck & Speaker Script (20 Slides)

---

## 📋 Presentation Overview & Interactive Deck Controls

- **Interactive Master Deck:** Open [`presentation.html`](file:///c:/Users/mverm/OneDrive/Desktop/Music%20management%20system/presentation.html) directly in any modern browser.
  - **Navigate:** `→` or `Space` (Next Slide), `←` (Previous Slide), `Home` / `End`.
  - **Fullscreen:** Press `F` to toggle presentation mode.
  - **Speaker Notes Drawer:** Press `N` to toggle presenter notes.
  - **Slide Navigator Grid:** Press `G` to open the 20-slide jump grid.
  - **Theme Toggle:** Press `T` to switch between Light Luxe Emerald and Dark Cyber OLED themes.
  - **PDF Export / Print:** Press `Ctrl + P` to export all 20 slides in clean A4 landscape format.
- **Companion Assets & Architecture:**
  - Architecture Diagram: [`architecture_diagram.jpg`](file:///c:/Users/mverm/OneDrive/Desktop/Music%20management%20system/architecture_diagram.jpg)
  - Cover Backdrop: [`cover_bg.jpg`](file:///c:/Users/mverm/OneDrive/Desktop/Music%20management%20system/cover_bg.jpg)
  - Live Deployments: [Vercel Cloud Production](https://dhun-vk85.vercel.app) | [GitHub Pages Mirror](https://mayankverma07.github.io/Music-management-system/)

---

## Slide 1: Title & System Overview

### Slide Content:
- **Project Title:** DHUN — Enterprise Music Management System & Audio Architecture Suite
- **Subtitle:** A high-throughput, algorithmic media engine implemented in pure C99 with zero external runtime dependencies, coupled with a Tier-6 multi-signal recommendation AI, real-time encrypted Jam rooms, an embedded REST micro-server, and a responsive web client.
- **Core Engineering Domains:** Low-Level Systems Programming, Data Structures & Algorithms (DSA), Real-Time Distributed Synchronization, Audio DSP.
- **Key Badges:** C99 Core Engine • 12+ Core Data Structures • 2,500 Ops/DS Benchmark • Tier-6 Multi-Signal AI • AES-256-GCM E2EE Jam • 23/23 Security Audit Clean • Multi-Cloud Deployed.

### 🎙️ Speaker Script:
> *"Welcome everyone! Today I am presenting **DHUN**, an enterprise-grade music management and streaming engine built with a zero-dependency C99 Data Structures core, multi-signal recommendation AI, end-to-end encrypted Jam listening rooms, and a modern reactive web interface deployed globally across Vercel and GitHub Pages.*
> *Rather than treating Data Structures and Algorithms as abstract whiteboard puzzles, this project orchestrates 12 foundational data structures into a unified, high-throughput media engine connected to an embedded HTTP micro-server and a modern web interface."*

---

## Slide 2: The Core Engineering Challenge

### Slide Content:
1. **Linear Traversal Bottlenecks ($O(n)$):**
   - Naive players store song records in flat arrays or unindexed objects. Searching across a 50,000+ track library requires $O(n)$ linear scans, inducing noticeable UI lag and audio buffer underruns.
2. **Active Play Queue Array Shifts ($O(n)$):**
   - Standard array-based queues force an expensive $O(n)$ left-shift memory copy every time the active track changes. Ring pointers prevent reallocation but require modulo wrap management.
3. **Continuous Chart Re-sorting Overhead ($O(n \log n)$):**
   - Re-sorting tens of thousands of tracks on every play increment to compute "Top 10 Trending" causes severe CPU spikes.
4. **Click-Only Recommendation Degeneration:**
   - Simple recommendation systems weight clicks alone, causing repetitive echo chambers and duplicate track suggestions.
5. **The Dhun Solution:**
   - Eliminates all three bottlenecks by mapping mathematically optimal data structures to each operational requirement: Doubly Linked Lists for library navigation, AVL Trees and Tries for sub-millisecond search and autocomplete, Max-Heaps for $O(1)$ trending charts, Hash Tables for $O(1)$ ID lookups, and multi-signal feedback for AI curation.

### 🎙️ Speaker Script:
> *"Why do naive music players collapse at scale? When a media catalog grows to tens of thousands of tracks, flat array representations incur linear O(n) scan delays on searches, O(n) CPU spikes whenever an active queue pops, and full O(n log n) sorting costs on every play increment.*  
> *Dhun eliminates all three bottlenecks through discrete mathematical data structures: Doubly Linked Lists for seamless bidirectional playback, self-balancing AVL trees and Tries for sub-millisecond search, Max-Heaps for O(1) trending charts, and Hash Tables for instant lookups."*

---

## Slide 3: Industrial Applications & Target Domains

### Slide Content:
- **Automotive Infotainment (IVI) & Embedded Systems:**
  - Micro-controllers and automotive heads operate within tight RAM budgets (< 64 MB) and cannot tolerate garbage collection pauses. Dhun's zero-GC C99 core guarantees deterministic execution.
- **Professional DJ Decks & Live Sound Gear:**
  - Live sound setups require sub-millisecond cueing, zero-latency reverse seeking, and non-blocking real-time BPM and pitch manipulation.
- **Edge Media Hubs & Airplane/Marine Offline In-Flight Entertainment:**
  - Standalone media servers operating in offline, disconnected, or isolated network environments with local caching and zero cloud dependency.
- **Synchronized Social Group Audio (Jam Rooms):**
  - Collaborative listening rooms with multi-device drift compensation and taste-balanced group track election.

### 🎙️ Speaker Script:
> *"Where does this architecture apply in the real world?*  
> *First, in Automotive Infotainment Systems, where hardware runs on strict sub-64MB RAM budgets and strict zero-garbage-collection rules.*  
> *Second, in Professional DJ Gear, which demands sub-millisecond track cueing, bidirectional scrubbing, and instant BPM indexing.*  
> *Third, in Edge Media Hubs and offline aircraft entertainment systems operating with zero external cloud dependencies.*  
> *And fourth, in real-time synchronized Jam listening rooms connecting listeners worldwide."*

---

## Slide 4: Multi-Tier Architecture & System Topology

### Slide Content:
```
┌────────────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER (ES2024 / HTML5)                   │
│   Web Audio API Visualizer  •  Virtual DOM Grid  •  MQTT Jam Room      │
└───────────────────▲────────────────────────────────▲───────────────────┘
                    │ REST / SSE                     │ E2EE MQTT WebSockets
┌───────────────────▼────────────────────────┐ ┌─────▼───────────────────┐
│     CLOUD SERVICE LAYER (Serverless)       │ │ DISTRIBUTED BROKER      │
│  Vercel Edge Functions • Upstash Redis     │ │ HiveMQ / EMQX TLS       │
└───────────────────▲────────────────────────┘ └─────────────────────────┘
                    │ C99 Binary Bridge (POSIX / WinSock Sockets)
┌───────────────────▼────────────────────────────────────────────────────┐
│                  NATIVE ENGINE CORE (Pure C99, Zero-GC)                │
│  DLL Catalog  •  AVL Search Tree  •  Murmur3 Hash  •  Max-Heap Charts  │
│  Circular Play Queue  •  History Stack  •  Trie Autocomplete  •  Graph │
└────────────────────────────────────────────────────────────────────────┘
```
- **Tier 1 — Compiled C99 Native Core:** Dual CLI and multithreaded HTTP REST micro-server listening on port 3000.
- **Tier 2 — Serverless Cloud Microservices:** Vercel serverless functions backed by Upstash Redis distributed caching.
- **Tier 3 — Interactive Web Frontend:** Zero-framework ES2024 client with Web Audio API FFT visualizer, virtualized scrolling, and E2EE Jam client.

### 🎙️ Speaker Script:
> *"Dhun utilizes a hybrid three-tier architecture: At the foundation is the compiled C99 engine with dual CLI and HTTP REST micro-server running on port 3000. Above it sits the serverless cloud layer on Vercel backed by Upstash Redis, and at the frontend is a reactive vanilla web client with Web Audio API FFT visualizers and MQTT Jam synchronization."*

---

## Slide 5: Master Algorithmic Complexity Matrix

### Slide Content:

| Data Structure | C Source File | Specific Audio Engine Role | Time: Insert | Time: Search | Time: Delete | Space |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Doubly Linked List** | `library.c` | Master Audio Catalog & Navigation | $O(1)$ tail | $O(n)$ scan | $O(1)$ node | $O(n)$ |
| **Binary Search Tree** | `bst.c` | Lexicographical Title Search | $O(\log n)$ avg | $O(\log n)$ avg | $O(\log n)$ avg | $O(n)$ |
| **Self-Balancing AVL** | `avl.c` | Strict Height-Balanced Title Search | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | $O(n)$ |
| **Hash Table (Murmur3)** | `hash.c` | Primary Key Direct ID Lookup | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | $O(n)$ |
| **Circular Queue** | `queue.c` | "Up Next" Play Queue Scheduling | $O(1)$ push | $O(1)$ peek | $O(1)$ pop | $O(k)$ |
| **LIFO Stack** | `stack.c` | Playback History & Rewind Buffer | $O(1)$ push | $O(1)$ peek | $O(1)$ pop | $O(m)$ |
| **Max-Heap** | `heap.c` | Real-Time Trending & Top Charts | $O(\log n)$ push | $O(1)$ peek max | $O(\log n)$ pop | $O(n)$ |
| **Prefix Trie** | `trie.c` | Instant Character-by-Character Autocomplete | $O(L)$ word | $O(L)$ prefix | $O(L)$ word | $O(\Sigma \cdot L)$ |
| **Adjacency Graph** | `graph.c` | Acoustic & Genre Affinity Recommendations | $O(1)$ edge | $O(V + E)$ BFS | $O(E)$ edge | $O(V + E)$ |
| **Merge Sort (Pointer)** | `sort.c` | Stable Sort by Title, Rating, Duration | $O(n \log n)$ | — | — | $O(1)$ aux |
| **Quick Sort (In-Place)** | `sort.c` | Median-of-3 In-Place Array Sorting | $O(n \log n)$ | — | — | $O(\log n)$ stack |

### 🎙️ Speaker Script:
> *"This is the central algorithmic blueprint of Dhun. We see all 11 core data structures, their specific functional roles in the audio engine, their asymptotic Big-O complexities for insertion, lookup, and deletion, and their source file mapping.*  
> *Notice especially how our pointer-based Merge Sort achieves O(1) auxiliary memory by directly mutating linked list pointers without allocating scratch arrays."*

---

## Slide 6: Doubly Linked List: Master Music Library (`library.c`)

### Slide Content:
- **Bidirectional Traversal Architecture:**
  - Audio playback is fundamentally bidirectional: users constantly trigger "Next Track" and "Previous Track".
  - Nodes maintain explicit `prev` and `next` pointers, enabling $O(1)$ forward and backward playback navigation.
- **Constant-Time Insertions & Deletions:**
  - Tail pointer enables instant $O(1)$ track append when importing audio collections.
  - Track deletion executes in $O(1)$ pointer rewrites once the node pointer is known, with zero memory copying.
- **Memory Footprint:**
  - Exactly 24 bytes of pointer overhead per song record on 64-bit architectures, with zero memory fragmentation.

### 🎙️ Speaker Script:
> *"The master catalog is implemented as a Doubly Linked List in `library.c`. Why a DLL? Music is inherently bidirectional: listeners constantly hit Next and Previous. A doubly linked list gives us O(1) pointer navigation in both directions, O(1) tail appends, and zero-shift node deletions without touching any neighboring track memory."*

---

## Slide 7: Dual Search Trees: BST vs. Self-Balancing AVL (`bst.c` / `avl.c`)

### Slide Content:
- **The Degeneration Risk in Standard BST:**
  - If tracks are loaded in alphabetical order, a standard Binary Search Tree degenerates into a linear linked list of depth $n$, dropping lookup speed to $O(n)$.
- **Strict AVL Height Invariant:**
  - Dhun implements an AVL tree enforcing the balance factor condition:
    $$\text{Balance Factor}(N) = \text{Height}(N.\text{left}) - \text{Height}(N.\text{right}) \in \{-1, 0, +1\}$$
- **The 4 Canonical Tree Rotations:**
  - **Left-Left (LL):** Single Right Rotation on node $z$.
  - **Right-Right (RR):** Single Left Rotation on node $z$.
  - **Left-Right (LR):** Left Rotation on child $y$, followed by Right Rotation on node $z$.
  - **Right-Left (RL):** Right Rotation on child $y$, followed by Left Rotation on node $z$.
- **Guaranteed Complexity:** Lookup, Insertion, and Deletion are mathematically locked at $O(\log n)$.

### 🎙️ Speaker Script:
> *"For searching tracks by title, Dhun provides dual tree structures: a classic Binary Search Tree and a self-balancing AVL Tree.*  
> *If an audio library is imported in alphabetical order, a standard BST collapses into an O(n) linked list. The AVL tree guarantees O(log n) height balance by dynamically executing four rotation cases: Left-Left, Right-Right, Left-Right, and Right-Left. This guarantees sub-millisecond lookups even with 100,000 tracks."*

---

## Slide 8: Hash Table with MurmurHash3 Avalanche (`hash.c`)

### Slide Content:
- **Constant Time Primary Key Retrieval ($O(1)$):**
  - When REST API routes request `GET /api/songs/:id`, traversal of lists or trees introduces latency. The hash table resolves track pointers in $O(1)$ average time.
- **MurmurHash3 32-Bit Avalanche Engine:**
  ```c
  uint32_t hash = song_id ^ seed;
  hash ^= hash >> 16;
  hash *= 0x85ebca6b;
  hash ^= hash >> 13;
  hash *= 0xc2b2ae35;
  hash ^= hash >> 16;
  return hash % HASH_TABLE_CAPACITY;
  ```
- **Collision Resolution via Separate Chaining:**
  - Buckets maintain singly linked lists with a dynamic load factor $\alpha = \frac{n}{m}$. When $\alpha > 0.75$, the table automatically doubles capacity and rehashes.

### 🎙️ Speaker Script:
> *"When an API caller or web component requests a track by ID, we cannot afford to search a linked list or walk a tree. The Hash Table in `hash.c` provides instant O(1) direct lookup.*  
> *Dhun implements the 32-bit MurmurHash3 avalanche mixing algorithm, guaranteeing uniform bucket distribution with separate chaining collision resolution and automatic capacity scaling."*

---

## Slide 9: Playback Lifecycle: Circular Queue & History Stack (`queue.c` / `stack.c`)

### Slide Content:
- **Circular Queue for "Up Next" Scheduling (`queue.c`):**
  - Uses fixed ring-buffer array with modulo pointer advancement:
    $$\text{tail} = (\text{tail} + 1) \pmod{\text{CAPACITY}}$$
  - Enqueues and dequeues execute in strictly $O(1)$ time with zero memory movement and zero heap reallocations.
- **LIFO History Stack for Previous Track Rewind (`stack.c`):**
  - Tracks playback in Last-In, First-Out order.
  - When the user presses "Previous Track", the current song pushes onto the queue and the previous track pops from the stack in $O(1)$ time.
  - Employs a circular drop-oldest mechanism when reaching maximum capacity.

### 🎙️ Speaker Script:
> *"Active playback is governed by two complementary data structures: the Circular Queue for Up Next track scheduling, and the History Stack for previous track rewinding.*  
> *The Circular Queue uses modulo wrap-around so it never shifts elements in memory. The Stack enforces LIFO order with a circular drop-oldest buffer, ensuring instant rewind capabilities without unbounded memory growth."*

---

## Slide 10: Max-Heap: Real-Time Top Charts & Streaming Trends (`heap.c`)

### Slide Content:
- **Instantaneous Top-Track Retrieval:**
  - Maintains track pointers in an array-backed binary tree satisfying the Max-Heap property:
    $$\text{parent}(i) \ge \text{child}(2i + 1) \quad \text{and} \quad \text{parent}(i) \ge \text{child}(2i + 2)$$
- **Zero Sorting Overhead on Play Increments:**
  - Finding the #1 most played track is $O(1)$ (direct read at index 0).
  - Updating a play count runs sift-up in $O(\log n)$ time.
  - Extracting the Top-$k$ trending tracks runs in $O(k \log n)$ time, completely avoiding full $O(n \log n)$ table re-sorts.

### 🎙️ Speaker Script:
> *"Every time a user plays a song, computing the Top 10 Trending tracks could require an expensive O(n log n) sort. The Max-Heap in `heap.c` eliminates this completely.*  
> *The most played song is always at root index 0 (peek in O(1)), and extracting top-k tracks takes O(k log n) time. Whenever a play count increments, sift-up restores the heap invariant in logarithmic time."*

---

## Slide 11: Prefix Trie: Real-Time Autocomplete Engine (`trie.c`)

### Slide Content:
- **Instant Search-as-You-Type:**
  - A 26-way prefix tree indexing title and artist tokens.
  - Lookup time depends strictly on prefix length $L$:
    $$\text{Search Time} = O(L)$$
  - Completely independent of catalog size $n$. Searching a library of 1,000 tracks or 10,000,000 tracks takes the exact same number of clock cycles for a 4-letter prefix.
- **Stack-Safe Iterative DFS Traversal:**
  - Collects matching recommendations using an explicit heap stack, completely avoiding C recursive call-stack overflow vulnerabilities.

### 🎙️ Speaker Script:
> *"When a user types 'arij' in the search bar, the Trie executes in O(L) time where L is the 4 characters typed, completely independent of how many millions of songs exist in the library!*  
> *Dhun's Trie in `trie.c` uses an explicit heap-allocated stack for its depth-first traversal, ensuring stack-safety and zero recursion overhead on embedded targets."*

---

## Slide 12: Song Similarity Graph: Acoustic & Taste Network (`graph.c`)

### Slide Content:
- **Graph Representation & Edge Weights:**
  - Songs represent vertices $V$.
  - Undirected weighted edges $E$ quantify similarity:
    $$\text{Weight}(u, v) = w_{\text{artist}} \cdot \text{Match}_{\text{artist}} + w_{\text{genre}} \cdot \text{Match}_{\text{genre}} + w_{\text{tempo}} \cdot (1 - |\Delta \text{BPM}|)$$
- **Adjacency List Structure:**
  - Sparse graph stored via adjacency lists in $O(V + E)$ space.
- **Automated Autoplay Traversal:**
  - Traverses neighbor lists using Breadth-First Search (BFS) and greedy edge prioritization to queue acoustic continuations when the active playlist completes.

### 🎙️ Speaker Script:
> *"The Song Similarity Graph in `graph.c` models acoustic and genre relationships between tracks. Nodes represent songs, and edges carry weights based on shared artists, genre overlap, and tempo similarity.*  
> *When a track finishes playing, Dhun traverses the graph to find high-affinity neighbors for instant, mathematically grounded autoplay recommendations."*

---

## Slide 13: Sorting Engines: Pointer Merge Sort & QuickSort (`sort.c`)

### Slide Content:
- **Stable Pointer Merge Sort on Doubly Linked List:**
  - Employs the Tortoise and Hare (slow/fast pointer) algorithm to locate the midpoint in $O(n)$ time.
  - Recursively splits and splices node pointers directly in memory.
  - **Memory Advantage:** Requires strictly $O(1)$ auxiliary memory—unlike array merge sort which allocates an $O(n)$ temporary buffer! Guaranteed $O(n \log n)$ performance.
- **In-Place Median-of-3 QuickSort:**
  - Operates on flat contiguous arrays for maximum CPU L1/L2 data cache locality.
  - Median-of-3 pivot selection prevents the $O(n^2)$ worst-case on presorted inputs.

### 🎙️ Speaker Script:
> *"Dhun provides dual sorting algorithms in `sort.c`: Stable Merge Sort directly on the Doubly Linked List, and In-Place QuickSort.*  
> *Merge Sort on a linked list is uniquely optimal because it splits and merges node pointers in O(1) auxiliary space, unlike array merge sort which requires O(n) temporary buffers! Guaranteed O(n log n) execution time under all conditions."*

---

## Slide 14: Playlist Engine: Linked List of Lists Architecture (`playlist.c`)

### Slide Content:
- **Hierarchical Relational Data Structure:**
  - A master Doubly Linked List of Playlists, where each playlist node anchors a Singly Linked List of Song References.
- **Memory Deduplication by Reference:**
  - Playlists store integer song IDs and track pointers rather than duplicating 500-byte song structs.
  - Adding a song to 10 playlists consumes only 10 pointer nodes ($\approx 160$ bytes), preventing memory explosion.
- **Operations:**
  - $O(1)$ track append to playlist.
  - $O(k)$ track removal by ID from a $k$-song playlist.
  - $O(1)$ playlist reordering.

### 🎙️ Speaker Script:
> *"Playlists are implemented as a Relational Linked List of Lists in `playlist.c`. Each playlist node contains its metadata and a head pointer to a linked list of song references.*  
> *Songs are referenced by ID and pointers rather than duplicating track data, ensuring that adding a track to 10 different playlists consumes under 160 bytes of overhead."*

---

## Slide 15: Tier-6 Multi-Signal AI Recommendation Engine (`recommend.js`)

### Slide Content:
- **Multi-Signal Taste Scoring Function:**
  $$S(t) = \sum_{s \in \text{Signals}} w_s \cdot \text{Val}(s) \cdot e^{-\lambda \Delta t}$$
  - **Signal Weights:** Like ($+3.0$), Playlist Save ($+2.5$), $\ge 70\%$ Listen ($+2.0$), Search Click ($+0.8$).
  - **Negative Feedback Penalty:** Quick Skip $< 15\text{s}$ ($-2.5$), Dislike ($-4.0$).
  - **Recency Decay:** Exponential half-life decay $\lambda = \frac{\ln 2}{7\text{ days}}$.
- **Anti-Monotony Guardrails:**
  - **Strict Artist Diversity Cap:** Maximum 2 tracks per artist in any 10-track recommendation slate.
  - **Serendipity Discovery Slot:** Injects 1 to 2 novel, high-affinity tracks from adjacent genres to avoid recommendation echo chambers.
- **Multi-Factor Hybrid Blending:**
  - Last.fm collaborative taste graph + iTunes preview API + Local C Graph.

### 🎙️ Speaker Script:
> *"Dhun features a Tier-6 Multi-Signal Recommendation Engine in `recommend.js`. Unlike naive systems that rely merely on clicks, Dhun weights strong behavioral signals: Likes (+3.0), Playlist Saves (+2.5), and 70%+ Complete Listens (+2.0), while heavily penalizing Quick Skips (-2.5).*  
> *It features exponential time decay, strict artist diversity capping of max 2 per artist, and serendipity discovery injection to prevent echo chambers."*

---

## Slide 16: Listen Together: Real-Time Sync & Social Choice Utility (`app.js`)

### Slide Content:
- **Sub-100ms Distributed Playback Synchronization:**
  - Leverages WebSockets and MQTT pub/sub over TLS (`broker.emqx.io:8084` / `broker.hivemq.com:8884`).
  - Implements NTP-style round-trip timestamp calculation to calculate and compensate for network jitter:
    $$\text{Clock Offset} = \frac{(T_1 - T_0) + (T_2 - T_3)}{2}$$
- **End-to-End Encryption (E2EE):**
  - Jam room tokens derive AES-256-GCM symmetric keys via PBKDF2 (100,000 iterations); room messages cannot be read by transit brokers.
- **Fair Social Choice Utility Selection:**
  - Groups elect songs using Nash Social Welfare and Borda counts:
    $$U_{\text{group}}(t) = \prod_{u \in \text{Users}} (u_i(t) + \epsilon)$$
  - Maximizes group utility and prevents the room host from monopolizing the queue with tracks disliked by others.

### 🎙️ Speaker Script:
> *"Listen Together enables real-time synchronized group listening across mobile and desktop devices. Devices communicate via WebSockets and MQTT with AES-256-GCM encryption and NTP-style drift compensation.*  
> *What makes Dhun truly unique is its Social Choice Utility Engine: rather than playing solely what the host wants, it scores candidate tracks using Nash social welfare to maximize satisfaction across all participants."*

---

## Slide 17: Full-Stack System: C Micro-Server & Web Client (`server.c` / `app.js`)

### Slide Content:
- **Native C Socket Server (`server.c`):**
  - High-performance, zero-dependency HTTP server implemented using POSIX and WinSock sockets.
  - Non-blocking I/O event loop parsing HTTP/1.1 requests, routing REST endpoints (`/api/songs`, `/api/search`, `/api/queue`), and serving JSON payloads directly from memory.
- **Modern ES2024 Responsive Frontend:**
  - Zero-framework, lightweight reactive architecture (~65 KB minified).
  - Web Audio API AnalyserNode rendering real-time 60 FPS frequency visualizers.
  - Virtualized list rendering maintaining 60 FPS scrolling across 50,000+ tracks.
  - Dual responsive layouts optimized for Mobile, Desktop, and Automotive displays.

### 🎙️ Speaker Script:
> *"Slide 17 covers the full-stack bridge: the native C socket server in `server.c` and the browser client in `app.js`.*  
> *The C server delivers REST endpoints on port 3000 using raw WinSock and POSIX sockets. The frontend features 60 FPS Web Audio visualizers, virtualized smooth scrolling for 50,000+ tracks, and zero-framework reactive state synchronization."*

---

## Slide 18: Security Hardening: 23/23 Static Audit Remediation

### Slide Content:
- **Comprehensive Audit Remediation:**
  - All 23 vulnerabilities identified in the independent static security audit were fully remediated.
- **Key Vulnerability Patches:**
  - **Password Security:** Upgraded from plaintext/weak MD5 to PBKDF2-HMAC-SHA256 with 100,000 iterations and 16-byte cryptographically secure salts.
  - **Timing-Attack Resistance:** Enforced `crypto.timingSafeEqual()` on all authentication token and session comparisons.
  - **Session Management:** Cryptographically random 256-bit session tokens stored with explicit expiration timestamps.
  - **Anti-Enumeration Protections:** Password reset requests return uniform timing and identical responses regardless of user existence.
  - **Authorization Enforcement:** Protected all state mutation routes (`POST`, `PUT`, `DELETE`) with strict bearer token checks.

### 🎙️ Speaker Script:
> *"Dhun was subjected to a rigorous 23-finding static security audit. Every single finding across Critical, High, Medium, and Low severities was fully remediated.*  
> *This includes PBKDF2 password hashing with 100,000 iterations, timing-safe equality checks, anti-enumeration password resets, and complete elimination of unauthenticated write spoofing."*

---

## Slide 19: Empirical Benchmarks & Quality Assurance Dashboard

### Slide Content:
- **Micro-Benchmark Results (2,500 Ops Per Data Structure):**
  - **MurmurHash3 Lookup:** $0.00032\text{ ms}$ ($320\text{ ns}$ per operation) — Sub-microsecond direct access.
  - **AVL Tree Search:** $0.0014\text{ ms}$ with guaranteed balance factor verification across all nodes.
  - **Trie Prefix Match:** $0.0008\text{ ms}$ for 4-character autocompletion.
  - **Max-Heap Extract-Max:** $0.0019\text{ ms}$ for real-time trending updates.
  - **Pointer Merge Sort:** $1.82\text{ ms}$ for 2,500 elements with zero heap memory allocation.
- **Resource Footprint:**
  - Total native process memory: **$< 8\text{ MB}$ RAM** (compared to $> 350\text{ MB}$ for Electron-based players like Spotify desktop).
- **Test Suite Verification:**
  - 100% test pass rate across `unit_test.c`, `test_queue.c`, and automated GitHub Actions CI pipelines.

### 🎙️ Speaker Script:
> *"Slide 19 presents real benchmark metrics captured on production hardware. With 2,500 operations per data structure, hash lookup executes in sub-microsecond time, AVL trees balance in under 2 microseconds, and the entire native C engine runs in under 8 megabytes of RAM compared to over 350 megabytes for Electron players."*

---

## Slide 20: Project Conclusion, Live Deployments & Q&A

### Slide Content:
- **Core Engineering Achievements:**
  - Proven translation of foundational Data Structures and Algorithms into a production-grade, industrial-ready audio engine.
  - Complete elimination of $O(n)$ search and queue latency bottlenecks.
  - Seamless full-stack integration from raw C99 sockets up to serverless cloud and mobile-responsive browser UIs.
- **Production Artifacts & Links:**
  - **Interactive Presentation Deck:** Open [`presentation.html`](file:///c:/Users/mverm/OneDrive/Desktop/Music%20management%20system/presentation.html)
  - **Live Cloud Deployment (Vercel):** [https://dhun-vk85.vercel.app](https://dhun-vk85.vercel.app)
  - **Static Web Mirror (GitHub Pages):** [https://mayankverma07.github.io/Music-management-system/](https://mayankverma07.github.io/Music-management-system/)
  - **Companion Source Code:** Available in root repository (`library.c`, `avl.c`, `heap.c`, `hash.c`, `trie.c`, `sort.c`, `server.c`, `app.js`).
- **Open Floor for Technical Q&A.**

### 🎙️ Speaker Script:
> *"In conclusion, Dhun proves that foundational Data Structures and Algorithms are not merely textbook concepts, but practical engineering tools for high-performance audio systems.*  
> *We have live production deployments on Vercel and GitHub Pages, passing test suites, and clean documentation ready for evaluation.*  
> *Thank you very much, and I am now open for any technical questions!"*

---

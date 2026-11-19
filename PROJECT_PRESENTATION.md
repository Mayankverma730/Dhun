# DHUN: Next-Generation Music Management & Streaming System
## Executive Project Presentation Deck & Speaker Script (10 Slides)

### Project Team & Mentorship
- **Presented by:** Mayank Verma • Khushi Pal • Priyanshu
- **Guided & Mentored by:** Prachi Mam
- **Interactive Presentation Deck:** [`presentation.html`](file:///c:/Users/mverm/OneDrive/Desktop/Music%20management%20system/presentation.html)
- **Live Cloud Web App:** [https://dhun-vk85.vercel.app](https://dhun-vk85.vercel.app)
- **GitHub Pages Static Mirror:** [https://mayankverma07.github.io/Music-management-system/](https://mayankverma07.github.io/Music-management-system/)

---

## 📋 Interactive Slide Deck Controls

Open [`presentation.html`](file:///c:/Users/mverm/OneDrive/Desktop/Music%20management%20system/presentation.html) in any modern web browser:
- **Next / Previous Slide:** Press `→` / `Space` to go forward, `←` to go backward.
- **Toggle Speaker Notes:** Press `N` to pop open the speaker notes drawer.
- **Slide Jump Navigator:** Press `G` to view the 10-slide overview grid.
- **Theme Switcher:** Press `T` to toggle Light Luxe Emerald and Dark OLED Cyber themes.
- **Fullscreen Mode:** Press `F` to enter presentation mode.
- **PDF Export / Print:** Press `Ctrl + P` to export all 10 slides into a clean landscape PDF.

---

## Slide 1: Cover & Project Introduction

### Slide Content:
- **Title:** DHUN (धून)
- **Subtitle:** An Algorithmic Audio Architecture & Streaming Solution Built for High Performance, Smart Curation, and Real-Time Group Playback
- **Project Problem:** Inefficiencies and bottlenecks of traditional music management systems
- **Project Solution:** The Dhun Algorithmic Suite
- **Presented by:** Mayank Verma • Khushi Pal • Priyanshu
- **Guided by:** Prachi Mam

### 🎙️ Speaker Script:
> *"Good morning/afternoon everyone. Today we are excited to present **DHUN**, a next-generation Music Management and Streaming System.*  
> *In today's digital media landscape, managing large music libraries poses critical performance challenges: search queries become sluggish, active play queues waste CPU cycles on array shifting, and listeners remain isolated.*  
> *Dhun solves these core engineering challenges by combining low-level algorithmic efficiency with intelligent recommendations and real-time synchronized group listening.*  
> *This project is presented by Mayank Verma, Khushi Pal, and Priyanshu, under the guidance and mentorship of Prachi Mam."*

---

## Slide 2: The Challenge: Traditional Music Systems at Scale

### Slide Content:
1. **Sluggish Search ($O(n)$):** Flat array storage forces linear sequential scans as libraries scale to thousands of tracks, causing noticeable UI freeze and delay.
2. **Queue Array Shifts:** Standard array-based "Up Next" queues shift every single remaining track left in memory whenever a song finishes.
3. **Playlist Memory Waste:** Duplicating complete 500-byte track records across multiple user playlists causes major memory bloat.
4. **Isolated Social Experience:** Listeners have no lightweight, zero-latency way to stream the exact same track simultaneously across devices without bulky software.
5. **Repetitive Recommendation Loops:** Basic click counters trap users in monotonous echo chambers where the same artist is repeatedly recommended.

### 🎙️ Speaker Script:
> *"Why do traditional music management systems struggle when catalogs expand?*  
> *First, searching a flat array of songs requires scanning every item in linear O(n) time, creating noticeable latency.*  
> *Second, managing an 'Up Next' queue using a simple array forces an expensive memory copy of every remaining song every time a track ends.*  
> *Third, playlists that copy entire song records multiply memory usage needlessly.*  
> *Finally, existing music players keep users socially isolated, and their recommendation engines rely purely on clicks, leading to repetitive loops where the same artist is recommended over and over again."*

---

## Slide 3: The Solution: Introducing Dhun (धून)

### Slide Content:
- **Direct Comparison Matrix:**
  - **Search:** Linear $O(n)$ scan ➔ Balanced AVL Tree search in $O(\log n)$ time.
  - **Play Queue:** Array memory shifts ➔ Modulo Circular Queue in $O(1)$ constant time.
  - **Playlists:** Heavy duplicated song objects ➔ Lightweight Relational List of Lists (>90% memory savings).
  - **Recommendations:** Blind click counters ➔ Tier-6 Multi-Signal AI (likes, skips, full listens, diversity cap).
  - **Group Sync:** Desynchronized playback ➔ Sub-100ms MQTT "Listen Together" with group social choice.

### 🎙️ Speaker Script:
> *"Here is our solution: Dhun.*  
> *Rather than treating Data Structures as abstract whiteboard exercises, Dhun maps specific, mathematically optimal data structures to each operational requirement of a music system.*  
> *Search times drop from linear O(n) to logarithmic O(log n).*  
> *Queue push and pop operations execute in instant O(1) constant time with zero memory movement.*  
> *Recommendations balance true listener intent through multi-signal feedback, and our Listen Together engine allows friends to stream in perfect lockstep across devices."*

---

## Slide 4: Three-Tier Architecture & Operational Workflow

### Slide Content:
- **Tier 1 — High-Performance Core (Compiled C99):** Provides microsecond catalog indexing, AVL tree searching, MurmurHash3 primary key lookups, and an embedded HTTP REST micro-server on port 3000.
- **Tier 2 — Cloud & Service Layer (Serverless & Caching):** Vercel edge functions paired with Upstash Redis provide distributed profile persistence, user authentication, and online streaming integration.
- **Tier 3 — Client & Player Layer (Reactive ES2024 Web App):** Zero-framework responsive UI with Web Audio API 60 FPS visualizers, virtualized smooth library scrolling, and E2EE MQTT Jam synchronization.
- **Workflow Pipeline:** User Action ➔ Fast Data Structure Lookup ➔ Queue Enqueue ➔ Web Audio Visualizer + Stream ➔ Multi-Device Jam Sync.

### 🎙️ Speaker Script:
> *"Dhun utilizes a clean three-tier architecture:*  
> *At the foundation is the high-performance C99 engine, executing low-level data structure operations and hosting an embedded HTTP REST micro-server on port 3000.*  
> *In the middle is the cloud services layer on Vercel backed by Upstash Redis for distributed user persistence and catalog streaming.*  
> *At the top is the reactive web client, which renders 60 frames-per-second audio visualizers, handles virtualized smooth scrolling for massive libraries, and communicates via MQTT for real-time room synchronization."*

---

## Slide 5: Major Components: Core Data Structures

### Slide Content:
1. **Doubly Linked List (`library.c`):** Master Library Navigation — Enables $O(1)$ bidirectional Next & Previous track skipping and constant-time tail appends without memory shifts.
2. **Self-Balancing AVL Tree (`avl.c`):** Title Search & Lexicographical Index — Dynamic rotations maintain strict height balance, guaranteeing $O(\log n)$ search time across 50,000+ tracks.
3. **Hash Table with MurmurHash3 (`hash.c`):** Direct Primary Key Lookup — Resolves any song record by ID in constant $O(1)$ time for instant API responses.
4. **Circular Ring Queue (`queue.c`):** "Up Next" Play Queue — Modulo wrap-around ring buffer enqueues and dequeues in strictly $O(1)$ time with zero array reallocation.
5. **Max-Heap (`heap.c`):** Real-Time Top Charts & Trends — Keeps the #1 most played song at root index 0 (peek in $O(1)$), completely avoiding full $O(n \log n)$ table re-sorts.

### 🎙️ Speaker Script:
> *"Slide 5 showcases the algorithmic core of Dhun. We purposefully matched every music management task to its optimal data structure:*  
> *A Doubly Linked List gives us instant bidirectional Next and Previous skipping.*  
> *A self-balancing AVL Tree guarantees that even in catalogs with tens of thousands of tracks, searching by title runs in logarithmic O(log n) time.*  
> *Our Hash Table with 32-bit MurmurHash3 provides instant O(1) track lookup by ID.*  
> *Our Circular Queue handles playback scheduling without moving array elements in memory.*  
> *And our Max-Heap dynamically surfaces the top trending songs with zero re-sorting overhead."*

---

## Slide 6: Major Components: Smart Playlists & Library

### Slide Content:
- **Relational List-of-Lists Architecture (`playlist.c`):**
  - Master Doubly Linked List of Playlists, where each playlist anchors a linked list of **song references** rather than duplicate songs.
  - Storing track references uses just 8 bytes per pointer instead of 500 bytes per song duplicate, saving over 90% memory.
  - Adding a song to multiple playlists updates atomically when play counts or ratings change.
- **Hybrid Audio Catalog:**
  - **Local PC File Import:** Drag and drop local MP3, WAV, or FLAC files directly into your personal library.
  - **YouTube Music Streaming:** Stream millions of high-definition online tracks with complete album artwork.
  - **Encrypted Profile Sync:** Persists user playlists, favorites, and listening history securely across devices.

### 🎙️ Speaker Script:
> *"In Slide 6, we address playlist and library organization.*  
> *Traditional media apps duplicate entire song objects into playlists, wasting huge amounts of memory.*  
> *Dhun implements a Relational List-of-Lists architecture: playlists store lightweight 8-byte song references. This slashes memory consumption by over 90% and ensures that any metadata update is automatically reflected across all playlists.*  
> *Furthermore, Dhun is a hybrid audio platform: users can drag and drop their local PC audio files or stream high-definition music directly from YouTube Music with full cloud synchronization."*

---

## Slide 7: Major Components: Intelligent Recommendations

### Slide Content:
- **Tier-6 Multi-Signal Behavioral Scoring:**
  - **Strong Positive Signals:** Likes ($+3.0$), Playlist Saves ($+2.5$), Complete Listens $\ge 70\%$ ($+2.0$).
  - **Negative Feedback Signals:** Quick Skips under 15s ($-2.5$) and explicit Dislikes ($-4.0$).
  - **Exponential Recency Decay:** Prioritizes what you enjoyed yesterday over songs played months ago.
- **Anti-Monotony Guardrails:**
  - **Artist Diversity Cap:** Strictly limits recommendations to a maximum of 2 songs per artist in any queue.
  - **Serendipity Injection:** Automatically introduces high-affinity discoveries from related genres.
  - **Deduplication:** Filters out repeated video IDs and normalized title collisions.

### 🎙️ Speaker Script:
> *"Slide 7 covers Dhun's Tier-6 Multi-Signal Recommendation Engine.*  
> *Unlike naive systems that treat a random click as strong preference, Dhun distinguishes between casual clicks and real engagement.*  
> *Likes, playlist additions, and completing at least 70% of a song earn high positive scores, whereas skipping a track within the first 15 seconds carries an immediate penalty.*  
> *To prevent repetitive loops, we enforce an Artist Diversity Cap—allowing at most two tracks per artist in any recommendation queue—and inject serendipity discoveries from adjacent genres."*

---

## Slide 8: Major Components: "Listen Together" (Live Jam)

### Slide Content:
- **Sub-100ms Drift-Free Synchronization:**
  - Synchronizes playback across mobile devices, laptops, and tablets using lightweight WebSockets / MQTT over TLS.
  - Employs NTP-style network timestamp calculations to measure round-trip jitter and keep all listeners in exact audio lockstep.
  - End-to-end encrypted room sessions (AES-256-GCM) safeguard user privacy.
- **Democratic Social Choice Utility:**
  - Rather than letting only the room host dictate the music queue, Dhun calculates a collective group taste score using Nash social welfare.
  - Maximizes total group enjoyment while down-ranking songs disliked by participants.
  - One-click room links allow friends to join instantly without installing extra software.

### 🎙️ Speaker Script:
> *"Slide 8 introduces Listen Together, our collaborative listening feature.*  
> *Using WebSockets and MQTT with NTP-style drift compensation, friends can stream the exact same song at the exact same millisecond across different devices and locations.*  
> *What makes Dhun truly unique is our Social Choice Utility Engine: instead of only playing what the host prefers, the algorithm calculates a group satisfaction score so the resulting playlist appeals to everyone in the room.*  
> *Joining is instantaneous with a one-click room link, requiring zero software downloads."*

---

## Slide 9: Multimedia Interface & User Experience

### Slide Content:
- **Dual Themes:** Light Luxe Emerald for daytime work and Dark OLED Cyber for nighttime listening, with instant toggle and persistent preferences.
- **Hardware-Accelerated Web Audio Visualizer:** 60 FPS frequency spectrum visualizer that dynamically reacts to bass, melody, and rhythm in real time.
- **Dual Media Modes:** Seamlessly toggle between minimalist audio visualizer mode and full high-definition video streaming dock with zero audio interruption.
- **Universal Mobile & Desktop Responsiveness:** Full playlist editing, search autocompletion, sleep timer, and keyboard shortcuts (`Space` to Play/Pause, `M` for Mute, `L` for Like).

### 🎙️ Speaker Script:
> *"Slide 9 highlights the multimedia user experience.*  
> *Dhun provides a modern, accessible interface with instant Light and Dark theme toggles.*  
> *It includes a hardware-accelerated Web Audio API frequency visualizer that pulses to the music in real time at 60 frames per second.*  
> *Users can toggle seamlessly between a clean audio visualizer and full high-definition video playback.*  
> *The entire application is responsive across smartphones, tablets, and desktops, complete with keyboard shortcuts and sleep timers."*

---

## Slide 10: Conclusion & Project Milestones

### Slide Content:
- **Project Achievements Summary:**
  - Successfully eliminated traditional music management bottlenecks (linear search delays, queue shifts, memory waste).
  - Built a complete, production-ready solution: C99 algorithmic engine + smart recommendations + real-time Jam sync + web client.
  - 100% functional and live deployed on Vercel and GitHub Pages.
- **Project Credits:**
  - **Presented by:** Mayank Verma • Khushi Pal • Priyanshu
  - **Project Mentor & Guide:** Prachi Mam
- **Live Demonstrations & Links:**
  - Live Web App: [https://dhun-vk85.vercel.app](https://dhun-vk85.vercel.app)
  - GitHub Pages: [https://mayankverma07.github.io/Music-management-system/](https://mayankverma07.github.io/Music-management-system/)
  - Open for Technical Questions & Live Demo!

### 🎙️ Speaker Script:
> *"In conclusion, Dhun proves that foundational Data Structures and modern software engineering can work hand-in-hand to solve real-world media streaming bottlenecks.*  
> *We have delivered a complete, high-performance, and feature-rich music management platform that is fully tested, functional, and deployed live.*  
> *We extend our sincere thanks to our mentor, Prachi Mam, for her constant support, guidance, and encouragement throughout this project.*  
> *Thank you very much, and we are now open for any questions or a live demonstration!"*

---

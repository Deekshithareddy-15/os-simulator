# OS Simulator Project - Interview Cheat Sheet

## Project Summary (For Resume)
**Linux-Inspired Process Scheduler & Memory Management Simulator (C++, Multithreading)**
*   Designed and implemented a modular **Operating System simulator** in C++17 to demonstrate core kernel concepts.
*   Developed CPU scheduling algorithms including **FCFS**, **SJF**, **Round Robin**, and **SRTF (Preemptive)** with detailed performance metrics (Turnaround/Waiting Time).
*   Simulated Memory Management Units (MMU) with **FIFO**, **LRU** (using Hash Map + Linked List), and **Optimal** page replacement policies.
*   Engineered a **multithreaded architecture** using `pthreads` to execute Scheduling and Memory modules concurrently, protected by mutex locks to ensure race_free I/O.
*   Implemented **Banker’s Algorithm** for Deadlock Avoidance, ensuring safe resource allocation states.
*   Built a custom **File Parser** for dynamic simulation configuration, decoupling logic from test data.

---

## Technical Deep Dive (Q&A Prep)

### Q: Why did you use C++?
**A:** C++ provides the low-level memory control and performance required for system simulations. I used **RAII** (via `std::unique_ptr`) to manage resource lifecycles automatically and avoid memory leaks.

### Q: How did you handle Concurrency?
**A:** I used the POSIX Threads (`pthread`) library.
*   **Race Conditions:** The standard output (`cout`) is a shared resource. I protected it with a `pthread_mutex_t` to prevent "interleaved" or garbled output when multiple threads print simultaneously.
*   **Thread Lifecycle:** Threads are spawned in `main()` and joined at the end to ensure the simulation completes before the process exits.

### Q: Explain your LRU Implementation.
**A:** A naive LRU is O(N). I optimized it to **O(1)** using a Hash Map (`unordered_map`) + Doubly Linked List (`std::list`).
*   **Map**: fast O(1) lookup to check if a page is in memory.
*   **List**: acts as a queue. When a page is accessed, I move it to the front. The Last element is always the LRU victim.

### Q: What was the hardest bug you solved?
**A:** *Suggestion:* "In the Round Robin scheduler, handling process arrival times correctly was tricky. If a process arrives *while* another is executing, it must be added to the queue *before* the current process is re-queued. I solved this by strictly ordering the event logic: Execute -> Check Arrivals -> Requeue."

### Q: Deadlock Avoidance vs Detection?
**A:** I implemented **Avoidance** (Banker's Algorithm). This preemptively checks if allocating resources would put the system in an 'Unsafe State' where a deadlock *might* occur. Detection would involve letting the deadlock happen and then breaking it (e.g., killing a process).

---

## Code Highlights (Show off these files)
1.  **`main.cpp`**: Shows clean thread management and entry point.
2.  **`memory/lru.cpp`**: Shows data structure knowledge (Map + List).
3.  **`scheduler/sjf.cpp`**: Shows complex logic handling (Preemption).
4.  **`deadlock/banker.cpp`**: Shows algorithmic thinking.


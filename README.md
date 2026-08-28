# xv6 Kernel Extensions — Scheduling & Memory Management

> **Systems Programming | RISC-V | C | xv6 | Kernel Development**

A systems programming project based on **xv6** that extends the kernel with advanced scheduling and memory-management capabilities.

The project extends the xv6 kernel with **advanced CPU scheduling, kernel system calls, lazy memory allocation, paging, and LRU-based memory management**, providing hands-on experience with low-level operating-system internals.

---

## 🚀 Features

### ⚙️ Advanced CPU Scheduling

Implemented and integrated two additional scheduling algorithms into the xv6 kernel:

* **Lottery Scheduling**

  * Introduced scheduling parameters such as process tickets.
  * Modified kernel scheduling logic to support probabilistic CPU allocation.
  * Extended process control structures to maintain scheduler-specific metadata.

* **Shortest Job First (SJF)**

  * Added burst-time information to processes.
  * Modified scheduling decisions based on estimated CPU burst time.
  * Implemented kernel-level process selection logic.

---

### 🔧 System Call Extensions

Extended the xv6 system-call interface to allow user programs to interact with kernel-level process and scheduling information.

Implemented functionality for:

* Retrieving **process metadata**
* Reading and configuring **scheduling parameters**
* Setting **process burst times**
* Dynamically interacting with scheduling-related kernel state

This required changes across the **system-call interface, process management, and kernel data structures**.

---

### 🧠 Lazy Memory Allocation & Paging

Implemented a **lazy memory allocation mechanism** to defer physical memory allocation until pages are actually accessed.

Key components include:

* Deferred physical page allocation
* Page-fault-driven memory handling
* Integration with xv6's virtual-memory subsystem
* Reduced unnecessary physical memory allocation

---

### ♻️ LRU-Based Page Replacement

Implemented a **Least Recently Used (LRU)** policy for managing pages under memory pressure.

The mechanism tracks page usage and selects less-recently-used pages for replacement, improving physical-memory utilization.

---

## 🏗️ Architecture

```text
                    User Programs
                          │
                          ▼
                ┌──────────────────┐
                │   System Calls   │
                └────────┬─────────┘
                         │
                         ▼
                ┌──────────────────┐
                │ Process Manager  │
                │   & Scheduler    │
                └────────┬─────────┘
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
      ┌───────────────┐     ┌────────────────┐
      │ CPU Scheduling│     │ Memory Manager │
      │ Lottery / SJF │     │ Lazy Alloc     │
      └───────────────┘     │ Paging + LRU   │
                            └────────────────┘
                                      │
                                      ▼
                              Physical Memory
```

---

## 🛠️ Technologies

| Category         | Technologies                                     |
| ---------------- | ------------------------------------------------ |
| Operating System | xv6                                              |
| Architecture     | RISC-V                                           |
| Language         | C                                                |
| Environment      | Linux / Unix                                     |
| Core Concepts    | Scheduling, System Calls, Virtual Memory, Paging |
| Memory Policy    | LRU                                              |
| Development      | Kernel-level Programming                         |

---

## 📂 Major Kernel Components

The implementation primarily involves modifications to xv6's core kernel subsystems:

```text
xv6
├── Kernel
│   ├── Process Management
│   ├── CPU Scheduler
│   ├── System Call Interface
│   ├── Virtual Memory
│   ├── Page Allocation
│   └── Page Replacement
│
└── User Programs
    └── Scheduling / Memory Tests
```

---

## 🎯 Technical Scope

The project covers:

* **Kernel-level C programming**
* Process lifecycle and scheduling
* CPU scheduling algorithms
* System-call implementation
* Virtual memory and paging
* Lazy allocation
* Page replacement policies
* RISC-V architecture
* Kernel data structures
* Debugging low-level operating-system code

---

> This repository contains experimental extensions to xv6 for exploring operating-system internals.

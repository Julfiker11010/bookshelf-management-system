# 📚 Bookshelf Management System

A simple **Bookshelf Management System** developed using the C programming language as part of the **Operating System (CSE 325)** course at East West University.

This project demonstrates fundamental Operating System concepts, particularly **multithreading, process synchronization, mutual exclusion, and semaphore-based thread coordination**. It allows users to manage a simple book inventory while demonstrating how shared resources can be accessed safely in a multithreaded environment.

## 🚀 Features

- **Add Books:** Add book titles to the inventory.
- **Display Books:** View all currently stored books.
- **Alphabetical Sorting:** Sort book titles alphabetically using a separate thread.
- **Thread Synchronization:** Use semaphores to coordinate the main thread and sorting thread.
- **Mutual Exclusion:** Use mutex locks to protect shared inventory data.
- **Input Handling:** Interactive menu-driven interface.

## 🛠️ Technologies Used

- **Programming Language:** C
- **Operating System Concepts:** Multithreading and Synchronization
- **POSIX Threads (Pthreads):** Thread creation and management
- **Mutex:** Protecting shared resources
- **Semaphore:** Synchronizing thread execution
- **Sorting Algorithm:** Bubble Sort

## 🧠 Operating System Concepts Implemented

| Concept | Implementation |
|---|---|
| Multithreading | Sorting books in a separate thread |
| Mutex Lock | Protecting shared book inventory |
| Semaphore | Signaling sorting completion |
| Critical Section | Safe access to shared data |
| Thread Coordination | Main thread waits for sorting thread |

## ⚙️ How It Works

1. The main thread displays a menu and accepts user input.
2. Users can add books to the shared inventory.
3. Users can display all available books.
4. When sorting is selected, a separate sorting thread is created.
5. The sorting thread locks the mutex and sorts the inventory alphabetically.
6. After sorting, the thread releases the mutex and signals completion using a semaphore.
7. The main thread waits until the sorting operation finishes.

## 💻 Installation and Execution

### Prerequisites

- GCC Compiler
- Linux or a POSIX-compatible environment
- POSIX Threads Library

### Compile the Program

```bash
gcc bookshelf_management_system.c -o bookshelf -pthread
```

### Run the Program

```bash
./bookshelf
```

## 📋 Application Menu

```text
--- Simple Book Inventory (OS Project) ---

1. Add Book
2. Display Books
3. Sort Books (Thread)
4. Exit

Enter choice:
```

## 📁 Project Structure

```text
Bookshelf-Management-System/
│
├── bookshelf_management_system.c
├── Book-Shelf-management-system.pdf
└── README.md
```

## 🎯 Learning Outcomes

Through this project, we gained practical experience in:

- Understanding thread creation and termination.
- Implementing mutex locks to prevent race conditions.
- Using semaphores for thread synchronization.
- Managing shared resources in concurrent environments.
- Understanding critical sections and safe concurrent execution.

## 🎓 Academic Information

- **Course:** Operating System
- **Course Code:** CSE 325
- **Section:** 11
- **Semester:** Fall 2025
- **University:** East West University

## 👥 Project Contributors

- Fahim Abrar Chowdhury
- Md Julfiker Hossain
- Md Shakil Hossain Saikat
- Khaled Habibullah

---

*This project was developed as an academic project to demonstrate practical applications of Operating System concepts using C and POSIX threads.*

# POSIX Threads, Multithreading, Mutex Semaphore and Conditions in C

## Introduction
This lab explores POSIX threads (pthreads) and multithreading in C programming. It covers thread creation, synchronization, concurrent and parallel execution, argument passing, and race conditions. Practical programs are implemented and tested using Kali Linux.

## Objectives
- Understand the concept of multithreading.
- Create threads using `pthread_create()`.
- Synchronize threads using `pthread_join()`.
- Understand concurrent and parallel execution.
- Pass arguments to threads using pointers.
- Compare sequential and parallel execution.
- Identify and understand race conditions.
- Understand how threads share memory and resources.
- Learn how `fork()` creates independent processes.
- Understand thread synchronization and race conditions.
- Protect critical sections using mutex locks.
- Manage shared resources using semaphores.
- Understand the difference between mutexes and semaphores.

## Tasks Covered

### 1. POSIX Threads and Multithreading
1. Thread Creation without Join
2. Thread Synchronization using `pthread_join()`
3. Concurrent Execution of Two Threads
4. Passing Arguments to a Thread
5. Sequential Execution
6. Parallel Execution using Two Threads
7. Performance Comparison
8. mutex semaphore 

### 2. Threading and Race Conditions
1. Bank Balance Program using Threads
2. Identifying Race Conditions
3. Log Buffer Program using Multiple Threads
4. Understanding Shared Variables
5. Understanding Read, Modify, and Write Operations
6. Difference Between Processes and Threads
7. Understanding Thread Registers, Stack, and Shared Memory

## Technologies Used
- **Programming Language:** C
- **Operating System:** Kali Linux
- **Editor:** GNU Nano
- **Compiler:** GCC
- **Library:** POSIX Threads (Pthreads)

## Compilation and Execution

Compile a C program using:

```bash
gcc filename.c -o filename -pthread
```

Run the program:

```bash
./filename
```

## Key Concepts Learned

- **Multithreading:** Running multiple threads within a single process.
- **Thread Synchronization:** Managing thread execution using `pthread_join()`.
- **Concurrency:** Multiple threads making progress during overlapping periods.
- **Parallelism:** Executing multiple tasks simultaneously.
- **Race Condition:** Occurs when threads modify shared data without synchronization.
- **fork():** Creates a separate process with its own memory space.
- **Shared Memory:** Threads share data, heap, and code but have separate stacks and registers.
- **Mutex:** Protects critical sections from simultaneous access.
- **Semaphore:** Controls access to limited shared resources.
- 
## Importance
These practical exercises help understand multithreading, race conditions, and the importance of synchronization. They also demonstrate how parallel processing improves performance, while mutexes protect shared data and semaphores manage limited resources efficiently.

## Conclusion
Through these labs, I learned how to create and manage POSIX threads, perform concurrent and parallel execution, and identify race conditions in C programs. I also understood how mutexes prevent race conditions, semaphores manage shared resources, and synchronization improves the reliability of multithreaded programs.

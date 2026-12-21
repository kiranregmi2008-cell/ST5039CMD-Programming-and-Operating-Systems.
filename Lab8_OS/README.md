# POSIX Threads and Multithreading in C

## Introduction
This lab explores POSIX threads (pthreads) in C programming. It demonstrates how to create and manage threads, synchronize their execution, pass arguments, and understand concurrent and parallel execution using Kali Linux.

## Objectives
- Understand the concept of multithreading.
- Create threads using `pthread_create()`.
- Synchronize threads using `pthread_join()`.
- Understand concurrent and parallel execution.
- Pass arguments to threads using pointers.
- Compare sequential and parallel execution.
- Analyse thread performance and CPU utilisation.

## Tasks Covered
1. Thread Creation without Join
2. Thread Synchronization using `pthread_join()`
3. Concurrent Execution of Two Threads
4. Passing Arguments to a Thread
5. Sequential Execution
6. Parallel Execution using Two Threads
7. Performance Comparison

## Technologies Used
- **Programming Language:** C
- **Operating System:** Kali Linux
- **Editor:** GNU Nano
- **Compiler:** GCC
- **Library:** POSIX Threads (Pthreads)

## Compilation and Execution

Compile a C program using:

```bash
gcc threads.c -o threads
```

Run the program:

```bash
./threads (filename)
```

## Importance
This lab provides practical knowledge of multithreading, thread synchronization, and parallel processing. It helps understand how multiple threads can improve program performance and utilise multicore processors efficiently.

## Conclusion
Through this lab, I learned how to create, manage, and synchronize POSIX threads in C. I also understood the differences between sequential, concurrent, and parallel execution and their impact on program performance.

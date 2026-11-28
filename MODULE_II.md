[Back to Table of Contents](./README.md)

---

### 🌟 A Thought for Every Learner

> **कर्मण्येवाधिकारस्ते मा फलेषु कदाचन।**  
> **मा कर्मफलहेतुर्भूर्मा ते सङ्गोऽस्त्वकर्मणि॥**
>
> *“You have the right to perform your duty, but not to the fruits of your actions.”*
>
> — **श्रीमद्भगवद्गीता, अध्याय 2, श्लोक 47 (Bhagavad Gita 2.47)**

*Keep learning, keep practising, and give your best effort. Focus on the work and let progress follow.*

# 🧬 Java Generics: Architecture and Syntax

Generics is a powerful feature introduced in Java 5 that allows classes, interfaces, and methods to operate on objects of various types while maintaining type safety. Instead of writing code specific to String or Integer, you write code that handles a type placeholder, specified at the time of usage.

---

                                                              ##DAY--->1                                                             
## ⚙️ Concept: Process :-->
The fundamental building block of an application in an operating system is the Process. A process is essentially an independent instance of a running program. It owns its own resources, including a complete, private memory space, code, data, and files. Processes are isolated from each other. If one process crashes, it typically doesn't affect the others.

---

## 🧵 Threads:---> 
A Thread, on the other hand, is the smallest unit of execution within a process. Threads are often called lightweight processes because they share the process's resources, particularly its memory space (Heap and Code segments).

*** threads are a part of a process and generally used the process resource to execute itself . 	
Shares memory space and resources with other threads in the same process.

---

## 🛠️ Basic Thread Operations
### Concept: start(), sleep(), yield(), join()
These static methods in the Thread class provide basic control over thread execution:

* **start():** Mandatory. Puts the thread into the RUNNABLE state and calls the run() method in a new thread of execution. Calling run() directly will execute the method on the current thread, not a new thread!
* **sleep(long millis):** Causes the currently executing thread to move to the TIMED_WAITING state for a specified duration. It does not release any locks the thread might hold.
* **yield():** A hint to the scheduler that the current thread is willing to temporarily pause its execution and allow other threads of the same or higher priority to run. There is no guarantee that the scheduler will follow this hint.
* **join():** Makes the calling thread (e.g., the main thread) wait for the thread on which join() is called to finish its execution (move to the TERMINATED state). This ensures that one thread completes before another begins or continues.

## 🧵 Basic code for threads -->

### 📝 Source Code (basicthread.java)
```java
class A extends Thread {
    public void run()// it is mendetory to use run() only in thread creation
    {
        for (int i = 1; i < 100; i++) {
            System.out.println("hi");
        }
    }
}

class B extends Thread {
    public void run()// it is mendetory to use run() only in thread creation
    {
        for (int i = 1; i < 100; i++) {
            System.out.println("hello");
        }
    }
}

public class basicthread {
    public static void main(String[] args) {
        A obj1 = new A();
        B obj2 = new B();
        obj1.start();
        obj2.start();
    }

}
```

### 3️⃣ Execution Output (basicthread)
```text
hi
hi
hello
hello
hi
hello
... (repeats 99 times for "hi" and 99 times for "hello" in an interleaved, unpredictable order depending on CPU thread scheduling)
```

---

## ⚠️ Shared Mutable State (SMS)

State refers to the variables (fields) within an object.

* **Mutable** means the value of the variable can be changed after the object is created.
* **Shared** means the same variable is accessible by multiple threads executing concurrently.
* **Shared Mutable State (SMS)** is the primary source of all concurrency bugs. When two or more threads can read and write to the same variable without proper synchronization, the result of the program becomes unpredictable and unreliable.

### Code Illustration:

```java
// count is the Shared Mutable State (SMS)
class Counter {
    private int count = 0; // MUTABLE (can be changed)
    
    public void increment() {
        count = count + 1; // MODIFIES state
    }
    public int getCount() {
        return count; // READS state
    }
}
// If two threads call counter.increment() simultaneously,
// a race condition occurs, and count might only increment once.
```

### 3️⃣ Execution Output / Behavior Illustration (Counter)
```text
// Note: This snippet defines the Counter blueprint without a main() entry point.
// If Thread 1 and Thread 2 both call counter.increment() 1000 times concurrently (2000 expected):
Expected Final Count: 2000
Actual Final Count (Race Condition): 1842 (unpredictable value < 2000 due to lost updates)
```

---

### Why Shared Mutable State is Problematic (Non-Atomic Operations)
The problem arises because simple operations like `count = count + 1` are not executed as a single, indivisible step by the CPU. Instead, the Java Virtual Machine (JVM) breaks this operation into three steps:

1. **Read:** Read the current value of count from memory into a register/cache.
2. **Modify:** Increment the value in the register/cache.
3. **Write:** Write the new value back to main memory.


                                                             ##DAY-->2

   
## 1. Synchronized Blocks & Methods

* **Core Purpose:** The `synchronized` keyword enforces thread safety by ensuring only one thread can execute a critical section of code at a time.
* **Dual Protection:** It solves both Race Conditions (atomicity) and Visibility Problems (flushing/reading changes directly to and from main memory).
* **Synchronized Methods:** Locks the entire method automatically using `this` (for instance methods) or `ClassName.class` (for static methods).
* **Synchronized Blocks:** Locks only a specific section of code using an explicit lock object, which lowers thread contention and improves performance.

### 📝 Source Code (Counter.java)
```java
public class Counter {
    private int count = 0;
    private final Object lock = new Object();

    // 1. Synchronized Method (Locks 'this')
    public synchronized void increment() {
        count++;
    }

    // 2. Synchronized Block (Locks only the critical section)
    public void safeAdd() {
        synchronized (lock) {
            count++;
        }
    }
}
```

### 3️⃣ Execution Output / Behavior Illustration (Counter)
```text
// Note: This class defines thread-safe increment operations without a main() method.
// If Thread 1 and Thread 2 each call increment() or safeAdd() 1000 times concurrently:
Expected Final Count: 2000
Actual Final Count (Thread-Safe): 2000 (Zero lost updates due to mutual exclusion)
```

---

## 2. Intrinsic Locks (Monitors) & Thread States

* **Built-in Locks:** Every Java object has an invisible Intrinsic Lock (Monitor) built into its header, managed automatically by the JVM (even if an exception occurs).
* **Happens-Before Guarantee:** Releasing a lock flushes changes to main memory before the next thread acquires that lock, ensuring fresh data.
* **Thread Lifecycle Effects:**
  * Waiting for a busy lock puts a thread in the `BLOCKED` state.
  * Calling `Object.wait()` inside a synchronized block moves the thread to `WAITING` and temporarily releases the lock.
  * Exiting the synchronized code releases the lock and lets waiting threads become `RUNNABLE`.

---

## 3. Reentrancy

* **Definition:** Java's intrinsic locks are reentrant, meaning a thread can re-acquire a lock it already holds without blocking itself.
* **Hold Count:** The JVM tracks a hold count for the lock (incrementing on entry, decrementing on exit) and only fully releases it when the count reaches `0`.
* **Why it Matters:** It prevents self-deadlocks when a synchronized method calls another synchronized method on the same object, uses recursion, or calls a super method.

### 📝 Source Code (ReentrantDemo.java)
```java
public class ReentrantDemo {
    public synchronized void methodA() {
        // Thread acquires lock (hold count = 1)
        methodB(); 
    } // Thread releases lock (hold count = 0)

    public synchronized void methodB() {
        // Same thread safely re-enters (hold count = 2)
    } // Decrements (hold count = 1)
}
```

### 3️⃣ Execution Output / Behavior Illustration (ReentrantDemo)
```text
// Note: Blueprint class without a main() entry point.
// When a thread invokes obj.methodA():
1. Acquires lock on 'obj' -> Hold Count = 1
2. Enters methodB() on 'obj' without blocking -> Hold Count = 2
3. Exits methodB() -> Hold Count = 1
4. Exits methodA() -> Hold Count = 0 (Lock completely released)
```

---

## 4. volatile Keyword

* **Visibility Only:** `volatile` forces threads to always read and write a variable directly to main memory instead of local CPU caches.
* **No Atomicity:** It prevents stale data, but it does not make compound operations (like `count++`) thread-safe.
* **Best Use Case:** Ideal for simple status flags shared across threads (like stopping a background loop).

### 📝 Source Code (Worker.java)
```java
public class Worker {
    // Guarantees all threads immediately see when this changes to true
    public volatile boolean shutdownRequested = false;

    public void stop() {
        shutdownRequested = true;
    }

    public void run() {
        while (!shutdownRequested) {
            // Keep working until another thread calls stop()
        }
    }
}
```

### 3️⃣ Execution Output / Behavior Illustration (Worker)
```text
// Note: Blueprint class without a main() entry point.
// Thread A executes worker.run() continuously while shutdownRequested == false.
// Thread B invokes worker.stop() -> writes shutdownRequested = true directly to main memory.
// Thread A immediately reads the updated value from main memory and cleanly exits the while loop.
```


## 1. Synchronized Blocks & Methods

* **Core Purpose:** The `synchronized` keyword enforces thread safety by ensuring only one thread can execute a critical section of code at a time.
* **Dual Protection:** It solves both Race Conditions (atomicity) and Visibility Problems (flushing/reading changes directly to and from main memory).
* **Synchronized Methods:** Locks the entire method automatically using `this` (for instance methods) or `ClassName.class` (for static methods).
* **Synchronized Blocks:** Locks only a specific section of code using an explicit lock object, which lowers thread contention and improves performance.

### 📝 Source Code (Counter.java)
```java
public class Counter {
    private int count = 0;
    private final Object lock = new Object();

    // 1. Synchronized Method (Locks 'this')
    public synchronized void increment() {
        count++;
    }

    // 2. Synchronized Block (Locks only the critical section)
    public void safeAdd() {
        synchronized (lock) {
            count++;
        }
    }
}
```

### 3️⃣ Execution Output / Behavior Illustration (Counter)
```text
// Note: This class defines thread-safe increment operations without a main() method.
// If Thread 1 and Thread 2 each call increment() or safeAdd() 1000 times concurrently:
Expected Final Count: 2000
Actual Final Count (Thread-Safe): 2000 (Zero lost updates due to mutual exclusion)
```

---

## 2. Intrinsic Locks (Monitors) & Thread States

* **Built-in Locks:** Every Java object has an invisible Intrinsic Lock (Monitor) built into its header, managed automatically by the JVM (even if an exception occurs).
* **Happens-Before Guarantee:** Releasing a lock flushes changes to main memory before the next thread acquires that lock, ensuring fresh data.
* **Thread Lifecycle Effects:**
  * Waiting for a busy lock puts a thread in the `BLOCKED` state.
  * Calling `Object.wait()` inside a synchronized block moves the thread to `WAITING` and temporarily releases the lock.
  * Exiting the synchronized code releases the lock and lets waiting threads become `RUNNABLE`.

---

## 3. Reentrancy

* **Definition:** Java's intrinsic locks are reentrant, meaning a thread can re-acquire a lock it already holds without blocking itself.
* **Hold Count:** The JVM tracks a hold count for the lock (incrementing on entry, decrementing on exit) and only fully releases it when the count reaches `0`.
* **Why It Matters:** It prevents self-deadlocks when a synchronized method calls another synchronized method on the same object, uses recursion, or calls a super method.

### 📝 Source Code (ReentrantDemo.java)
```java
public class ReentrantDemo {
    public synchronized void methodA() {
        // Thread acquires lock (hold count = 1)
        methodB(); 
    } // Thread releases lock (hold count = 0)

    public synchronized void methodB() {
        // Same thread safely re-enters (hold count = 2)
    } // Decrements (hold count = 1)
}
```

### 3️⃣ Execution Output / Behavior Illustration (ReentrantDemo)
```text
// Note: Blueprint class without a main() entry point.
// When a thread invokes obj.methodA():
1. Acquires lock on 'obj' -> Hold Count = 1
2. Enters methodB() on 'obj' without blocking -> Hold Count = 2
3. Exits methodB() -> Hold Count = 1
4. Exits methodA() -> Hold Count = 0 (Lock completely released)
```

---

## 4. volatile Keyword

* **Visibility Only:** `volatile` forces threads to always read and write a variable directly to main memory instead of local CPU caches.
* **No Atomicity:** It prevents stale data, but it does not make compound operations (like `count++`) thread-safe.
* **Best Use Case:** Ideal for simple status flags shared across threads (like stopping a background loop).

### 📝 Source Code (Worker.java)
```java
public class Worker {
    // Guarantees all threads immediately see when this changes to true
    public volatile boolean shutdownRequested = false;

    public void stop() {
        shutdownRequested = true;
    }

    public void run() {
        while (!shutdownRequested) {
            // Keep working until another thread calls stop()
        }
    }
}
```

### 3️⃣ Execution Output / Behavior Illustration (Worker)
```text
// Note: Blueprint class without a main() entry point.
// Thread A executes worker.run() continuously while shutdownRequested == false.
// Thread B invokes worker.stop() -> writes shutdownRequested = true directly to main memory.
// Thread A immediately reads the updated value from main memory and cleanly exits the while loop.
```


                                                               ##DAY3
                                                               
## 1. The Lock Framework (java.util.concurrent.locks)

* **Explicit Control:** Unlike `synchronized` (where the JVM automatically locks and unlocks), `Lock` objects require the developer to explicitly manage locking and unlocking.
* **Fixes `synchronized` Limitations:**
  * **Polling (`tryLock()`):** Checks if a lock is free and immediately backs off if it is busy.
  * **Timed Waits (`tryLock(timeout, unit)`):** Waits only for a set duration instead of hanging forever.
  * **Interruptibility (`lockInterruptibly()`):** Allows a waiting thread to be interrupted to prevent system freezes.
  * **Non-Block Structured:** Locks can be acquired in one method and released in another.
* **Comparison (`synchronized` vs. `Lock`):**
  * `synchronized` = Implicit management, indefinite wait, automatic release, single wait set (`wait()`/`notify()`).
  * `Lock` = Explicit management, timed/interruptible waits, manual release in `finally`, multiple `Condition` objects.

---

## 2. ReentrantLock

* **Core Role:** The direct, concrete replacement for `synchronized` that supports reentrancy (the same thread can acquire the lock multiple times) plus extra controls.
* **Fairness Policy:** Creating `new ReentrantLock(true)` serves threads in first-come, first-served order to prevent starvation (though it adds slight performance overhead).
* **State Inspection:** Provides helper methods like `getHoldCount()` to check how many times the current thread holds the lock.
* **Mandatory Rule:** Always put `lock.unlock()` inside a `finally` block so exceptions never leave a lock stuck forever.

### 📝 Source Code (DataProcessor.java)
```java
import java.util.concurrent.locks.ReentrantLock;

class DataProcessor {
    private final ReentrantLock lock = new ReentrantLock();

    public void processData() {
        lock.lock(); // Explicitly acquire lock
        try {
            System.out.println("Processing data...");
        } finally {
            lock.unlock(); // Always release in finally
        }
    }
}
```

### 3️⃣ Execution Output (DataProcessor)
```text
// Note: Blueprint class without a main() entry point.
// When a thread calls processor.processData():
Processing data...
```

---

## 3. Condition Objects

* **Modern Replacement:** Created from a `Lock` instance (`lock.newCondition()`) to replace `Object.wait()`, `notify()`, and `notifyAll()`.
* **Method Mapping:**
  * `await()` -> replaces `wait()` (releases lock and moves thread to `WAITING`).
  * `signal()` -> replaces `notify()` (wakes up one thread waiting on this specific condition).
  * `signalAll()` -> replaces `notifyAll()` (wakes up all threads waiting on this specific condition).
* **Key Advantage:** One `Lock` can have multiple `Condition` objects (e.g., separate conditions for producers and consumers), allowing targeted thread wake-ups.

### 📝 Source Code (SignalDemo.java)
```java
import java.util.concurrent.locks.*;

class SignalDemo {
    private final Lock lock = new ReentrantLock();
    private final Condition dataReady = lock.newCondition();

    public void waitForData() throws InterruptedException {
        lock.lock();
        try {
            dataReady.await(); // Releases lock and waits
        } finally {
            lock.unlock();
        }
    }

    public void notifyDataReady() {
        lock.lock();
        try {
            dataReady.signal(); // Wakes up one waiting thread
        } finally {
            lock.unlock();
        }
    }
}
```

### 3️⃣ Execution Output / Behavior Illustration (SignalDemo)
```text
// Note: Blueprint class without a main() entry point.
// 1. Consumer Thread calls waitForData() -> acquires lock, calls dataReady.await(), releases lock and suspends (WAITING).
// 2. Producer Thread calls notifyDataReady() -> acquires lock, calls dataReady.signal(), releases lock.
// 3. Consumer Thread wakes up, re-acquires the lock, and resumes execution past await().
```

## 1. ReentrantReadWriteLock (Read-Write Pattern)

* **Core Concept:** Splits a single lock into two linked, reentrant locks: a Shared Read Lock (`readLock()`) and an Exclusive Write Lock (`writeLock()`).
* **Protocol Rules:**
  * **Multiple Readers:** Many threads can hold the Read Lock at the exact same time, as long as nobody is writing.
  * **Exclusive Writer:** Only one thread can hold the Write Lock at a time, and it completely blocks all other readers and writers until finished.
* **Best Use Cases:** Read-heavy systems where data changes rarely, such as shared caches and configuration managers.

### 📝 Source Code (Cache.java)
```java
import java.util.concurrent.locks.*;

class Cache {
    private final ReentrantReadWriteLock rwLock = new ReentrantReadWriteLock();
    private final Lock r = rwLock.readLock();   // Shared read lock
    private final Lock w = rwLock.writeLock();  // Exclusive write lock
    private String data = "Initial";

    public String read() {
        r.lock(); // Multiple threads can read simultaneously
        try {
            return data;
        } finally {
            r.unlock();
        }
    }

    public void write(String newData) {
        w.lock(); // Blocks all readers and writers
        try {
            data = newData;
        } finally {
            w.unlock();
        }
    }
}
```

### 3️⃣ Execution Output / Behavior Illustration (Cache)
```text
// Note: Blueprint class without a main() entry point.
// 1. Multiple reader threads call cache.read() simultaneously -> all acquire readLock() and return "Initial".
// 2. Writer thread calls cache.write("Updated") -> waits for active readers to finish, acquires exclusive writeLock(), updates data to "Updated".
// 3. Subsequent reader threads acquire readLock() and return "Updated".
```

---

## 2. Coordination Mechanisms: Semaphore

* **Core Concept:** Part of `java.util.concurrent`, a `Semaphore` is a counter that controls how many threads can access a limited resource at the same time using permits.
* **How It Works:**
  * `acquire()`: Takes a permit before accessing the resource (if 0 permits are left, the thread waits).
  * `release()`: Returns the permit in a `finally` block so the next waiting thread can enter.
* **Real-World Analogy:** Like 5 docking bays at a space station—5 ships can dock simultaneously, and the 6th ship must wait until one leaves.
* **Best Use Case:** Limiting simultaneous connections to a database or external API so the system does not get overloaded.

### 📝 Source Code (DatabasePool.java)
```java
import java.util.concurrent.Semaphore;

class DatabasePool {
    // Allow maximum 3 threads at the same time
    private final Semaphore permits = new Semaphore(3);

    public void connect() throws InterruptedException {
        permits.acquire(); // Take 1 permit (blocks if 0 left)
        try {
            System.out.println("Connected to DB...");
        } finally {
            permits.release(); // Always return the permit
        }
    }
}
```

### 3️⃣ Execution Output / Behavior Illustration (DatabasePool)
```text
// Note: Blueprint class without a main() entry point.
// When 5 threads call pool.connect() concurrently:
Connected to DB...
Connected to DB...
Connected to DB...
// (Threads 4 and 5 block at permits.acquire() until one of the first 3 threads finishes and calls permits.release())
Connected to DB...
Connected to DB...
```

## 1. Semaphore (Use Cases & Benefits)

* **Resource Throttling:** Caps concurrency levels to prevent overloading external dependencies.
* **Real-World Uses:** Managing fixed-size database connection pools (e.g., 20 permits for 20 connections) and rate-limiting external third-party API calls.

---

## 2. CountDownLatch (Single-Use Gate)

* **Core Concept:** Makes one or more threads wait until a set of background tasks finishes.
* **How It Works:** Initialized with a count; worker threads call `countDown()`, and the waiting thread blocks on `await()` until the count hits `0`.
* **Key Rule:** One-time use only—once the count reaches `0`, it cannot be reset.
* **Best Use Case:** Microservice startup—blocking the main server from accepting requests until the database, cache, and config services finish initializing.

### 📝 Source Code (CountDownLatch)
```java
import java.util.concurrent.CountDownLatch;

CountDownLatch latch = new CountDownLatch(3); // Wait for 3 services

// Worker threads call:
latch.countDown(); 

// Main thread waits until count reaches 0:
latch.await(); 
System.out.println("All services ready. Starting server!");
```

### 3️⃣ Execution Output / Behavior Illustration (CountDownLatch)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// After 3 worker threads call latch.countDown() (reducing count 3 -> 2 -> 1 -> 0):
All services ready. Starting server!
```

---

## 3. CyclicBarrier (Reusable Checkpoint)

* **Core Concept:** Forces a fixed group of threads to wait for each other at a common barrier point before moving forward together.
* **Key Difference:** Unlike `CountDownLatch`, it is reusable (cyclic) and automatically resets once all threads arrive.
* **Optional Barrier Action:** Can run a custom `Runnable` task (like aggregating results) the exact moment the last thread arrives.
* **Best Use Case:** Multi-step parallel simulations where threads must finish Step 1 and combine data before anyone starts Step 2.

### 📝 Source Code (CyclicBarrier)
```java
import java.util.concurrent.CyclicBarrier;

// Wait for 3 threads, then run the aggregation action
CyclicBarrier barrier = new CyclicBarrier(3, () -> System.out.println("Phase complete!"));

// Each worker thread calls this at the end of a phase:
barrier.await(); // Blocks until all 3 arrive, then resets automatically
```

### 3️⃣ Execution Output / Behavior Illustration (CyclicBarrier)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// Once all 3 worker threads invoke barrier.await():
Phase complete!
// (All 3 threads are released simultaneously and the barrier resets for the next phase)
```

---

## 4. Phaser (Dynamic Multi-Phase Barrier)

* **Core Concept:** Introduced in Java 7, it works like a `CyclicBarrier` but allows threads to dynamically join (`register()`) or leave (`arriveAndDeregister()`) at any phase.
* **Key Method:** Threads synchronize at each stage using `arriveAndAwaitAdvance()`.
* **Best Use Case:** Complex workflows where thread counts change per stage (e.g., 10 threads parse documents in Phase 1, then deregister so 3 threads summarize them in Phase 2).

---

## 5. Atomic Variables & CAS (Compare-And-Set)

* **Lock-Free Safety:** Classes in `java.util.concurrent.atomic` (`AtomicInteger`, `AtomicLong`, `AtomicReference`) perform thread-safe updates without slow locks or `synchronized` blocks.
* **How CAS Works (Hardware Level):** Uses three values—`V` (memory variable), `A` (expected value), and `B` (new value). The CPU atomically checks: "If V == A, update V to B; otherwise, do nothing and retry."
* **Optimistic & Deadlock-Free:** Because threads never block (they simply retry in a loop if another thread updated `V` first), CAS eliminates deadlocks and context-switching overhead.
* **Best Use Case:** High-frequency metrics (request counters) and thread-safe unique ID generators.

### 📝 Source Code (AtomicInteger)
```java
import java.util.concurrent.atomic.AtomicInteger;

AtomicInteger requestCount = new AtomicInteger(0);
int updated = requestCount.incrementAndGet(); // Atomic, lock-free CAS operation
```

### 3️⃣ Execution Output / Behavior Illustration (AtomicInteger)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// requestCount atomically increments from 0 to 1 without locking:
updated = 1
```

## 1. Real-World CAS Usage in Java Collections

* **ConcurrentHashMap:** Uses hardware-level CAS instructions internally for thread-safe, lock-free updates on certain operations.
* **Non-Blocking Collections:** Lock-free queues and lists (like `ConcurrentLinkedQueue`) rely on CAS to safely update node link pointers without blocking threads.

---

## 2. Inter-Thread Communication (wait(), notify(), notifyAll())

* **Where They Live:** Defined directly on the base `Object` class, meaning every Java object has them built in.
* **Mandatory Prerequisite:** A thread must own the intrinsic monitor lock (be inside a `synchronized` block or method on that exact object) before calling `wait()`, `notify()`, or `notifyAll()`; otherwise, Java throws an `IllegalMonitorStateException`.
* **Why It Exists (CPU Efficiency):** Prevents busy-waiting (spinning in a loop burning CPU cycles) by letting a thread voluntarily release its lock and sleep until a condition changes.

| Method | Thread State Transition | Action |
| :--- | :--- | :--- |
| `wait()` | `RUNNABLE` → `WAITING` | Releases the monitor lock and pauses until signaled. |
| `notify()` | `WAITING` → `BLOCKED` | Wakes up one waiting thread so it can compete to re-acquire the lock. |
| `notifyAll()` | `WAITING` → `BLOCKED` | Wakes up all waiting threads so they can compete to re-acquire the lock. |

---

## 3. The Guarded Suspension Pattern (Critical while Loop Rule)

* **Always Use a `while` Loop (Never `if`):** A waiting thread must re-check its condition upon waking up for three reasons:
  1. **Normal signal:** It was legitimately woken by `notify()`.
  2. **Spurious wakeup:** The JVM/OS occasionally wakes a thread without any signal being sent.
  3. **`notifyAll()` side effect:** Another thread woke up first and consumed the condition before this thread re-acquired the lock.
* **Best Use Case:** The classic Producer–Consumer problem—producers wait when a shared buffer is full and call `notify()` after adding an item; consumers wait when the buffer is empty and call `notify()` after removing an item.

### 📝 Source Code (GuardedSuspension)
```java
synchronized (lockObject) {
    // CRITICAL: Always check the condition inside a while loop
    while (conditionIsNotMet) {
        lockObject.wait(); // Releases lock and enters WAITING state
    }
    // Condition is verified true; safely perform the action
}
```

### 3️⃣ Execution Output / Behavior Illustration (GuardedSuspension)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// 1. Consumer Thread acquires lockObject, sees conditionIsNotMet == true, calls lockObject.wait() -> releases lock and moves to WAITING.
// 2. Producer Thread acquires lockObject, updates state (conditionIsNotMet = false), calls lockObject.notify(), and exits synchronized block.
// 3. Consumer Thread wakes up, re-acquires lockObject, re-evaluates the while loop (now false), and safely executes the action.
```

## 1. Java Memory Model (JMM) Overview

* **Core Purpose:** Defines the exact rules for visibility (when one thread's variable changes become visible to other threads) and ordering (preventing harmful instruction reordering).
* **Why It Exists:** Bridges the gap between Java code and aggressive hardware/JIT compiler optimizations (such as CPU caching and instruction reordering), ensuring code runs identically across different CPU architectures (x86, ARM, etc.).

| JMM Component | Description | Thread Scope | Concurrency Safety |
| :--- | :--- | :--- | :--- |
| **Main Memory** | Shared Heap memory holding all instance and static fields. | Shared across all threads | Unsafe (prone to visibility issues and race conditions) |
| **Working Memory** | Private local memory (CPU caches, registers) holding temporary copies of variables. | Private to one thread | Safe (thread-confined) |

---

## 2. Happens-Before (HB) Rules

* **Core Meaning:** If Action A Happens-Before Action B, the JMM guarantees both Ordering (A runs before B) and Visibility (all memory writes from A are flushed and visible to B). Without an HB link, the JVM may freely reorder instructions.
* **The 5 Key Rules:**
  1. **Program Order Rule:** Within a single thread, each statement happens-before every statement that follows it in the code.
  2. **Monitor Lock Rule:** Releasing a monitor lock (unlock / exiting a `synchronized` block) happens-before any thread subsequently acquires that same lock.
  3. **Volatile Variable Rule:** Writing to a `volatile` variable happens-before any thread subsequently reads that same `volatile` variable.
  4. **Thread Start Rule:** Calling `thread.start()` happens-before any code inside that newly started thread executes.
  5. **Thread Termination Rule:** All actions inside a thread happen-before another thread detects it has finished (via `thread.join()` or `isAlive() == false`).

## 1. Monitor Lock Rule in Action

* **How It Works:** When Thread A updates a variable inside a `synchronized` block and exits (unlocks), that Unlock Happens-Before Thread B enters (locks) the same monitor. Thread B is guaranteed to see the updated value (100).
* **Why HB Rules Matter:** They give developers a formal way to prove thread safety and identify when `volatile` or `synchronized` is required.

---

## 2. Visibility, Ordering & Instruction Reordering

* **Visibility:** Ensures changes made by one thread are seen by others (solved via `volatile` and `synchronized`).
* **Ordering & "As-If-Serial" Semantics:** Compilers and CPUs are allowed to reorder instructions for speed as long as single-threaded results do not change—which can silently break multi-threaded code.
* **Memory Barriers:** `volatile` writes and lock releases insert hardware memory barriers (fences) that flush CPU caches and forbid reordering across those points.

| Operation | Reordering Allowed? | Happens-Before Established? |
| :--- | :--- | :--- |
| Simple variable write | Yes (causes visibility/partial-object bugs) | No |
| `volatile` write | No (no reordering across the write) | Yes (`volatile` Write HB Read) |
| Lock release (unlock) | No (no reordering across the unlock) | Yes (Unlock HB Lock) |

* **The Broken Double-Checked Locking (DCL) Bug:** Creating an object (`instance = new BrokenDCL()`) happens in three steps: (1) allocate memory → (2) assign reference → (3) run constructor. Without `volatile`, the JVM can reorder steps 2 and 3, allowing another thread to see a non-null reference to a partially constructed object.

---

## 3. Safe Publication

* **Definition:** Making an object reference visible to other threads only after its constructor has completely finished initializing its internal state.
* **Why Unsafe Publication Fails:** Other threads may read uninitialized or default field values if the object reference escapes before construction finishes.

| Safe Publication Technique | How It Works | Happens-Before Rule Used |
| :--- | :--- | :--- |
| Using `synchronized` | Object is constructed and assigned inside a `synchronized` block before unlocking. | Monitor Lock Rule (Unlock HB Lock) |
| Using a `volatile` field | Object reference is stored in a `volatile` variable (fixes Double-Checked Locking). | Volatile Variable Rule (Write HB Read) |
| Immutable Object (`final` fields) | All fields are marked `final` and set inside the constructor without `this` escaping. | Final Field Rule (guarantees visibility once constructor finishes) |


## 1. Safe vs. Unsafe Publication (Code Summary)

* **Unsafe Publication:** Assigning a newly created object reference directly to a shared field without synchronization allows other threads to read it before its constructor finishes.
* **Safe Publication via Immutability:** Making the class `final` and marking all fields `final` guarantees that once the constructor completes, all threads will automatically see the initialized values safely.

---

## 2. Escape Analysis (JIT Compiler Optimization)

* **Core Concept:** The JIT compiler analyzes whether an object created inside a method escapes (is returned or stored in a shared field) or stays strictly local to that thread.
* **Three Major Optimizations (when an object does not escape):**
  1. **Stack Allocation:** Allocates the object on the thread's fast, private Stack instead of the shared Heap, reducing Garbage Collection (GC) load.
  2. **Scalar Replacement:** Skips creating the object altogether and replaces its fields with simple local primitive variables.
  3. **Lock Elimination:** Removes `synchronized` lock/unlock overhead completely if the lock object is purely local and never shared with other threads.

---

## 3. False Sharing & Cache Line Contention

* **Cache Line:** The smallest unit of data transferred between main memory and CPU cache (typically 64 bytes). Neighboring variables in memory get loaded together into the same cache line.
* **What False Sharing Is:** Happens when two threads on different CPU cores independently modify different variables that happen to sit on the same 64-byte cache line.
* **Why It Hurts Performance:** When Core A updates its variable, the CPU cache coherence protocol invalidates the entire cache line in Core B—forcing Core B to repeatedly reload memory even though its own variable wasn't touched.

| Solution Technique | How It Works |
| :--- | :--- |
| **Manual Padding (Recommended)** | Add 7 dummy `long` fields (7 × 8 bytes = 56 bytes) between two 8-byte `long` variables to push the second variable onto a separate 64-byte cache line. |
| **`@Contended` Annotation** | A JVM-specific annotation (requires a JVM flag) that instructs the JVM to automatically pad fields to prevent false sharing. |


## 1. Legacy Synchronized Collections (Vector & Hashtable)

* **How They Work:** Original Java thread-safe collections (`Vector` for lists, `Hashtable` for maps) that make every public method `synchronized` using the intrinsic monitor lock (`this`).
* **Main Benefit:** Simple, built-in thread safety out of the box without needing external lock management.
* **Why They Are Outdated:**
  1. **Coarse-Grained Locking:** Locks the entire collection for every single read or write operation, forcing all threads to wait and causing severe lock contention.
  2. **Unsafe Compound Operations:** Individual calls like `get()` and `add()` are thread-safe, but multi-step actions (such as iterating or "check-then-act") are not thread-safe and still require manual external synchronization.

| Feature | Legacy (Vector / Hashtable) | Modern JUC Collections |
| :--- | :--- | :--- |
| **Locking Strategy** | Coarse-grained (locks the entire collection) | Fine-grained (locks small segments) or lock-free |
| **Performance** | Low (high thread contention) | High (minimal contention) |
| **Iteration Safety** | Unsafe (requires manual external lock) | Safe (uses copy-on-write or snapshots) |

---

## 2. Collections.synchronized*() Wrappers

* **How They Work:** Static utility methods in `java.util.Collections` (like `Collections.synchronizedList()` and `Collections.synchronizedMap()`) wrap standard non-thread-safe collections (`ArrayList`, `HashMap`) in a decorator that applies `synchronized` to every method.
* **Same Limitations:** Because they rely on the exact same coarse-grained intrinsic locking as `Vector` and `Hashtable`, they suffer from the same contention bottlenecks and still require external synchronization during iteration.

### 📝 Source Code (SynchronizedWrapper)
```java
// Wraps a standard ArrayList with coarse-grained synchronized methods
List<String> syncList = Collections.synchronizedList(new ArrayList<>());
```

### 3️⃣ Execution Output / Behavior Illustration (SynchronizedWrapper)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// Every single method call on syncList (e.g., syncList.add("item"), syncList.get(0)) acquires the wrapper's intrinsic mutex lock.
// Iterating via syncList.iterator() still requires wrapping the loop in a manual synchronized(syncList) block to avoid ConcurrentModificationException.
```

## 1. Collections.synchronized*() Wrapper Drawbacks (The Iteration Trap)

* **Coarse Locking:** Uses method-level locking across the whole collection, hurting throughput under heavy traffic.
* **Manual Iteration Locking:** Iterating over a wrapper is not thread-safe if another thread modifies it concurrently; you must manually wrap the loop in a `synchronized` block.
* **Best Use Case:** Small collections shared between two threads, or lists that are mostly read-only after initial setup.

---

## 2. ConcurrentHashMap (Modern Thread-Safe Map)

* **How It Works (Java 8+):** Uses lock-free reads and CAS (Compare-And-Set) for updates, only locking a single hash bucket node when structural changes (like treeifying a bucket) are needed.
* **Weakly Consistent Iterators:** Never throws `ConcurrentModificationException`; iterators reflect elements present at creation and may reflect later updates.
* **Best Use Cases:** Shared caches (HTTP sessions, config maps) and high-frequency distributed counters/metrics.

---

## 3. CopyOnWriteArrayList (Read-Heavy List)

* **How It Works:**
  * **Reads (`get`):** Completely lock-free on the current underlying array, giving extreme read speed.
  * **Writes (`add`, `set`, `remove`):** Copies the entire underlying array, modifies the copy, and atomically swaps the reference.
* **Safe Snapshot Iteration:** Iterators traverse an immutable snapshot of the array, so they never throw `ConcurrentModificationException`.
* **Trade-offs:** Writes are expensive (O(n)) and temporarily double memory usage—only use when writes are rare (< 1% of operations).
* **Best Use Cases:** Event listener lists and small, rarely updated configuration lists.

---

## 4. ConcurrentLinkedQueue (Lock-Free FIFO Queue)

* **How It Works:** An unbounded, non-blocking FIFO queue built as a linked list that uses CAS on head and tail node pointers instead of locks.
* **Key Operations:** Uses non-blocking `offer()` and `poll()` (does not support blocking `put()` or `take()`).
* **Caveat:** Because it has no size limit, a fast producer and slow consumer can cause an `OutOfMemoryError`.
* **Best Use Cases:** Asynchronous logging pipelines and high-throughput, unbounded task submission.

---

## 5. BlockingQueue (Producer–Consumer Interface)

* **Core Concept:** A `java.util.concurrent` interface extending `Queue` that automatically blocks threads when the queue is full (on insert) or empty (on retrieval).

| Action | Non-Blocking Method | Blocking Method | Blocking Behavior |
| :--- | :--- | :--- | :--- |
| **Add element** | `offer(E e)` | `put(E e)` | Waits until space becomes available if full. |
| **Retrieve element** | `poll()` | `take()` | Waits until an element becomes available if empty. |


## 1. BlockingQueue (Flow Control & Implementations)

* **Why It Is Essential:**
  * **Efficient Waiting:** Calling `take()` on an empty queue puts the consumer thread into the `WAITING` state (zero CPU waste) until a producer calls `put()`.
  * **Backpressure / Flow Control:** Calling `put()` on a full, bounded queue pauses the producer, preventing fast producers from overwhelming consumers or causing `OutOfMemoryError`.
* **Common Implementations:**
  * `ArrayBlockingQueue`: Fixed-size (bounded) array backed by a single lock.
  * `LinkedBlockingQueue`: Optionally bounded linked list using two separate locks (one for `put`, one for `take`) for higher concurrent throughput.
  * `PriorityBlockingQueue`: Unbounded queue that orders elements by natural order or a custom `Comparator`.
* **Best Use Cases:** Web server thread pool request queues and multi-stage data pipelines (Read -> Filter -> Process).

---

## 2. Inter-Thread Communication & Guarded Blocks Pattern

* **Low-Level Primitives:** `wait()`, `notify()`, and `notifyAll()` on `java.lang.Object` must be called inside a `synchronized` block while holding the object's intrinsic monitor lock.
* **Why `wait()` Saves CPU:** Prevents busy-waiting by releasing the lock and moving the thread from `RUNNABLE` to `WAITING`. When signaled, the thread moves to `BLOCKED` to re-acquire the lock.
* **The Guarded Blocks Rule (`while` Loop):** Always check the condition inside a `while` loop (never an `if` statement) to protect against:
  1. Spurious wakeups (JVM wakes a thread without a signal).
  2. `notifyAll()` races (multiple threads wake up, but only one gets the resource while the rest must go back to waiting).

### 📝 Source Code (GuardedBlock)
```java
public synchronized void takeItem() throws InterruptedException {
    while (queue.isEmpty()) { // Always re-check in a while loop
        wait();               // Releases lock and enters WAITING state
    }
    queue.remove();
}
```

### 3️⃣ Execution Output / Behavior Illustration (GuardedBlock)
```text
// Note: Method snippet without a full class/main() wrapper.
// 1. Consumer Thread invokes takeItem() -> acquires intrinsic lock ('this').
// 2. If queue.isEmpty() is true -> calls wait(), releasing lock and entering WAITING state.
// 3. Producer Thread adds an item to queue and calls notify()/notifyAll().
// 4. Consumer Thread wakes up, re-acquires lock, re-checks while (queue.isEmpty()) (now false), and executes queue.remove().
```

---

## 3. Producer–Consumer Pattern with BlockingQueue

* **Core Design:** Decouples task creation (Producers) from task execution (Consumers) using a shared, bounded buffer (`Queue`) so both sides can run independently at different speeds.
* **Why `BlockingQueue` Is Preferred:** Replaces error-prone manual `synchronized`, `wait()`, and `notify()` code with clean, thread-safe `put()` and `take()` calls that handle all locking and signaling internally.
* **Best Use Cases:** Web servers queuing incoming HTTP requests for worker threads, and application threads pushing logs to a dedicated disk-writer thread.

### 📝 Source Code (ProducerConsumer)
```java
// Producer: blocks automatically if queue is full
public void produce(Task t) throws InterruptedException {
    blockingQueue.put(t);
}

// Consumer: blocks automatically if queue is empty
public Task consume() throws InterruptedException {
    return blockingQueue.take();
}
```

### 3️⃣ Execution Output / Behavior Illustration (ProducerConsumer)
```text
// Note: Method snippets without a full class/main() wrapper.
// 1. Producer calls produce(t) -> inserts Task into blockingQueue (if full, thread automatically suspends in WAITING state until space opens).
// 2. Consumer calls consume() -> removes and returns head Task from blockingQueue (if empty, thread automatically suspends in WAITING state until an item arrives).
```

## 1. Why the Executor Framework Exists

* **Core Purpose:** Decouples task submission (what to run via `Runnable` or `Callable`) from task execution (how threads are created, reused, scheduled, and destroyed).
* **Problems Solved:**
  1. **Prevents Resource Exhaustion:** Caps the number of live threads so the JVM does not crash with an `OutOfMemoryError`.
  2. **Eliminates Creation Overhead:** Reuses existing worker threads instead of spinning up an expensive new `Thread` per task.
  3. **Automates Lifecycle Management:** Handles thread startup, queuing, and cleanup automatically.

---

## 2. Standard Executor Types (java.util.concurrent.Executors)

| Executor Factory Method | How It Works | Best Use Case |
| :--- | :--- | :--- |
| `newFixedThreadPool(int n)` | Keeps a fixed number (N) of active threads; extra tasks wait in an unbounded queue. | CPU-bound tasks (typically sized to `Runtime.getRuntime().availableProcessors()`). |
| `newCachedThreadPool()` | Creates new threads on demand (unbounded) and terminates threads idle for 60 seconds. | Short-lived I/O-bound tasks with bursts of activity (network calls, DB queries). |
| `newSingleThreadExecutor()` | Uses 1 worker thread; executes tasks strictly sequentially in submission order (FIFO). | Serialized execution where tasks must run one after another (e.g., transaction logs). |
| `newScheduledThreadPool(int n)` | Implements `ScheduledExecutorService` to run tasks after a delay or at fixed intervals. | Time-based / periodic tasks (cron-like jobs, heartbeats, delayed retries). |

### 📝 Source Code (ExecutorTypes)
```java
// Fixed pool sized to CPU cores
ExecutorService fixedPool = Executors.newFixedThreadPool(
    Runtime.getRuntime().availableProcessors()
);

// Sequential single-thread executor
ExecutorService singleExecutor = Executors.newSingleThreadExecutor();
singleExecutor.execute(() -> updateTransactionLog(1));
singleExecutor.execute(() -> updateTransactionLog(2)); // Guaranteed to run after
```

### 3️⃣ Execution Output / Behavior Illustration (ExecutorTypes)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// 1. fixedPool initializes a bounded pool matching available CPU cores.
// 2. singleExecutor queues both tasks and executes updateTransactionLog(1) first, followed strictly by updateTransactionLog(2) on its single worker thread.
```

## 1. Additional Executor Types (ScheduledThreadPool & WorkStealingPool)

* **ScheduledThreadPool (`ScheduledExecutorService`):** Runs tasks once after a delay or repeatedly on a timer.
  * `schedule(task, delay, unit)` — Runs once after the specified delay.
  * `scheduleAtFixedRate(task, initialDelay, period, unit)` — Runs periodically at fixed intervals.
* **WorkStealingPool (`ForkJoinPool`):** Built for recursive Divide-and-Conquer tasks (`RecursiveTask` or `RecursiveAction`). Idle worker threads steal pending tasks from busy threads' local queues to keep all CPU cores utilized.

### 📝 Source Code (AdditionalExecutors)
```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
scheduler.schedule(() -> System.out.println("Delayed task!"), 5, TimeUnit.SECONDS);
scheduler.scheduleAtFixedRate(() -> System.out.println("Periodic task!"), 1, 10, TimeUnit.SECONDS);

ExecutorService workStealingPool = Executors.newWorkStealingPool();
```

### 3️⃣ Execution Output / Behavior Illustration (AdditionalExecutors)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// At t = 1s:
Periodic task!
// At t = 5s:
Delayed task!
// At t = 11s, 21s, 31s... (repeats every 10 seconds):
Periodic task!
```

---

## 2. Task Submission: execute() vs. submit()

| Feature | `executor.execute(Runnable)` | `executor.submit(Callable<V>)` |
| :--- | :--- | :--- |
| **Return Type** | `void` | `Future<V>` |
| **Exceptions** | Cannot throw checked exceptions | Can throw checked exceptions (wrapped in `ExecutionException`) |
| **Best Use Case** | Fire-and-forget tasks with no return value | Tracking task status, retrieving results, or cancelling tasks |

---

## 3. Callable<V>, Future<V>, and Exception/Timeout Handling

* **`Callable<V>`:** Like `Runnable`, but returns a typed result `V` and can throw checked exceptions.
* **`Future<V>`:** A handle representing the pending result of an asynchronous computation.
  * `future.get(timeout, unit)`: Blocks until the result is ready or throws a `TimeoutException` if time runs out.
  * `future.cancel(true)`: Attempts to interrupt and stop a running task (commonly called inside a `TimeoutException` block).
  * `ExecutionException`: Wraps any exception thrown inside the `Callable`'s `call()` method (accessible via `e.getCause()`).

### 📝 Source Code (CallableFutureDemo)
```java
Future<Integer> future = executor.submit(() -> {
    Thread.sleep(2000);
    return 42;
});

try {
    Integer result = future.get(3, TimeUnit.SECONDS); // Wait max 3 seconds
} catch (TimeoutException e) {
    future.cancel(true); // Interrupt running task on timeout
} catch (ExecutionException e) {
    System.err.println("Task error: " + e.getCause().getMessage());
}
```

### 3️⃣ Execution Output / Behavior Illustration (CallableFutureDemo)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// Since the task sleeps for 2 seconds and the timeout limit is 3 seconds:
// future.get(3, TimeUnit.SECONDS) completes normally without throwing TimeoutException, returning:
result = 42
```

## 1. Graceful Shutdown Protocol (shutdown(), shutdownNow(), awaitTermination())

* **Step 1 (`shutdown()`):** Initiates an orderly shutdown—stops accepting new tasks while letting already-submitted/queued tasks finish.
* **Step 2 (`awaitTermination(timeout, unit)`):** Blocks and waits for running tasks to complete within a set time limit.
* **Step 3 (`shutdownNow()`):** Forcefully stops the pool if tasks exceed the timeout (or if `InterruptedException` occurs) by interrupting active worker threads and returning unstarted tasks.

### 📝 Source Code (GracefulShutdown)
```java
executor.shutdown(); // 1. Stop accepting new tasks
try {
    if (!executor.awaitTermination(60, TimeUnit.SECONDS)) { // 2. Wait gracefully
        executor.shutdownNow(); // 3. Force interrupt if still running
    }
} catch (InterruptedException ie) {
    executor.shutdownNow();
    Thread.currentThread().interrupt(); // Restore interrupt status
}
```

### 3️⃣ Execution Output / Behavior Illustration (GracefulShutdown)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// 1. executor.shutdown() rejects any newly submitted tasks (throws RejectedExecutionException) while active tasks keep running.
// 2. If all running tasks finish within 60 seconds, awaitTermination() returns true and the pool terminates cleanly.
// 3. If tasks are still running after 60 seconds, awaitTermination() returns false and shutdownNow() interrupts active workers.
```

---

## 2. Custom ThreadFactory

* **Purpose:** Hooks into thread creation inside an `ExecutorService` so you can assign meaningful thread names (for easier debugging), set priorities, or mark threads as Daemon threads (`t.setDaemon(true)`).

### 📝 Source Code (CustomThreadFactory)
```java
ThreadFactory customFactory = r -> {
    Thread t = new Thread(r);
    t.setName("Voyexa-Audit-Worker");
    t.setDaemon(true);
    return t;
};
ExecutorService pool = Executors.newFixedThreadPool(5, customFactory);
```

### 3️⃣ Execution Output / Behavior Illustration (CustomThreadFactory)
```text
// Note: Snippet illustration without a full class/main() wrapper.
// Whenever pool spins up a new worker thread (up to 5 threads):
// Thread.currentThread().getName() -> "Voyexa-Audit-Worker"
// Thread.currentThread().isDaemon() -> true (JVM can exit automatically without waiting for these background threads)
```

---

## 3. High-Level Concurrency Patterns

* **Thread-Safe Singleton (Initialization-on-Demand Holder Idiom):** Uses a `private static class SingletonHolder` holding `public static final INSTANCE`. Because the JVM guarantees class loading is thread-safe, this achieves lazy, lock-free initialization without `synchronized` or `volatile`.
* **Read–Write Pattern (`ReentrantReadWriteLock`):** Optimizes read-heavy shared state by allowing concurrent `readLock()` access while isolating updates behind an exclusive `writeLock()`.
* **Fork–Join Framework (`RecursiveTask<V>`):** Implements parallel Divide and Conquer inside `compute()`:
  1. **Base Case:** If the workload is below `THRESHOLD`, solve it sequentially.
  2. **Recursive Case:** Split into `leftTask` and `rightTask` → call `leftTask.fork()` (runs asynchronously), call `rightTask.compute()` (runs on the current thread to avoid wasting a worker), then merge with `leftTask.join()`.

---

## 4. Concurrency Debugging Tools (Liveness & Contention)

| Tool / Technique | Purpose | What to Look For |
| :--- | :--- | :--- |
| **Thread Dumps** | Snapshot of all live threads' states and stack traces. | Explicit JVM deadlock reports (e.g., `"Found 1 deadlock"` showing circular `BLOCKED` locks). |
| **VisualVM / JConsole** | Real-time GUI monitoring of CPU, Heap, GC, and thread states. | High numbers of threads stuck in `BLOCKED` or `WAITING` states under the Threads tab. |
| **JFR (Java Flight Recorder)** | Built-in, low-overhead JVM event profiler. | Lock contention events pinpointing the exact class and line number causing thread delays. |







### 3 Foundational ideas -  *Fairness*, *Reentrancy* and *AQS*

## **Fairness — “Who gets the lock next?”**

##### **Fair Lock**

A fair lock *queues threads in strict arrival order (FIFO)* - the thread waiting the longest gets the lock first.

"Noble - but kills throughput"
The lock cannot **skip ahead** to a thread that is already running on CPU.
Newly running threads cannot burge in even if that would be faster.

##### **Unfair Lock (Default)** 

It does not consider which thread is been waiting longer. If a thread want/needs the lock *right now* and the lock got free - it **steals** the opportunity.

"Improved performance"
The thread, currently running on CPU, can enter immediately.
Reduces *context switching*
Higher throughput in practice.

`Fairness solves starvation but kills performance.`  
`Unfairness increases throughput but may starve some threads under extreme load.`

## **Reentrancy — “Can a thread take the same lock multiple times?”**

### **Non-Reentrant Lock**

Thread A acquires the lock.  
Thread A tries to acquire the lock again (maybe via nested method call).  
→ **Deadlock with itself**  
Because the lock treats this as a *new acquisition*.

### **Reentrant Lock (Java default)**

Thread A acquires lock.  
Thread A acquires lock again — **allowed**.  
The lock keeps a **counter**, not just a binary state.

```
public void outer() {
    lock.lock();
    inner();
    lock.unlock();
}

public void inner() {
    lock.lock();
    // ...
    lock.unlock();
}
```
##### **With a reentrant lock:**
-  `outer()` calls `lock.lock()` → counter = 1
-  `inner()` calls `lock.lock()` → counter = 2
-  After two unlocks → **lock is free** 
##### **Why reentrancy matters?**
-  Java's `synchronized` is reentrant
-  `Reentrant` and `ReadWriteLock` are **reentrant**
-  **`StampedLock`** is **NOT reentrant** → it is to handled with caution


## **AQS (AbstractQueuedSynchronizer) — The Backbone of All Locks**

This is the **core synchronization framework** inside Java.
`ReentrantLock`, `ReentrantReadWriteLock`, `Semaphone`, `CountDownLatch` — all built on AQS.

***AQS Provides:***
1. A `volatile int state` **= Lock Status**
	- *ReentrantLock*: hold count
	- *ReadWriteLock*: high bits = write lock; low bits = read lock
	- *Semaphore*: permits left
	- *CountDownLatch*: count value
2. A **FIFO wait queue** (a CLH-type LinkedList) — threads failing to acquire lock placed
	- Each thread = a node
	- Nodes from a doubly-linked list
	- Threads block using `LockSupport.park()`
3. Helper methods to: 
	a. acquire lock
	b. release lock
	c. park/unpark threads
	d. manage fairness or barge-in
	e. track waiting threads

###### **AQS handles all the ugly machinery:**

- Atomic CAS operations
    
- Parking/unparking
    
- Queueing and ordering
    
- Fairness enforcement
    
- Interrupt handling
    
- Timeouts
	



## **ReentrantLock in a payment processing service**

This is used when **strict ordering**, **fairness** are needed or `synchronized` bottlenecks are to be avoided.

### **Scenario**

A `WalletService` with a shared in-memory balance map. Multiple threads may attempt to debit the same user at the same time. **Atomicity** is the concern!

```
public class WalletService {
	private final Map<String, Integer> balances = new HashMap<>();
	
	private final ReentrantLock lock = new ReentrantLock(true);
	// true for fairness
	
	public void credit(String userId, int amt) {
		lock.lock();
		try {
			balances.put(userId, balances.getOrDefault(userId, 0) + amt);
		} finally {
			lock.unlock();
		}
	}
	
	public boolean debit(String userId, int amt) {
		lock.lock();
		try {
			int currBalance = balances.getOrDefault(userId, 0);
			if (currBalance < amt) return false;
			balances.put(userId, currBalance - amt);
			return true;
		} finally {
			lock.unlock();
		}
	}
}
```

- Uses explicit fairness (useful in high-contention scenarios)
    
- Ensures atomicity during read-modify-write
    
- Avoids race conditions around balance updates

## **ReadWriteLock for high read–low write caches**

This lock is used when the system has many readers, but occasional writers.

### **Scenario**

Product catalog cached in memory. Reads constantly, writes rarely.

```
public class ProductCatalogCache {
	private final Map<String, Product> cache = new HashMap<>();
	private final ReadWriteLock rw = new ReentrantReadWriteLock();
	private final Lock r = rw.readLock();
	private final Lock w = rw.writeLock();
	
	public Product get(String pid) {
		r.lock();
		try {
			return cache.get(pid);
		} finally {
			r.unlock();
		}
	}
	
	public void put(String pid, Product product) {
		w.lock();
		try {
			cache.put(pid, product);
		} finally {
			w.unlock();
		}
	}
}
```
- High read concurrency without blocking
    
- Writes are serialized
    
- Perfect for config caches, product catalogs, feature flags, etc.

## **StampedLock for optimistic locking (high-performance real usage)**

it is insanely fast for read-heavy workloads.

### **Scenario**

Geolocation storage accessed by thousands of reads/sec, with rare writes.

```
public class LocationStore {
	private volatile double latitude;
	private volatile double longitude;
	
	private final StampedLock = new StampedLock();
	
	public double[] read() {
		long stamp = lock.tryOptimisticRead();
		double la = latitude;
		double lo = longitude;
		
		// validate if no write occurred
		if (!lock.validate(stamp)) {
			stamp = lock.readLock();
			try {
				la = latitude;
				lo = longitude;
			} finally {
				lock.unlockRead(stamp);
			}
		}
		return new double[] {la, lo};
	}
	
	public void update(double newLat, double newLon) {
		long stamp = lock.writeLock();
		try {
			latitude = newLat;
			longitude = newLon;
		} finally {
			lock.unlockWrite(stamp);
		}
	}
}
```
- `tryOptimisticRead()` is insanely fast under read-heavy load
    
- Falls back to read-lock only if someone writes concurrently
    
- Correct, non-broken implementation (most devs screw this up)


This code demonstrates how two threads coordinate access to a shared resource (`Buffer`) without wasted CPU cycles.

```
import java.util.LinkedList;
import java.util.Queue;

public class WaitNotifyExample {

    // 1. The Shared Resource (Buffer)
    static class Buffer {
        private final Queue<Integer> queue = new LinkedList<>();
        private final int CAPACITY = 1; // Small capacity to force waiting

        public void put(int value) throws InterruptedException {
            synchronized (queue) {
                // Wait while the buffer is full
                while (queue.size() == CAPACITY) {
                    System.out.println("   [Producer] Buffer full. WAITING...");
                    queue.wait(); // Releases the lock and waits for a signal
                }
                
                // Add the item
                queue.offer(value);
                System.out.println("[Producer] Produced: " + value);
                
                // Notify waiting consumers
                queue.notifyAll(); // Signals waiting threads (Consumer)
            }
        }

        public int take() throws InterruptedException {
            synchronized (queue) {
                // Wait while the buffer is empty
                while (queue.isEmpty()) {
                    System.out.println("   [Consumer] Buffer empty. WAITING...");
                    queue.wait(); // Releases the lock and waits for a signal
                }
                
                // Take the item
                int value = queue.poll();
                System.out.println("[Consumer] Consumed: " + value);
                
                // Notify waiting producers
                queue.notifyAll(); // Signals waiting threads (Producer)
                return value;
            }
        }
    }

    public static void main(String[] args) {
        Buffer sharedBuffer = new Buffer();

        // Start Producer Thread
        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 5; i++) {
                    sharedBuffer.put(i);
                    Thread.sleep(100); // Simulate processing time
                }
            } catch (InterruptedException ignored) {}
        });

        // Start Consumer Thread
        Thread consumer = new Thread(() -> {
            try {
                for (int i = 0; i < 5; i++) {
                    sharedBuffer.take();
                    Thread.sleep(1500); // Simulate consuming time
                }
            } catch (InterruptedException ignored) {}
        });

        producer.start();
        consumer.start();
    }
}
```

### Key Concurrency Points
| **Method**                | **Synchronization Role** | **Happens-Before Effect**                                                                                                                                                   |
| ------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`synchronized(queue)`** | **Ownership**            | Ensures only one thread modifies the queue at a time (Atomicity).                                                                                                           |
| **`queue.wait()`**        | **Release & Park**       | Releases the lock, parks the thread, and acts as a **Write Barrier** (flushes memory).                                                                                      |
| **`queue.notifyAll()`**   | **Signal**               | Signals waiting threads and, upon exiting the block, acts as a **Write Barrier** (flushes memory for the waiting thread to read).                                           |
| **`while (empty/full)`**  | **Condition Check**      | **CRITICAL!** The `while` loop prevents a **Spurious Wakeup** (waking up without a signal) from causing a problem, as the thread re-checks the condition before proceeding. |

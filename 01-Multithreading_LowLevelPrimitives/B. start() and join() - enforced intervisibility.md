### The Scenario

We are simulating a **Video Processing Task**.

1. **Main Thread:** Sets up the configuration (Video URL, Quality).
2. **Worker Thread:** Starts, sees that configuration, processes the video, and saves the result (File Size).
3. **Main Thread:** Waits for the worker and then prints the result.

```
class VideoProcessor extends Thread {
    // Shared Data
    private String videoUrl;      // Set by Main, Read by Worker
    private String quality;       // Set by Main, Read by Worker
    private int processedSizeMb;  // Set by Worker, Read by Main

    // Method for Main thread to set input data
    public void setConfig(String url, String quality) {
        this.videoUrl = url;
        this.quality = quality;
    }

    // Method for Main thread to get the result
    public int getProcessedSize() {
        return this.processedSizeMb;
    }

    @Override
    public void run() {
        // --- START() HAPPENS-BEFORE GUARANTEE ---
        // Because Main called start(), this thread is GUARANTEED to see 
        // the latest values of videoUrl and quality. 
        // It will NOT see null.
        
        System.out.println("   [Worker] Starting processing for: " + videoUrl);
        System.out.println("   [Worker] Quality setting: " + quality);

        // Simulate heavy work
        try { 
            Thread.sleep(1000); 
            // Calculates a result
            this.processedSizeMb = 1024; // 1GB file
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        System.out.println("   [Worker] Processing finished.");
        // Thread dies here. 
        // All writes (processedSizeMb = 1024) are flushed to main memory.
    }
}

public class ThreadLifecycleDemo {
    public static void main(String[] args) throws InterruptedException {
        System.out.println("[Main] 1. Setting up the worker...");
        
        VideoProcessor worker = new VideoProcessor();
        
        // A. PREPARING DATA (Main Thread Memory)
        // We set these variables WITHOUT 'volatile' or 'synchronized'.
        // Normally, this is dangerous, but 'start()' makes it safe.
        worker.setConfig("http://movie.com/video.mp4", "1080p");

        // B. THE HAND-OFF (start())
        // The call to start() creates a "Memory Barrier".
        // It pushes "video.mp4" and "1080p" from Main's cache to the Worker.
        System.out.println("[Main] 2. Starting worker...");
        worker.start();

        // Main thread can do other things here while worker runs...
        System.out.println("[Main] 3. Waiting for result...");

        // C. THE RECEIVE (join())
        // The call to join() creates another "Memory Barrier".
        // It forces Main to wait AND invalidates Main's cache.
        worker.join();

        // --- JOIN() HAPPENS-BEFORE GUARANTEE ---
        // Because join() returned, Main is GUARANTEED to see the 
        // write to 'processedSizeMb' made by the worker.
        int result = worker.getProcessedSize();

        System.out.println("[Main] 4. Worker is done.");
        System.out.println("[Main] Result: Final video size is " + result + " MB.");
    }
}
```

### Why this works (The "Why")

1. **The `start()` Guarantee:**
    
    - If you removed `worker.start()` and just tried to run the code (somehow), the worker thread might see `videoUrl` as `null`.
        
    - But because `worker.setConfig(...)` happens **before** `worker.start()`, the JMM guarantees the worker sees the set values.
        
2. **The `join()` Guarantee:**
    
    - If you removed `worker.join()`, the Main thread would print `result` immediately.
        
    - Not only would `result` likely be `0` (because the worker hasn't finished), but even if the worker _had_ finished effectively instantly, the Main thread might **still** see `0` because it was reading a "stale" value from its own CPU cache.
        
    - `join()` forces the Main thread to refresh its view of memory.

When `start()` is called, the Parent thread performs a **flush (write)**, and the Child thread performs a **refresh (read)**. It's a synchronization boundary that ensures data consistency _from_ Parent _to_ Child.

When `join()` returns, the Parent thread performs a **refresh (read)**, guaranteeing it sees the data flushed by the dying Child thread.

| **Action**      | **Memory Operation (Sender/Writer)**             | **Memory Operation (Receiver/Reader)**           | **The Rule Enforced**     |
| --------------- | ------------------------------------------------ | ------------------------------------------------ | ------------------------- |
| **`t.start()`** | **Write Barrier** (Parent flushes memory)        | **Read Barrier** (Child reads memory)            | Parent → Child visibility |
| **`t.join()`**  | **Write Barrier** (Child flushes memory on exit) | **Read Barrier** (Parent reads memory on return) | Child → Parent visibility |

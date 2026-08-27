start()
→ tạo thread mới

run()
→ method bình thường

ExecutorService
→ phải shutdown

I/O-bound
→ Virtual Thread

CPU-bound
→ Fixed Thread Pool

Production
→ ExecutorService, không tự new Thread()


Multiple threads?
      ↓ yes
Shared data?
      ↓ yes
Can data change?
      ↓ yes
Potential race condition
      ↓
Is operation simple atomic update?
   ↙             ↘
 yes              no
 ↓                 ↓
AtomicInteger    synchronized
                / Lock


1. Multiple threads + shared mutable data → race condition.

2. synchronized → one thread at a time.

3. synchronized method → lock this.
   static synchronized → lock Class.class.
   synchronized(obj) → lock obj.

4. Simple counter → AtomicInteger.

5. Multi-step operation → synchronized / lock.

# Executor manage the thread pool instead of using new Thread -> can lead to burst OS when has many accesses 
# virtual thread -> create many virtual threads -> JVM multiplex them into OS thread (less) -> for I/O manipulations like database, http 
-> scale the throughput 

The LMAX Disruptor is a high performance inter-thread messaging library.  It grew out of LMAX's research into concurrency, performance and non-blocking algorithms and today forms a core part of their Exchange's infrastructure.

### Using the Disruptor
* [Introduction](wiki/Introduction)
* [Getting Started](wiki/Getting-Started)
    * [Getting the Disruptor](wiki/Getting-Started#getting-the-disruptor)
    * [Basic Produce and Consume](wiki/Getting-Started#basic-event-produce-and-consume)
    * [Basic Tuning Options](wiki/Getting-Started#basic-tuning-options)
    * [Clearing Objects](wiki/Getting-Started#clearing-objects-from-the-ring-buffer)
* [Advanced Techniques](wiki/Advanced-Techniques)

### Developing the Disruptor
* Compiling
* Coding Standards

### Design and Implementation
* Single Producer Algorithm
* Multiple Producer Algorithm

### Known Issues
* On 32 bit Linux systems it appears that `LockSupport.parkNanos()` is quite expensive, therefore using the SleepingWaitStrategy is not recommended.
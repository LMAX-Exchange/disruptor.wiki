# The results of latency and throughput testing against a queue implementation

# Performance Results (Disruptor 1.x)

We tested the performance of the disruptor in a number of graph configurations and measured the latency and throughput against a queue-based implementation.

# Configurations

## Unicast: 1P – 1C

![Unicast: 1P – 1C](http://lmax-exchange.github.io/disruptor/resources/images/unicast1p1c.png)

## Three Step Pipeline: 1P – 3C

![Three Step Pipeline: 1P – 3C](http://lmax-exchange.github.io/disruptor/resources/images/threestep1p3c.png)

## Sequencer: 3P – 1C

![Sequencer: 3P – 1C](http://lmax-exchange.github.io/disruptor/resources/images/sequencer3p1c.png)

## Multicast: 1P – 3C

![Multicast: 1P – 3C](http://lmax-exchange.github.io/disruptor/resources/images/multicast1p3c.png)

## Diamond: 1P – 3C

![Diamond: 1P – 3C](http://lmax-exchange.github.io/disruptor/resources/images/diamond1p3c.png)

# Throughput Performance Testing

As a reference we choose Doug Lea’s excellent [java.util.concurrent.ArrayBlockingQueue](http://download.oracle.com/javase/1.5.0/docs/api/java/util/concurrent/ArrayBlockingQueue.html) which has the highest performance of any bounded queue based on our testing.  The tests are conducted in a blocking programming style to match that of the Disruptor.  The tests cases detailed below are available in the Disruptor open source project.  

**Note:** running the tests requires a system capable of executing at **least 4 threads** in parallel.

### Nehalem 2.8Ghz – Windows 7 SP1 64-bit

Comparative throughput (in ops per sec)

<table>
 <tr><th/><th>Array Blocking Queue</th><th>Disruptor</th></tr>
 <tr><td>Unicast: 1P – 1C</td><td>5,339,256</td><td>25,998,336</td></tr>
 <tr><td>Pipeline: 1P – 3C</td><td>2,128,918</td><td>16,806,157</td></tr>
 <tr><td>Sequencer: 3P – 1C</td><td>5,539,531</td><td>13,403,268</td></tr> 
 <tr><td>Multicast: 1P – 3C</td><td>1,077,384</td><td>9,377,871</td></tr>
 <tr><td>Diamond: 1P – 3C</td><td>2,113,941</td><td>16,143,613</td></tr>
</table>

### Sandy Bridge 2.2Ghz – Linux 2.6.38 64-bit

Comparative throughput (in ops per sec)

<table>
 <tr><th/><th>Array Blocking Queue</th><th>Disruptor</th></tr> 
 <tr><td>Unicast: 1P – 1C</td><td>4,057,453</td><td>22,381,378</td></tr>
 <tr><td>Pipeline: 1P – 3C</td><td>2,006,903</td><td>15,857,913</td></tr>
 <tr><td>Sequencer: 3P – 1C</td><td>2,056,118</td><td>14,540,519</td></tr>
 <tr><td>Multicast: 1P – 3C</td><td>260,733</td><td>10,860,121</td></tr>
 <tr><td>Diamond: 1P – 3C</td><td>2,082,725</td><td>15,295,197</td></tr>
</table>

# Latency Performance Testing

To measure latency we take the three stage pipeline and generate events at less than saturation.  This is achieved by waiting 1 microsecond after injecting an event before injecting the next and repeating 50 million times.  To time at this level of precision it is necessary to use time stamp counters from the CPU.  We choose CPUs with an invariant TSC because older processors suffer from changing frequency due to power saving and sleep states.  Intel Nehalem and later processors use an invariant TSC which can be accessed by the latest Oracle JVMs running on Ubuntu 11.04.  No CPU binding has been employed for this test.
For comparison we use the `ArrayBlockingQueue` once again. 

We could have used [ConcurrentLinkedQueue](http://download.oracle.com/javase/1.5.0/docs/api/java/util/concurrent/ConcurrentLinkedQueue.html) which is likely to give better results but we want to use a bounded queue implementation to ensure producers do not outpace consumers by creating back pressure.  

The results below are for 2.2Ghz Core i7-2720QM running Java 1.6.0_25 64-bit on Ubuntu 11.04.

<table>
 <tr><th/><th>Array Blocking Queue (ns)</th><th>Disruptor (ns)</th></tr>
 <tr><td>Mean Latency</td><td>32,757</td><td>52</td></tr>
 <tr><td>99% observations less than</td><td>2,097,152</td><td>128</td></tr>
 <tr><td>99.99% observations less than</td><td>4,194,304</td><td>8,192</td></tr>
</table>

Mean latency per hop for the Disruptor comes out at 52 nanoseconds compared to 32,757 nanoseconds for `ArrayBlockingQueue`.  Profiling shows the use of locks and signalling via a condition variable are the main cause of latency for the `ArrayBlockingQueue`. 

**Note:** It is worth playing with JVM configuration in conjunction with different settings for Hyper Threading, C States, SMI Interrupts and binding the JVM threads to specific core groups away from system interrupts.  These changes can make a significant difference to latency results.
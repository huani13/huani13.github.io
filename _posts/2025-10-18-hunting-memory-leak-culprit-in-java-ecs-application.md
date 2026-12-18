---
layout: post
title: 'Hunting `Memory Leak` Culprit in Java ECS Application'
tags: [software-engineering, aws]
---
*Originally published on [Medium](https://medium.com/@huanihusni1/hunting-memory-leak-culprit-in-java-ecs-application-6fc9cf2c151e) on 18 October 2025.*

## Introduction

Java is well-known for its memory management due to its robust garbage collector, making it easy for developers to develop applications without having to worry about explicit memory allocation. Recently, my team and I encountered this very issue, ‘memory leak’ in one of our Java application running on AWS ECS. We noticed that the memory utilization of the service was slowly, but steadily increasing, starting from 20% and reaching 80%.

<figure>
  <img src="/assets/images/memory-leak-ecs/01-ecs-memory-increasing.png" alt="ECS memory utilization graph slowly increasing over time">
  <figcaption>ECS Java application memory slowly increasing</figcaption>
</figure>

We have an alarm for memory utilization metric, and every couple of weeks the alarm is triggered, and the solution at the time was to redeploy the service and the memory will start again at a low value. The service was first created 3 years ago by a different team, and the memory utilization issue was just as old. Even though the issue is not critical, we would like to solve the issue. So we started investigating.

## First Suspect: Java Heap Memory Leak

Naturally, I started by suspecting the issue to be on java memory.

### Check Memory Dump

The first thing that I did was analyze heap memory dump. Creating a memory dump can be done using **jmap** command.

```bash
jmap -dump:live,format=b,file=/tmp/dump.hprof <pid>
```

Memory dump is analyzed using eclipse memory analyzer. Upon analyzing, the result doesn’t present any sign of memory leak, because it didn’t have any particular object with high memory size.

<figure>
  <img src="/assets/images/memory-leak-ecs/02-heap-dump-analysis.png" alt="Heap dump analysis in Eclipse Memory Analyzer">
  <figcaption>Heap dump analysis in Eclipse Memory Analyzer</figcaption>
</figure>

Comparing two memory dumps with one day apart yields the same result, even though the ECS memory utilization increased in between the two dumps.

<figure>
  <img src="/assets/images/memory-leak-ecs/03-heap-dump-comparison.png" alt="Comparison of two heap dumps taken one day apart">
  <figcaption>Two Heap dump comparison</figcaption>
</figure>

### Check JFR Recording

Next, I tried to analyze with **JFR** (Java Flight Recorder) and **JMC** (Java Mission Control). JFR and JMC can be used to analyze information regarding JVM. To create JFR recording, I used the command:

```bash
jcmd <pid> JFR.start duration=3600s filename=recording.jfr
```

The recording is then analyzed using JMC.

<figure>
  <img src="/assets/images/memory-leak-ecs/04-jmc-recording.png" alt="JFR recording opened in Java Mission Control">
  <figcaption>JMC recording analysis</figcaption>
</figure>

Looking into the result, particularly the memory section, I didn’t find any strange behavior. The application memory appeared to stay within a reasonable range, whereas the ECS memory utilization increased during the duration of the recording.

### Manual Trigger GC

Lastly, I tried to trigger java garbage collection manually. This is a desperate attempt to make sure whether the java memory is increasing or not. I put manual garbage collection trigger (`Sytem.gc()`) in different parts of the code, and enabled garbage collector log by adding the argument `-XX:+PrintGCDetails`. Unsurprisingly, I noticed that java memory did not increase even after a day of running. The garbage collection runs fine, but the ECS memory utilization is still increasing steadily.

<figure>
  <img src="/assets/images/memory-leak-ecs/05-gc-log-vs-ecs-memory.png" alt="Garbage collection log next to the ECS memory utilization graph">
  <figcaption>[Top] Garbage collection log show the memory stayed around 144MB. [Bottom] ECS memory utilization still increasing in the same timeframe</figcaption>
</figure>

## Second Suspect: Docker Memory and Kernel

After the first suspect, I was aimlessly exploring the issue, until I stumbled across a few similar issues people faced and shared:

1. <https://github.com/aws/amazon-ecs-agent/issues/3594>
2. <https://github.com/aws/amazon-ecs-agent/issues/3323>
3. <https://github.com/aws/amazon-ecs-agent/issues/280>
4. <https://github.com/aws/containers-roadmap/issues/536>
5. <https://github.com/nats-io/nats-server/issues/6006>
6. <https://medium.com/@bobzsj87/demist-the-memory-ghost-d6b7cf45dd2a>

The problem is related to how docker shows memory utilization. The brief summary of the issue is:

- Memory utilization reading of ECS is done through command Docker Stats
- This command include kernel filesystem cache (**dentry** & **inode**)
- This cache will grow if the application often create file inside the docker container (usually a short lived file)

To prove if our issue is the same, I need to run a specific drop cache command:

```bash
echo 3 | sudo tee /proc/sys/vm/drop_caches
```

Reference: [ref 1](https://unix.stackexchange.com/questions/17936/setting-proc-sys-vm-drop-caches-to-clear-cache) and [ref 2](https://www.kernel.org/doc/Documentation/sysctl/vm.txt)

This command supposedly will drop the filesystem cache. Unfortunately, we run our service on ECS fargate (a serverless container service offering from AWS), so we don’t have access to the underlying host. Therefore, I created one new ECS service based on EC2, so that I have access to the underlying host and can run the drop cache command.

Fortunately, the memory of ECS did decrease significantly after I ran the command. This was relieving because it shows that we were moving in the right direction.

<figure>
  <img src="/assets/images/memory-leak-ecs/06-drop-cache-memory.png" alt="ECS memory utilization dropping sharply after the drop cache command">
  <figcaption>Memory utilization drop after running drop cache command</figcaption>
</figure>

The puzzling part was, in our java code, there is no explicit code where the application creates a new file. I suspected there is a java library we use that is creating a temporary file internally, but understanding this is not obvious without prior knowledge of all the library.

## Investigating Filesystem Cache Issue

Since the issue is on filesystem cache, I took a closer look into cache statistics, using command:

```bash
cat /proc/slabinfo
```

Below is the result:

<figure>
  <img src="/assets/images/memory-leak-ecs/07-slabinfo-before-after.png" alt="slabinfo output before and after clearing the cache">
  <figcaption>Analyzing cache statistics before and after running clear cache command</figcaption>
</figure>

Comparing both the cache statistics before clearing the cache and after, I noticed that the dentry count reduced significantly. I also noticed the drop of the memory utilization which should account for the dentry count.

To understand where the cache is coming from, I utilized a tool called **strace**. **Strace** is used to track system call made by the application. In my case, I track the system call related to file operation. The command to track strace file operation is:

```bash
strace -p <pid> -e trace=file -f -ttt -o strace_output.txt
```

Below is the output snippet.

<figure>
  <img src="/assets/images/memory-leak-ecs/08-strace-file-ops.png" alt="strace output filtered to file operations, showing /tmp/imageio files">
  <figcaption>Strace output with filter for file system operation</figcaption>
</figure>

In the output log, a lot of files were created by the application with prefix /tmp/imageio, and then it was deleted shortly after.

Then, I run another strace command, this time without the filtering of tracking only filesystem call. The command is

```bash
strace -p <pid> -f -ttt -s 1000 -o strace_output.txt
```

Below is the output snippet.

<figure>
  <img src="/assets/images/memory-leak-ecs/09-strace-full.png" alt="Unfiltered strace output showing a temporary PNG file being written and deleted">
  <figcaption>Strace output without filter</figcaption>
</figure>

In this output log, it can be seen that the application creates a temporary file, writes into it, and then deletes it. There is a “PNG” keyword that always exists in the write operation, and with the addition of the file prefix “imageio”, indicates that the file created is used to temporarily store image file. This output log also shows me the java application log, so we can trace what process is triggering this behavior.

It turns out that the library causing the cache is **google.zxing**, which we use to generate QR image. This library internally uses ImageIO, which internally creates temporary file to store stream output. We use this specific function:

```java
MatrixToImageWriter.writeToStream()
```

<figure>
  <img src="/assets/images/memory-leak-ecs/10-zxing-temp-file.png" alt="Library source code that creates a temporary file">
  <figcaption>Library code internally create file</figcaption>
</figure>

Luckily for us, there is a simple configuration to disable the temporary file behavior, which is:

```java
ImageIO.setUseCache(false)
```

Comparing two services, one with and one without the additional imageio configuration, the memory utilization characteristics look like this:

<figure>
  <img src="/assets/images/memory-leak-ecs/11-memory-old-vs-new.png" alt="Memory utilization of the old code rising while the new code stays flat">
  <figcaption>Memory utilization for [TOP] old code and [BOTTOM] new code</figcaption>
</figure>

Over a duration of 5 days, the new code memory barely increased by 0.1%, while the old code increased by 3%. It is safe to say that our memory problem has been solved.

## Miscellaneous

To replicate the issue, I created one extreme example, which is a server code with an endpoint that does nothing but create thousands of temporary files and return a simple response. Take a look at this java code:

<figure>
  <img src="/assets/images/memory-leak-ecs/12-java-temp-file-code.png" alt="Java endpoint that creates thousands of temporary files">
</figure>

When deployed to ECS and I triggered the endpoint, it yields this memory utilization graph.

<figure>
  <img src="/assets/images/memory-leak-ecs/13-java-memory-graph.png" alt="ECS memory utilization stepping up each time the Java endpoint is hit">
</figure>

From the graph, it can be observed that the memory utilization is increased every time the endpoint is hit.

This issue is not unique to java application, but any application running on linux docker container could suffer from this issue. I have tried this on python and go, and it shows similar results.

Python code and memory result:

<figure>
  <img src="/assets/images/memory-leak-ecs/14-python-temp-file-code.png" alt="Python endpoint that creates temporary files">
</figure>

<figure>
  <img src="/assets/images/memory-leak-ecs/15-python-memory-graph.png" alt="ECS memory utilization increasing for the Python example">
</figure>

Go code and memory result:

<figure>
  <img src="/assets/images/memory-leak-ecs/16-go-temp-file-code.png" alt="Go endpoint that creates temporary files">
</figure>

<figure>
  <img src="/assets/images/memory-leak-ecs/17-go-memory-graph.png" alt="ECS memory utilization increasing for the Go example">
</figure>

In our case, we are able to solve the issue because our application uses file operation unintentionally. But if the application logic frequently needs to read/create a file, then there is no easy solution to fix this. Referring to [Demist the Memory Ghost by Bob Zhou](https://medium.com/@bobzsj87/demist-the-memory-ghost-d6b7cf45dd2a), there are 3 possible solution:

1. Clean the memory periodically, this is not possible in ECS fargate
2. Refactor the code to not create temporary file
3. Create custom metrics that read the “correct” memory utilization

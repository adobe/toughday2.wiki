## Basics
In Toughday2, there is usually a mapping of 1:1 from a Test to a Class. This doesn't necessarily have to be the case, since you can write your own Test Runner, but at the moment this is the general best practice.

One thing to always keep in mind, is that your tests are in most of the cases going to be executed in a multithreaded and possibly distributed way. While Toughday2 helps you to make this as transparent as possible, while allowing fine grained control over what you share between threads and what you keep local, you still have to take it into account when you design your tests.

The state of the test (PASSED/FAILED/SKIPPED) is not controller directly from within the code, it's determined by how the test is finishes. Similar to JUnit, the states are determined as follows:
* **PASSED** if no exception/throwable was thrown outside of the test during the execution. (If you catch the exception in the test and it's propagated, then they don't fail the test)
* **FAILED** any exception/throwable was thrown outside of the test, except `SkippedTestException`
* **SKIPPED** `SkippedTestException` was thrown outside of the test

## Workflow diagram

*TODO*

## Hello World! Test

A very basic Hello World Test, would look as follows:

```java
package com.adobe.qe.toughday.helloworld;

import com.adobe.qe.toughday.api.core.AbstractTest;
import com.adobe.qe.toughday.api.core.SequentialTest;

public class HelloWorld extends SequentialTest {

    @Override
    public void test() throws Throwable {
        logger().info("Hello World!");
        Thread.sleep(40);
    }

    @Override
    public AbstractTest newInstance() {
        return new HelloWorld();
    }
}
```
Let's analyse every part of this test.
First of all, the imports: You can see that we are using from the Toughday2 core only API classes (marked with the *.api.* in the package name). This is important, because it ensures us that our test is going to work with future versions, as developers will strive to maintain backwards compatibility for these classes (see [link](https://git.corp.adobe.com/QE/toughday2/wiki/Writing-Extensions#whats-api-and-whats-not) )

Then, we define our `HelloWorld` test class, which extends `SequentialTest`. Here, we are following the best practice and keeping a 1:1 mapping between the test and the class. We are extending the `SequentialTest`, because we don't want to write our own Test Runner (TODO add link), we just want to implement one method, do some work there and that's it. The `SequentialTest` will give us exactly that, a method named `test`, where we can add our test implementation and it will take care of using the appropriate test runner which knows how to execute and benchmark it.

In the `test` method, we are using the API to get the specific logger for the current test, where we are writing our "Hello World!" message. Toughday2 will create log files for each test with the following pattern `toughday_${TEST_NAME}_${DATETIME}.log`. Then, we are doing a `Thread.sleep(40)` call to simulate some work being done do get some relevant benchmarks.

**IMPORTANT!** You shouldn't use Toughday2 for writing tests intended for microbenchmarking. Your results will not be reliable. Toughday2 is designed for operations which take longer then a few milliseconds (e.g. HTTP requests). If you want to microbenchmarking, for e.g. see how long it takes to do `1+2` in Java, then Toughday2 is most likely not the tool to do that, for multiple reasons.

Then, our test implements the `newInstance` method, which is going to be used by the Toughday2 core to create clones of your test in order to distribute them across threads. This is where you control which resources are shared between threads and which are not.

### Constructors
Toughday2 uses the default constructor to create the first instance of a test, before the cloning process, so all tests need to have it. If you create your own constructor to be used in the `newInstance`, you will also have to declare the default constructor as well.
If you are using Maven to build your extension JAR, Toughday2 will let you know using a failed JUnit test if you broke this DSL rule.

**DSL Rule:**
* All Tests must have the default constructor (a public constructor with no arguments), either implicitly defined by the compiler, or explicitly by the author of the test.

## Configuration parameters (Properties)
ToughDay2 allows you to inject parameters from the external configuration (CLI and YAML file for now) into your test, to make them more generic. For this you have the `@ConfigArgSet` and `@ConfigArgGet` annotations.
Let's inject a parameter into our `HelloWorld` test:

```java
package com.adobe.qe.toughday.helloworld;

import com.adobe.qe.toughday.api.annotations.ConfigArgGet;
import com.adobe.qe.toughday.api.annotations.ConfigArgSet;
import com.adobe.qe.toughday.api.core.AbstractTest;
import com.adobe.qe.toughday.api.core.SequentialTest;

public class HelloWorld extends SequentialTest {
    private String myName;

    public HelloWorld() {}

    public HelloWorld(String myName) {
        this.myName = myName;
    }

    @Override
    public void test() throws Throwable {
        logger().info("Hello World! I'm " + myName + ".");
        Thread.sleep(40);
    }

    @Override
    public AbstractTest newInstance() {
        return new HelloWorld(myName);
    }

    @ConfigArgSet(required = false, defaultValue = "Bob", desc = "What's your name?")
    public void setMyName(String myName) {
        this.myName = myName;
    }

    @ConfigArgGet
    public String getMyName() {
        return myName;
    }
}
```
As you can see, we added two public methods:
* The setter `setMyName` annotated with `@ConfigArgSet`, optional (`required=false`), with the default value `Bob` and the description "What's your name?"
* The getter `getMyName` annotated with `@ConfigArgGet`.
This will allow us to configure our test from the CLI for example `--add HelloWorld myname=Andrei` or from the YAML config respectively.
This will also give you an entry in the help message for your test as follows:
```
...
Property                  Default     Description                     
myname=val (optional)     Bob         What's your name?   
...
```


**DSL Rules:**

* Annotated setter and getter methods must be public
* Annotated setters must have only one parameter and the parameter must be of type `String`
* Annotated getter must have a non void return type

These rules are also verified using JUnit tests, so if you build your extension using maven and the default parent pom, you will know easily if you broke any of them.


**Best Practice:**

Don't put too much logic in the setters, as they can be called multiple times, for example if you have a CLI as follows `--add HelloWorld --config HelloWorld myname=Andrei` your setter will be called twice: 1. With the default value when `--add` is evaluated and 2. with the value `Andrei` when `--config` is evaluated. It's ok to do some parsing of the received argument, but if you want to do more then that, it's best to defer that logic to either the test, or the Setup/Before/After methods.

## Setup/Before/After annotations

Similar to JUnit, Toughday2 gives you additional methods aside from the test method. These methods can be annotated with one of following methods:
* `@Setup` the code from this method is executed only once, regardless of the number of threads; after the configurations were injected; before any other method
* `@Before` the code from this method is executed every time, before the actual test part
* `@After` the code from this method is executed every time, after the actual test part

These methods are not benchmarked as part of the test, so you can use them for any pre-processing you need, without it interfering with your benchmark.

**DSL Rules:**
* Annotated methods need to be either private or final
* Annotated methods must not have parameters

Adding some of these methods to our test would look something like this:
```java
package com.adobe.qe.toughday.helloworld;

import com.adobe.qe.toughday.api.annotations.Before;
import com.adobe.qe.toughday.api.annotations.After;
import com.adobe.qe.toughday.api.annotations.Setup;
import com.adobe.qe.toughday.api.annotations.ConfigArgGet;
import com.adobe.qe.toughday.api.annotations.ConfigArgSet;

import com.adobe.qe.toughday.api.core.AbstractTest;
import com.adobe.qe.toughday.api.core.SequentialTest;

public class HelloWorld extends SequentialTest {
    private String myName;

    public HelloWorld() {}

    public HelloWorld(String myName) {
        this.myName = myName;
    }

    @Setup
    public final void setup() {
        logger().info("Building a room...");
    }

    @Before
    public final void before() {
        logger().info("Entering the room...");
    }

    @Override
    public void test() throws Throwable {
        logger().info("Hello World! I'm " + myName);
        Thread.sleep(40);
    }

    @After
    public final void after() {
        logger().info("Exiting the room...");
    }

    @Override
    public AbstractTest newInstance() {
        return new HelloWorld(myName);
    }

    @ConfigArgSet(required = false, defaultValue = "Bob", desc = "What's your name?")
    public void setMyName(String myName) {
        this.myName = myName;
    }

    @ConfigArgGet
    public String getMyName() {
        return myName;
    }
}
```

## Benchmark.mesure(...)

### Basics
Aside from the out of the box benchmarks that you get for the test, you can have more fine grained ones using the benchmarking API.
Let's take our initial test method and break apart the sleep of 40ms, into two sleep calls of 10ms each and another one for speaking of 20ms, that we would like to measure separately. This would look something like:
```java
...
    @Override
    public void test() throws Throwable {
        benchmark().measure(this, "Inhale", () -> {
            Thread.sleep(10);
        });
        benchmark().measure(this, "Speaking", ()-> {
            logger().info("Hello World! I'm " + myName);
            Thread.sleep(20);
        });
        benchmark().measure(this, "Exhale", () -> {
            Thread.sleep(10);
        });
    }
...
```

The raw publishing in csv will look as follows:

```
Name,Status,Thread,Start Timestamp,End Timestamp,Duration,Data
HelloWorld.Inhale,PASSED,20,2018-03-13T17:00:48.433,2018-03-13T17:00:48.444,11.0,
HelloWorld.Speaking,PASSED,20,2018-03-13T17:00:48.444,2018-03-13T17:00:48.465,20.0,
HelloWorld.Exhale,PASSED,20,2018-03-13T17:00:48.465,2018-03-13T17:00:48.477,11.0,
HelloWorld,PASSED,20,2018-03-13T17:00:48.433,2018-03-13T17:00:48.477,44.0,
```

As you can see, you get benchmarks/results for every step in the test and the benchmark/result for the whole test.

There are multiple flavours (overloads) of the `Benchmark.measure` method. One in particular is more interesting. Let's assume we have don't have `Thread.sleep` and instead we have a method called `doWork()` from an worker object. Then we can rewrite our test as follows:
```
...
    @Override
    public void test() throws Throwable {
        benchmark().measure(this, "Inhale", worker).doWork();
        benchmark().measure(this, "Speaking", ()-> {
            logger().info("Hello World! I'm " + myName);
            worker.doWork();
        });
        benchmark().measure(this, "Exhale", worker).doWork();
    }
...
```
Giving us the same result as before in the raw publishing.
We can also combine the different flavours of this in any way we want, look at the following example:
```java
benchmark().measure(this, "Step0", worker).doWork();
benchmark().measure(this, "Step1", (TestResult<Object> step1Result) -> {
    benchmark().measure(step1Result.getTest(), "SubStep1", (TestResult<Object> subStep1Result) -> {
        benchmark().measure(subStep1Result.getTest(), "SubSubStep1", worker).doWork();
        benchmark().measure(subStep1Result.getTest(), "SubSubStep2", worker).doWork();
        benchmark().measure(subStep1Result.getTest(), "SubSubStep3", worker).doWork();
    });
    benchmark().measure(step1Result.getTest(), "SubStep2", worker).doWork();
    benchmark().measure(step1Result.getTest(), "SubStep3", worker).doWork();
    benchmark().measure(step1Result.getTest(), "SubStep4", worker).doWork();
});
benchmark().measure(this, "Step2", (TestResult<Object> step2Result) -> {
    benchmark().measure(step2Result.getTest(), "SubStep5", worker).doWork();
    benchmark().measure(step2Result.getTest(), "SubStep6", worker).doWork();
    benchmark().measure(step2Result.getTest(), "SubStep7", worker).doWork();
});
```
The raw results would look as follows:
```
Name,Status,Thread,Start Timestamp,End Timestamp,Duration,Data
HelloWorld.Step0,PASSED,20,2018-03-13T17:47:44.392,2018-03-13T17:47:44.436,43.0,
HelloWorld.Step1.SubStep1.SubSubStep1,PASSED,20,2018-03-13T17:47:44.436,2018-03-13T17:47:44.479,42.0,
HelloWorld.Step1.SubStep1.SubSubStep2,PASSED,20,2018-03-13T17:47:44.479,2018-03-13T17:47:44.523,43.0,
HelloWorld.Step1.SubStep1.SubSubStep3,PASSED,20,2018-03-13T17:47:44.523,2018-03-13T17:47:44.568,44.0,
HelloWorld.Step1.SubStep1,PASSED,20,2018-03-13T17:47:44.436,2018-03-13T17:47:44.568,132.0,
HelloWorld.Step1.SubStep2,PASSED,20,2018-03-13T17:47:44.569,2018-03-13T17:47:44.612,43.0,
HelloWorld.Step1.SubStep3,PASSED,20,2018-03-13T17:47:44.612,2018-03-13T17:47:44.657,44.0,
HelloWorld.Step1.SubStep4,PASSED,20,2018-03-13T17:47:44.657,2018-03-13T17:47:44.702,44.0,
HelloWorld.Step1,PASSED,20,2018-03-13T17:47:44.436,2018-03-13T17:47:44.702,265.0,
HelloWorld.Step2.SubStep5,PASSED,20,2018-03-13T17:47:44.702,2018-03-13T17:47:44.746,44.0,
HelloWorld.Step2.SubStep6,PASSED,20,2018-03-13T17:47:44.747,2018-03-13T17:47:44.789,42.0,
HelloWorld.Step2.SubStep7,PASSED,20,2018-03-13T17:47:44.789,2018-03-13T17:47:44.833,43.0,
HelloWorld.Step2,PASSED,20,2018-03-13T17:47:44.702,2018-03-13T17:47:44.833,131.0,
HelloWorld,PASSED,20,2018-03-13T17:47:44.392,2018-03-13T17:47:44.833,441.0,
```

**NOTE:** The examples above were executed using only one thread so the results would be clear. In a multithreaded run, results from multiple threads would intersect.

### Data Field
The Data field is a freeform field where you can put data which is particular for your benchmarks. In the raw CSV publishing it is represented as an embedded JSON, but that's only an implementation detail of the CSVPublisher. You can put any object as the data for the Data field.
Let's look at the following examples:
```java
benchmark().measure(this, "Speaking", (TestResult<Object> result)-> {
    result.withData(Collections.singletonMap("myproperty", "myvalue"));
    logger().info("Hello World! I'm " + myName);
    Thread.sleep(20);
});
```

```java
class MyData {
    private String myproperty;

    public MyData(String myValue) { this.myproperty = myValue; }

    public String getMyProperty() { return myproperty; }
}

benchmark().measure(this, "Speaking", (TestResult<Object> result)-> {
    result.withData(new MyData("myvalue"));
    logger().info("Hello World! I'm " + myName);
    Thread.sleep(20);
});
```

They will both produce the following result:

```
HelloWorld.Speaking,PASSED,20,2018-03-14T12:52:56.013,2018-03-14T12:52:56.036,23.0,{""myproperty"":""myvalue""}"
```

A bit of inside into the CSVPublisher implementation detail, it uses GSON for converting the data field into a JSON object. In the tutorial for writing Publishers you can see how you can access the data object.

### Proxies

#### Basics
We are now going to study a bit how a particular flavour of the `Bechmark.measure(...)` works and how we can extend that functionality.

We are interested now in the flavour which looks as follows `benchmark().measure(this, "Operation", worker).doWork();`. At first sight, this looks a bit like magic, we are calling a method for the argument of another function and somehow this benchmarks it. 

Let's peek behind the curtain: What actually happens, is that `benchmark().measure(this, "Operation", worker)` returns a proxy/wrapper object for my `worker` object, where the `doWork()` method was overridden to benchmark the call to the actual `doWork()` method and then put the result in the Toughday2's `RunMap`.

At this point, the question is probably: How do you create subclasses and override methods for any class, even for those that you've never seen? The answer is: For classes that you know, you can simply subclass them in your extension jar, and for the other ones you can do on the fly code generation, with the help of `Mockito`.

Let's study both methods.

#### Writing a simple proxy
Let's assume the following Worker class: 
```java
public class Worker {
    public long doWork() throws Throwable { return doWork(40); }
    public long doWork(long millis) throws Throwable { Thread.sleep(millis); return millis; }
}
```
A simple proxy, implemented with only classic Java language features looks as follows:

```java
import com.adobe.qe.toughday.api.core.AbstractTest;
import com.adobe.qe.toughday.api.core.benchmark.Benchmark;
import com.adobe.qe.toughday.api.core.benchmark.Proxy;
import com.adobe.qe.toughday.api.core.benchmark.ResultInfo;
import com.adobe.qe.toughday.api.core.benchmark.TestResult;

import java.util.Collections;

public class WorkerProxy extends Worker implements Proxy<Worker> {
    private AbstractTest test;
    private Worker target;
    private Benchmark benchmark;

    @Override
    public long doWork(long millis) throws Throwable {
        ResultInfo<Long, Object> result = benchmark().computeTestResult(test, (TestResult<Object> testResult) -> {
            return super.doWork(millis);
        });

        TestResult currentTestResult = result.getTestResult();
        currentTestResult.withData(Collections.singletonMap("sleep", millis));
        benchmark().getRunMap().record(currentTestResult);

        if(result.getThrowable() != null) { throw result.getThrowable(); }
        return result.getReturnValue();
    }

    /* ----------------- Proxy Interface implementation --------------------------- */
    @Override
    public void setTest(AbstractTest test) { this.test = test; }

    @Override
    public void setTarget(Worker target) { this.target = target; }

    @Override
    public void setBenchmark(Benchmark benchmark) { this.benchmark = benchmark; }

    @Override
    public Benchmark benchmark() { return benchmark; }
    /* --------------------------------------------------------------------------- */
}
```

There are a few things happening in the proxy, so let's take them one by one:
1. We are extending the Worker class. This ensures that a cast from our proxy to the original class works and can be done implicitly.
2. We are implementing the `Proxy` interface, provided by the Toughday2 core. This allows the core to inject informations about the test, the original object being proxied and the benchmark object into your proxy object. There is a bit of boilerplate code to be written here, because we don't have multiple inheritance in Java. It's not mandatory to implement the `Proxy` interface, but then it's up to you to get the injected information from somewhere else.
3. We are doing the actual proxying. We are overriding the `doWork(long millis)` method to "hijack" the call and be able to benchmark it, using the `benchmark().computeTestResult(...)`(which is also used by all of the default implementations of the `benchmark().measure(...)`) and also capture the parameter. The `computeTestResult(...)` method, returns a triplet composed of: the return value from inside the lambda, any exception if it was thrown and the `TestResult` object. When we are writing a proxy like this, it becomes our responsibility to correctly record the test result in the `RunMap` and to treat the return value or exception if thrown.

Then our calls would look something like these:
```java
public void test() throws Throwable {
   ...
   benchmark().measure(this, "Inhale", worker, new WorkerProxy()).doWork(37);
   benchmark().measure(this, "Pause", worker, new WorkerProxy()).doWork();
   ...
}
```
And the results like as follows:
```
   HelloWorld.Inhale,PASSED,20,2018-03-15T15:04:02.822,2018-03-15T15:04:02.862,40.0,"{""sleep"":37}"
   HelloWorld.Pause,PASSED,20,2018-03-15T15:04:02.862,2018-03-15T15:04:02.904,42.0,"{""sleep"":40}"
```

We probably don't like the fact that we need to create a new instance, or give the proxy as a parameter for every call that we do as it is now. In this case, ToughDay2 allows us to register the proxy class and we can do that in the constructor, for example:

```java
public HelloWorld() {
   benchmark().registerClassProxy(Worker.class, WorkerProxy.class);
}

public void test() throws Throwable {
   ...
   benchmark().measure(this, "Inhale", worker).doWork(37);
   benchmark().measure(this, "Pause", worker).doWork();
   ...
}
```
Now, everywhere Toughday2 encounters the `Worker` class in a `Benchmark.measure` call in the test, it will use our `WorkerProxy` class. And the results will look the same.

**DSL Rules**:
* All registered proxy classes need to be public
* All registered proxy classes need to have public constructor with no arguments

These rules are not checked using an automated test, but they will fail at runtime if you try to register a proxy that does not follow them. Still, you can use the proxies that don't follow the above rules directly as parameters to the `Benchmark.measure` calls.

**Best Practice:**
* As much as possible try to override the most generic method. This ensures you that you need to write less code for more benefit. As you've seen in the example, we proxied the `doWork(long millis)` method, insted of the `doWork()` and it works for both.

As you've already seen, there is a bit more code to write and a little more complex for implementing proxies so there is no clear guideline when should you work inline with the `TestResult` or when to write a proxy. It needs to be taken case by case and the trade-off is between reusability and simplicity.

#### Generated proxies
So we've seen how we can write proxies for any known class using just Java classic language features, but this doesn't allow us to create proxies for classes that we've never seen yet, but we know that are going to exist.
For example how is ToughDay2 able to benchmark almost any function call, without knowing my class? The answer is code generation. In Java you can dynamically create classes at runtime. This means that for any class that we'll see, we can dynamically create a subclass at runtime and override it's method in order to benchmark it. This it's pretty easy to do with the right library. Toughday2 uses Mockito, which in turn uses ByteBuddy, but there are other libraries out there, like CGLib. We chose Mockito, because it was the easiest one to use, but in the end it the library doesn't matter that much. They all do the same thing, with different APIs.

So let's take a concrete example. Our `Worker` class, we know that there's going to be a subclass of it at some point in the future. So how can we still "hijack" the calls to the the `doWork` method to inject our code?
Well, that would look like this using Mockito:

```java
public class EnhancedWorker extends Worker {
    public long muchWork(long millis) throws Throwable {
        doWork(millis);
        System.out.println("I am exhausted!");
        return millis;
    }
}

...
    private <T extends Worker> T createProxy(Worker worker) throws Throwable {
        Worker proxy = Mockito.spy(worker);
        Mockito.doAnswer(new Answer<Long>() {
            @Override
            public Long answer(InvocationOnMock invocationOnMock) throws Throwable {
                long millis = invocationOnMock.getArgument(0);
                System.out.println("Working for " + millis);
                return (Long) invocationOnMock.callRealMethod();
            }
        }).when(proxy).doWork(Mockito.anyLong());
        return (T) proxy;
    }
...

EnhancedWorker worker = new EnhancedWorker();
EnhancedWorker proxy = createProxy(worker);

proxy.muchWork(100);
```

This will print the following:

```
Sleeping for 100
I am exhausted!
```

As you can see, this is pure Java code and calls to the Mockito API. We will properly integrate this into our Toughday2 codebase in the next section about [Proxy Factories](Writing-Tests#proxy-factory).

#### Proxy Factory
Proxy Factories are a mechanism that allows you to do more for creating a proxy than just providing a class with a default constructor. Sometimes this is enough and you don't need factories, but other times it's not. So let's look at some of the cases when it's not enough.

**Simple Proxy**

Let's go back for a second to our earlier example, when we wrote our first [proxy](Writing-Tests#writing-a-simple-proxy) and let's assume that for some reason, our proxy required a constructor parameter.
```java
import com.adobe.qe.toughday.api.core.AbstractTest;
import com.adobe.qe.toughday.api.core.benchmark.Benchmark;
import com.adobe.qe.toughday.api.core.benchmark.Proxy;
import com.adobe.qe.toughday.api.core.benchmark.ResultInfo;
import com.adobe.qe.toughday.api.core.benchmark.TestResult;

import java.util.Collections;

public class WorkerProxy extends Worker implements Proxy<Worker> {
    private AbstractTest test;
    private Worker target;
    private Benchmark benchmark;
    private String info;   

    public WorkerProxy(String info) {
        this.info = info
    }

    @Override
    public long doWork(long millis) throws Throwable {
        ResultInfo<Long, Object> result = benchmark().computeTestResult(test, (TestResult<Object> testResult) -> {
            return super.doWork(millis);
        });

        TestResult currentTestResult = result.getTestResult();
        currentTestResult.withData(Collections.singletonMap("sleep", millis));
        benchmark().getRunMap().record(currentTestResult);

        if(result.getThrowable() != null) { throw result.getThrowable(); }
        return result.getReturnValue();
    }

    /* ----------------- Proxy Interface implementation --------------------------- */
    @Override
    public void setTest(AbstractTest test) { this.test = test; }

    @Override
    public void setTarget(Worker target) { this.target = target; }

    @Override
    public void setBenchmark(Benchmark benchmark) { this.benchmark = benchmark; }

    @Override
    public Benchmark benchmark() { return benchmark; }
    /* --------------------------------------------------------------------------- */
}
```

At this point I can no longer do:
```java
benchmark().registerClassProxy(Worker.class, WorkerProxy.class);
```
because my proxy class no longer has a public constructor with no parameters as our DSL requires.
In this case the answer is the `ProxyFactory` interface that we can implement.
Which would look as follows:
```java
public class WorkerProxyFactory implements ProxyFactory<Worker> {
    @Override
    public Worker createProxy(Worker target, AbstractTest test, Benchmark benchmark) {
        return new WorkerProxy("Such info!");
    }
}
```
and I can register it using:
```java
public HelloWorld() {
    benchmark().registerClassProxyFactory(Worker.class, new WorkerProxyFactory());
}
```
As you can see we didn't use the arguments given by the `createProxy` method, because our proxy still implements the `Proxy` interface, so Toughday2 will take care of injecting that information as before.

**Generated Proxies**

Finally, let's go deeper into the rabbit hole and talk about Proxy Factories with dynamically generated proxies. Let's properly implement in Toughday2 the proxy from the section [Generated Proxies](Writing-Tests#generated-proxies).
Let's create a factory that is capable of benchmarking the `doWork` method calls, for any subclass of `Worker`, known or unknown.
The factory would like as follows:
```java
import com.adobe.qe.toughday.api.core.AbstractTest;
import com.adobe.qe.toughday.api.core.benchmark.Benchmark;
import com.adobe.qe.toughday.api.core.benchmark.ProxyFactory;
import com.adobe.qe.toughday.api.core.benchmark.ResultInfo;
import com.adobe.qe.toughday.api.core.benchmark.TestResult;
import org.mockito.Mockito;
import org.mockito.invocation.InvocationOnMock;
import org.mockito.stubbing.Answer;

import java.util.Collections;

public class WorkerHierarchyProxyFactory implements ProxyFactory<Worker> {
    @Override
    public Worker createProxy(Worker target, AbstractTest test, Benchmark benchmark) {
        Worker proxy = Mockito.spy(target);
        try {
            Mockito.doAnswer(new Answer<Long>() {
                @Override
                public Long answer(InvocationOnMock invocationOnMock) throws Throwable {
                    long millis = invocationOnMock.getArgument(0);
                    ResultInfo<Long, Object> result = benchmark.computeTestResult(test, (TestResult<Object> testResult) -> {
                        return (Long) invocationOnMock.callRealMethod();
                    });

                    TestResult currentTestResult = result.getTestResult();
                    currentTestResult.withData(Collections.singletonMap("sleep", millis));
                    benchmark.getRunMap().record(currentTestResult);

                    if(result.getThrowable() != null) { throw result.getThrowable(); }
                    return result.getReturnValue();
                }
            }).when(proxy).doWork(Mockito.anyLong());
        } catch (Throwable throwable) {
            test.logger().warn("Could not create proxy", throwable);
            return target;
        }

        return proxy;
    }
}
```
The call to register it:
```java
public HelloWorld() {
     benchmark().registerHierarchyProxyFactory(Worker.class, new WorkerHierarchyProxyFactory());
}
```

And now I can use the `EnhancedWorker` class from above without writing anything specific for it. As you can see, the proxy factory only knows about the `Worker` class.
```java
public void test() throws Throwable {
      ...
      benchmark().measure(this, "Super Work", superWorker).muchWork(100);
      ...
}
```
The result in the file is what you probably expect by now:
```
HelloWorld.Super Work,PASSED,20,2018-03-16T10:16:52.754,2018-03-16T10:16:52.858,103.0,"{""sleep"":100}"
```

#### Proxy resolution
Resolution rules:
1.  If proxy class/factory is registered for a more specific type in the type hierarchy, the most specific one is used
2. If hierarchy proxy factories are registered for both a super/ancestor class and a interface of an object, the one for the super/ancestor class is used
3. If hierarchy proxy factories are registered for two interfaces of an object, the one used will be the one which appears first in the `object.getClass().getInterfaces()` list
4. If a proxy class and a proxy factory are registered for the same target class, the proxy class will be used
5. If a proxy object is given as argument to the `Benchmark.measure(...)` call, then it is used, regardless of what is registered

#### Final note on proxies
As you can see Toughday2 API gives the developer a very wide range of ways to benchmark arbitrary code. The API was intended to be as generic as possible so that it can work with any prewritten clients/SDKs/3rd party APIs.
Some things are easier to do than others. Some require complex code, while others don't. There's always a trade-off between simplicity, reusability, maintainability, etc. Just because there are factories that can return dynamically generated proxies, it doesn't mean that those are always the answer. Sometimes, it might be the case that a simple:
```java
benchmark().measure(this, "...", (TestResult<Object> result)-> {
    result.withData(Collections.singletonMap("myproperty", "myvalue"));
    ...
});
```
is enough, while in other cases it makes sense to invest in a more complex, but ultimately fully reusable solution. It's up to you to decide how far down the rabbit hole you want to go.

### Logging
As explained in the [Hello World! Test](Writing-Tests#hello-world-test) section. Toughday2 will create log files for each test with the following pattern `toughday_${TEST_NAME}_${DATETIME}.log`. You can write in this log, by using the `logger()` method in a test.
```java
public void test() throws Throwable {
   ...
   logger().info("My log message");
   ...
}
```

Toughday2 provides a nice to have class that helps you deal with logging, to avoid errors like catching an exception to log it, but not propagating it further, which gives the impression that a test is passing, while it should actually be failing.
Bellow is an example usage:

```java
FluentLogging.create(logger())
                .before(Level.DEBUG, "Before the execution")
                .after(Level.DEBUG, "After the execution")
                .onSuccess(Level.INFO, "Execution finished with success")
                .onThrowable(Level.ERROR, "Error encountered during execution", true)
                .run(() -> {
                    benchmark().measure(this, "...", worker).doWork(37);
                });
```
By default, Toughday2 logs are set to level `INFO`, but you can change that at the start of Toughday2 using `--loglevel=DEBUG` for example.

### Composite Tests
In Toughday2 you can group existing tests, as steps in a composite test. A composite test doesn't have it's own test method, instead it sequentially executes the sub tests. A typical implementation has the following pattern:
```java
public class CompositeHello extends CompositeTest {
    private HelloWorld test1;
    private HelloWorld test2;
    private HelloWorld test3;
    
    public CompositeHello() {
        this(true);
    }
    
    public CompositeHello(boolean createChildren) {
        if (createChildren) {
            this.test1 = new HelloWorld();
            this.test2 = new HelloWorld();
            this.test3 = new HelloWorld();

            test1.setName("Child1");
            test2.setName("Child2");
            test3.setName("Child3");

            this.addChild(test1);
            this.addChild(test2);
            this.addChild(test3);
        }
    }

    @Override
    public AbstractTest newInstance() {
        return new CompositeHello(false);
    }
}
```
As you can see the child tests are created only when the default constructor is invoked. Then when the `newInstance` method is called from cloning, we don't want to recreate them, Toughday2 will take care of cloning the children too.
Aside from not having a test method and the construction pattern when extending, there is nothing else specific for the usage of a `CompositeTest`. You can use everything that a normal test can, like Setup/Before/After methods, configuration arguments, etc.

### AEM specifics
On top of what Toughday2 core provides for writing any kind of test, there is a layer of code that provides OOTB functionalities for Adobe Experience Manager tests, if you are using the [AEM parent pom](https://git.corp.adobe.com/QE/toughday2/wiki/Writing-Extensions#aem-specific-tests), or add a dependency like in the parent pom to your project.

A very simple AEM test would look as follows:
```java
import com.adobe.qe.toughday.api.core.AbstractTest;

public class AEMHello extends AEMTestBase {
    @Override
    public void test() throws Throwable {
        benchmark().measure(this, "CRXDE", getDefaultClient()).doGet("/crx/de");
    }

    @Override
    public AbstractTest newInstance() {
        return new AEMHello();
    }
}
```
In this case, we are no longer extending from `SequentialTest`, we are using `AEMTestBase` to get some OOTB functionalities (at the moment, `AEMTestBase` extends `SequentialTest`, so they actually have the same runner).
What this offers is a `getDefaultClient` method which returns an instance of a preconfigured `SlingClient`. The client is configured with the information passed in the CLI/YAML (host, port, protocol, authmethod, etc.). Additionally it registers a proxy factory for any subclass of a `SlingClient`, so you can use any IT Client and have the additional data. The result in the raw publishing for the test above looks as follows:
```
AEMHello.CRXDE,PASSED,20,2018-03-16T12:05:32.286,2018-03-16T12:05:32.291,5.0,"{""url"":""http://localhost:4502/crx/de"",""method"":""GET"",""responseCode"":200,""bytes"":11117,""latency"":5.0,""user"":""admin""}"
AEMHello,PASSED,20,2018-03-16T12:05:32.285,2018-03-16T12:05:32.291,6.0,
```
If you don't extend the `AEMTestBase`, but still want the same type of results for your usages of the sling/granite/cq clients you just need to register the `SlingClientProxyFactory` in your tests:
```java
benchmark().registerHierarchyProxyFactory(SlingClient.class, new SlingClientsProxyFactory());
```

Also, Toughday2, by default installs a content package in AEM that gives you some OOTB sample content that you can use:
* A page template: `/conf/toughday-templates/settings/wcm/templates/toughday-template`
* A DAM folder: `/content/dam/toughday`
* An Image: `/content/dam/toughday/ToughDay.jpeg`
* Site/Folder: `/content/toughday`

You can find the constants in the `SampleContent` class.
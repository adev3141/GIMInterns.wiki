## # 1. Synchronization Context

### What It Is:
A SynchronizationContext in .NET is used to manage where and how code runs, particularly for thread-related tasks.
It abstracts synchronization, so you don’t have to worry about the specific threading model (e.g., UI thread, thread pool).
It is heavily used in asynchronous programming, especially with async/await.

### Why It’s Useful:
Ensures certain code (e.g., UI updates) runs on the same thread where it was originally started.
Prevents issues like accessing UI elements from background threads (common in Windows Forms or WPF).

Example:

`class Program`
`{`
    `static async Task Main(string[] args)`
    `{`
        `Console.WriteLine("Starting...");`
        `await Task.Run(() => DoWork());`
        `Console.WriteLine("Done!");`
    `}`

    `static void DoWork()`
    `{`
        `Console.WriteLine($"Work running on thread {Thread.CurrentThread.ManagedThreadId}");`
    `}`
`}`

If this were a WPF app, you’d need a SynchronizationContext to ensure UI updates occur on the UI thread.

Key Points:

ASP.NET Core doesn’t have a default SynchronizationContext because most operations don’t require thread affinity.
Windows Forms and WPF do because UI elements must be manipulated on the UI thread.
Resources:

[Microsoft Docs on SynchronizationContext](https://learn.microsoft.com/en-us/dotnet/api/system.threading.synchronizationcontext?view=net-7.0)
Stephen Cleary's Blog: Understanding SynchronizationContext

## 2. Concurrent Collections

### What They Are:

Thread-safe collections designed for multi-threaded applications.
Avoid explicit locking (lock statements) by internally handling synchronization.

Examples:

ConcurrentBag: A thread-safe, unordered collection.
Good for storing items where order doesn’t matter.

Example:

`ConcurrentBag<int> bag = new ConcurrentBag<int>();`
`Parallel.For(0, 10, i => bag.Add(i));`

`foreach (var item in bag)`
    `Console.WriteLine(item);`

BlockingCollection: A producer-consumer queue.
Blocks when trying to add items to a full collection or remove from an empty one.

Example:

`BlockingCollection<int> collection = new BlockingCollection<int>(boundedCapacity: 5);`

`Task producer = Task.Run(() =>`
`{`
    `for (int i = 0; i < 10; i++)`
    `{`
        `collection.Add(i);`
        `Console.WriteLine($"Added {i}");`
    `}`
    `collection.CompleteAdding();`
`});`

`Task consumer = Task.Run(() =>`
`{`
    `foreach (var item in collection.GetConsumingEnumerable())`
    `{`
        `Console.WriteLine($"Processed {item}");`
    `}`
`});`

`Task.WaitAll(producer, consumer);`

Key Points:

Use ConcurrentDictionary when you need key-value pair operations in a thread-safe way.
Use ConcurrentQueue or ConcurrentStack for thread-safe FIFO or LIFO operations.

Resources:

[Microsoft Docs: Concurrent Collections](https://learn.microsoft.com/en-us/dotnet/standard/collections/thread-safe/)
Stackify: Guide to Concurrent Collections

## 3. Custom Task Schedulers

### What It Is:
A TaskScheduler is responsible for scheduling tasks in the Task Parallel Library (TPL).
You can create custom schedulers to control how and where tasks execute (e.g., limiting concurrency or ensuring task order).

Why It’s Useful:
When you need fine-grained control over task execution.

Examples:
Running tasks sequentially.
Running only a fixed number of tasks at once.

Example:
A simple custom task scheduler that limits concurrency:

`public class LimitedConcurrencyTaskScheduler : TaskScheduler`
`{`
    `private readonly LinkedList<Task> _tasks = new LinkedList<Task>();`
    `private readonly int _maxDegreeOfParallelism;`
    `private int _runningTasks = 0;`

    `public LimitedConcurrencyTaskScheduler(int maxDegreeOfParallelism)`
    `{`
        `_maxDegreeOfParallelism = maxDegreeOfParallelism;`
    `}`

    `protected override IEnumerable<Task> GetScheduledTasks()`
    `{`
        `lock (_tasks) return _tasks.ToArray();`
    `}`

    `protected override void QueueTask(Task task)`
    `{`
        `lock (_tasks)`
        `{`
            `_tasks.AddLast(task);`
            `TryExecuteTaskInline();`
        `}`
    `}`

    `protected override bool TryExecuteTaskInline(Task task, bool taskWasPreviouslyQueued)`
    `{`
        `if (_runningTasks < _maxDegreeOfParallelism)`
        `{`
            `lock (_tasks)`
            `{`
                `if (_runningTasks < _maxDegreeOfParallelism)`
                `{`
                    `_runningTasks++;`
                    `Task.Run(() =>`
                    `{`
                        `TryExecuteTask(task);`
                        `TaskCompleted();`
                    `});`
                    `return true;`
                `}`
            `}`
        `}`
        `return false;`
    `}`

    `private void TaskCompleted()`
    `{`
        `lock (_tasks)`
        `{`
            `_runningTasks--;`
        `}`
    `}`
`}`

How to Use:

`var scheduler = new LimitedConcurrencyTaskScheduler(maxDegreeOfParallelism: 2);`
`var factory = new TaskFactory(scheduler);`

`var tasks = Enumerable.Range(0, 10)`
    `.Select(i => factory.StartNew(() => Console.WriteLine($"Task {i}")));`

`Task.WaitAll(tasks.ToArray());`

Resources:

[Microsoft Docs: TaskScheduler Class](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.taskscheduler?view=net-7.0)
[Stephen Toub: Custom Task Schedulers in TPL](https://devblogs.microsoft.com/pfxteam/parallel-programming-task-schedulers/)
General Resources for Understanding:
Books:
Concurrency in C# Cookbook by Stephen Cleary (highly recommended).
Pro .NET Memory Management by Konrad Kokosa.
Videos:
Pluralsight: Understanding Task Parallelism
Channel 9: Concurrent Programming in .NET
Practice:
Explore GitHub examples for BlockingCollection and custom schedulers.
Write simple apps using ConcurrentBag and measure performance compared to List<T>.
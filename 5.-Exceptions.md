# Exceptions

> tag
>
> swallow exception 吞噬异常



> 异常描述了发生异常代码详细的信息



## Exception Throwing

> 不要返回错误代码    
>
> ```
> 异常作为框架报导错误重要方式
> 对于开发者来说 关心两点
> 1. 异常信息
> 2. 异常类型   不同的异常类型处理机制不同
> ```

> 通过throw 抛出异常报导错误

> 如果你的应用程序进入了某种不安全状态（例如，栈损坏，CLR heap corrupt 无法追踪托管对象, Finalizer thread终止），考虑终止进程
>
> ```
> Environment.FailFast 向Windows 异常报导程序写入一条消息
> 
> Use the Environment.FailFast method instead of the Exit method to terminate your application if the state of your application is damaged beyond repair, and executing your application's try/finally blocks and finalizers will corrupt program resources
> 
> VS 触发FatalExecutionEngineError异常
> ```

> 不要使用异常作为正常的分发控制流

> 考虑抛异常的速率   100/s 可能会影响大多数应用程序的性能

> 文档化记录所有公开访问的抛异常方式
>
> 异常类型作为约定，不应该随便更改

> 不要将是否抛异常作为选项（针对框架设计而言）

```c#
public void Test(bool throwOnError);
```

> 不要将Exception作为返回值

```c#
        // 基于返回值类型异常 填充垃圾代码
		public static Exception DoSomething()
        {
            return new Exception("excpe");
        }
```

> 在不同的位置抛出相同类型的异常，避免code bloat 使用帮助函数初始化异常属性

```c#
public void Read(int bytes)
{
	if(bytes == 0) ThrowNewException();
}

void ThrowNewException()
{
    string description = ""; // build localized string
    throw new FileIOException(description);
}
```

> 避免在 finally块显示抛出异常





## 选择异常抛出的类型

> 通常做的最多的就是 throw new Exception() 然后如果框架设计者这样做，使用者捕获Exception是非常不方面的，即异常信息，类型不明确，获取所有的异常类型是粗暴的。

> pick the right type of exception to throw



> 当系统发生异常时，调用Environment.FailFast  系统异常无法被开发者处理

> 不要创建和抛出新的异常类型

> 尽量抛出指定的异常，继承类异常 明确异常的类型
>
> eg:  throw ArgumentNullException 而不是 ArgumentException

> 不要catch System.Exception 



### Error Message Design

> 提供丰富的有意义的消息文本  明确需要如何做才能避免异常
>
> ```c#
> throw new ArgumentNullException("filename was null");
> ```
>
> 确保异常消息语法上保持正确



### Exception Handling

> 决定何时抛出异常，具体的类型，消息的设计，下一阶段要考虑如何处理异常

> 在catch块捕获到异常后，你必须非常熟悉此类型的异常不会对应用程序或局部功能有影响，
>
> 例如打开配置文件，throw FileNotFoundException, 回滚到默认值
>
> 当你捕获一个通用异常类型，没有理解吞噬掉是否对后续程序运行产生影响，这是不应该的。

```
try
{

}
catch(System.Exception)
{
	// 吞噬基类异常是愚蠢的
}
```



> 对于.NET程序 有一组异常，是无法捕获的
>
> ```
> StackOverflowException
> ```

> 异常应该被允许传播会调用栈，不要过渡捕获

> 使用try finally 清理代码

> 当使用try catch捕获到异常时  优先使用rethrow empty重新抛出异常  unwind on failure



> CLR2.0 提供了 RuntimeWrappedException 表示非 CLS Exception异常
>
> **TypeInitializationException**





## 使用标准异常类型

> 永远不要抛出 Excpetion SystemException异常



### ApplicationException

> 基本弃用
>
> 最初的设想是  CLR或系统抛出的异常
>
> CLR抛出 TargetInvocationException 此异常继承自ApplicationException, 因此ApplicationException基类异常就失去了很多信息

### InvalidOperationException

> 如果某个对象在不恰当的方式，抛出无效操作异常

### ArgumentException ArgumentNullException ArgumentOutOfRangeException

> 抛出ArgumentException 子类实现  并且指定哪一个参数出现异常
>
> 在set访问器中使用隐式 value作为参数名



### NullReferenceException,IndexOutOfRangeException,AccessViolationException

> 不要允许公开API来显示或隐式抛出以上异常
>
> 这些异常默认保留被 可执行引擎抛出，大多数情况指明一个bug
>
> CLR2.0 之前，空引用异常和访问违例没区别

### StackOverflowException

> 不要显示抛出栈溢出异常   这是CLR的权利

> 不要捕获栈溢出异常

### OutOfMemoryException

> CLR的权利

### ComException,SEHException, ExecutionEngineException

> 这些异常是CLR才能抛出的



## 设计自定义异常

> 某些情况下 框架提供的异常类型不能满足需求，需要定制异常类型

> 继承Exception或其子类实现自定义异常

> 避免深度多级异常继承
>
> 自定义异常名以 Exception结尾
>
> 标记异常运行期可以序列化，在跨引用程序域和远程边界时 异常序列化才能正确工作



> 通过重写ToString  报导安全敏感的信息



## 异常和性能

> 尽可能使用  Tester-Doer模式，而不是 Try-Parse模式



### Tester-Doer 模式

> 例如某个API 可能经常导致异常
>
> ```
> ICollection<int> numbers;
> numbers.Add(1);
> ```
>
> 先探测成功后 再执行
>
> ```
> if(!number.IsReadOnly)
> {
> numbers.Add(2);
> }
> ```

> 考虑到 test is much cheaper than the do
>
> 考虑 test-doer模式的线程安全



### Try-Parse 模式

> 对于性能及其敏感的,比test-do模式更快的是 try-parse模式

```
public static bool TryParse(string datatime,out DateTime result);
```












































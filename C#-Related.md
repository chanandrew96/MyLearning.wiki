# Reverse Engineering Tools
- [JetBrains dotPeek](https://www.jetbrains.com/decompiler/)

# Mail Message 
## Button like link
You need to make use of CSS to make the link look like button  
``` HTML
<a style='border:1px solid #6c757d; 
          border-radius: 5px; 
          padding: 5px; 
          background-color:#6c757d; 
          color:#fff; 
          font-size:14px; 
          font-family:Arial; 
          text-decoration:none' 
   href='#'>Button Text</a>
```

## Request Delivery Receipt & Read Receipt
``` C#
MailMessage SendMail = new MailMessage();
//for read receipt
SendMail.Headers.Add ("Disposition-Notification-To", "email@gmail.com"); 
//for delivery receipt
SendMail.DeliveryNotificationOptions = DeliveryNotificationOptions.OnSuccess
```
### Receipt Reference
- [Request a Delivery Receipt and Read Receipt using System.Net.Mail](https://stackoverflow.com/questions/23312506/request-a-delivery-receipt-and-read-receipt-using-system-net-mail)
- [Request delivery and reading confirmation](https://afterlogic.com/mailbee-net/docs/request_delivery_confirmation.html)

# Call async from sync method
``` C#
var task = Task.Run(async () => await MyAsyncMethod());
```

## References
- [How to call asynchronous method from synchronous method in C#?](https://stackoverflow.com/a/9343733)

# Add Environment Parameter in Publish Profile
1. After created the publish profile, you should able to find the profile in Visual Studio Solution Explorer.  
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/f4d14009-b100-4de3-a58c-b79b6986ecbe)  
2. Open the `pubxml` file and add the `<environmentVariables>`  
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/5225d4cb-aa07-4d3b-b149-3e9cae1b4e40)  
3. It will add the environment parameter into the `Web.Config` file in published files  
![image](https://github.com/chanandrew96/MyLearning/assets/12830221/d57b7d18-04df-4a64-80e2-085cb50eca8b)  

## References
- [How to set aspnetcore_environment in publish file?](https://stackoverflow.com/a/53056912)  

# Task

## Task Reference
- [關於 CancellationToken 使用說明](https://hackmd.io/@SuFrank/Sk0yfCX39)

# Multicast Delegates
## Multicast Delegates Reference
- [How to combine delegates (Multicast Delegates) (C# Programming Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/how-to-combine-delegates-multicast-delegates)
- [C#/.Net的多播委托到底是啥？彻底剖析下](https://www.cnblogs.com/tangyanzhi1111/p/17489381.html)

# Memory Control 記憶體控制
[Analyze memory usage without debugging in the Performance Profiler (C#, Visual Basic, C++, F#)](https://learn.microsoft.com/en-us/visualstudio/profiling/memory-usage-without-debugging2?view=vs-2022)  
[Taming Duplicate Strings](https://medium.com/@norm.bryar/taming-duplicate-strings-364cad5b3ca1)  
[String Interning: Effective Memory Management with dotMemory](https://blog.jetbrains.com/dotnet/2015/02/12/string-interning-effective-memory-management-with-dotmemory/)  
[在 C# 中使用 Span<T> 和 Memory<T> 编写高性能代码](https://www.cnblogs.com/whuanle/p/16607582.html)  
[.NET高性能编程 - C#如何安全、高效地玩转任何种类的内存之Memory(三)](https://www.cnblogs.com/justmine/p/10092344.html)  

# OpenCC 翻譯
[GitHub - OpenCC.NET](https://github.com/CosineG/OpenCC.NET)  

# C# Model Audit / Monitoring
[Auditing Your C# Models with Entity Framework](https://blog.devgenius.io/auditing-your-c-models-with-entity-framework-9ab05d6c81e9)

# Code Encryption
[.NET Reactor](https://www.eziriz.com/dotnet_reactor.htm)
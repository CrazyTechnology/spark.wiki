**_broadcast的作用：_**  
  广播变量使应用程序在每台机器上保留一份只读的变量，从而取代了在每个task中复制一份数据。
![Broadcast工作机制](https://github.com/CrazyTechnology/spark/blob/spark%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%90-2.1/docs/img/Broadcast.jpg)
* 没有广播的情况：通过网络传输把变量发送到每一个 Task 中，会产生4个Number的数据副本，每个副本都会占用一定的内存空间，如果变量比较大，会导致则极易出现OOM。 
* 使用广播的情况：通过Broadcast把变量传输到Executor的内存中，Executor级别共享唯一的一份广播变量，极大的减少网络传输和内存消耗！ ！ ！
* Broadcast 不会内存溢出，因为其数据的保存的 Storage Level 是 MEMORY_AND_DISK 的方式（首先优先放在内存中，如果内存不够才放在磁盘上）
***

Broadcast是一个抽象类，核心的方法都是由其具体实现类来实现的  
 
`abstract class Broadcast[T: ClassTag](val id: Long) extends Serializable with Logging {  `

    protected def getValue(): T    
    protected def doUnpersist(blocking: Boolean)  
    protected def doDestroy(blocking: Boolean)  
`}`

***

具体的实现类TorrentBroadcast，工作机制如下：
1. Driver将序列化的对象分成若干个小块，并将这些数据库存储在Driver的BlockManager中。
2. Executor首先尝试从自己的BlockManager中获取数据对象，如果不存在就远程从Driver中或者其他正在运行的Executor中获取。如果从其他地方获取到了数据块就保存到自己的BlockManager中用来提供给其他Executor获取数据

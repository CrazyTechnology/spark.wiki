**_broadcast的作用：_**  
  广播变量使应用程序在每台机器上保留一份只读的变量，从而取代了在每个task中复制一份数据。
![Broadcast工作机制](https://github.com/CrazyTechnology/spark/blob/spark%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%90-2.1/docs/img/Broadcast.jpg)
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

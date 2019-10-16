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

***
* Driver 端：
Driver 先把 data 序列化到 byteArray，然后切割成 BLOCK_SIZE（由 spark.broadcast.blockSize = 4MB 设置）大小的 data block。完成分块切割后，就将分块信息（称为 meta 信息）存放到 driver 自己的 blockManager 里面，StorageLevel 为内存＋磁盘，同时会通知 driver 自己的 blockManagerMaster 说 meta 信息已经存放好。通知 blockManagerMaster 这一步很重要，因为 blockManagerMaster 可以被 driver 和所有 executor 访问到，信息被存放到 blockManagerMaster 就变成了全局信息。之后将每个分块 data block 存放到 driver 的 blockManager 里面，StorageLevel 为内存＋磁盘。存放后仍然通知 blockManagerMaster 说 blocks 已经存放好。到这一步，driver 的任务已经完成。
* executor 收到 serialized task 后，先反序列化 task，这时候会反序列化 serialized task 中包含的数据类型是 TorrentBroadcast，也就是去调用 TorrentBroadcast.readBroadcastBlock()。先询问所在的 executor 里的 blockManager 是会否包含 data，包含就直接从本地 blockManager 读取 data。否则，就通过本地 blockManager 去连接 driver 的 blockManagerMaster 获取 data 分块的 meta 信息，获取信息后，就开始了 BT 过程。
* BT 过程：task 先在本地开一个ByteBuffer用于存放将要 fetch 过来的data block。然后打乱要 fetch 的 data blocks 的顺序，比如如果 data block 共有 5 个，那么打乱后的 fetch 顺序可能是 3-1-2-4-5。然后按照打乱后的顺序去 fetch 一个个 data block。fetch 的过程就是通过 “本地 blockManager－driver/executor 的 blockManager－data” 得到 data。每 fetch 到一个 block 就将其存放到 executor 的 blockManager 里面，同时通知 driver 上的 blockManagerMaster 说该 data block 多了一个存储地址。这一步通知非常重要，意味着 blockManagerMaster 知道 data block 现在在 cluster 中有多份，下一个不同节点上的 task 再去 fetch 这个 data block 的时候，可以有两个选择了，而且会随机选择一个去 fetch。这个过程持续下去就是 BT 协议，随着下载的客户端越来越多，data block 服务器也越来越多，就变成 p2p下载了。


**_详情可以参考[TorrentBroadcast](https://www.jianshu.com/p/ebfabfbb8c0e)_**
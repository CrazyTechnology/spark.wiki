**_broadcast的作用：_**  
  广播变量使应用程序在每台机器上保留一份只读的变量，从而取代了在每个task中复制一份数据。

***

Broadcast是一个抽象类，核心的方法都是由其具体实现类来实现的  
 
`abstract class Broadcast[T: ClassTag](val id: Long) extends Serializable with Logging {  `

    protected def getValue(): T    
    protected def doUnpersist(blocking: Boolean)  
    protected def doDestroy(blocking: Boolean)  
`}`
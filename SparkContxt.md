sparkcontext是spark的程序的入口点，是连接spark程序和集群的桥梁。该实例类可以在集群中创建广播变量、累加器、RDD

核心代码：createTaskScheduler()

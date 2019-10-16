* RDD的定义：  
1.compute函数，提供在计算过程中Partition元素的获取与计算方式；  
2.一个partition的列表，每一个partition代表一个并行的最小划分单元；  
3.dependencies列表，即这个RDD依赖哪些父的RDD生成；  
4.一个partition的位置列表，定义如何最快速的获取partition的位置，加快计算，这个是可选的，可作为本地化计算的优化选项；  
5.如果一个RDD是key-value类型的，则可以有一个partitioner方法，定义如何对这个RDD进行分区。
* RDD的生成方式  
1.通过加载外部数据源  
2.通过其他RDD转换
[RDD的学术文档](http://people.csail.mit.edu/matei/papers/2012/nsdi_spark.pdf)
![RDD的操作](https://github.com/CrazyTechnology/spark/blob/spark%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%90-2.1/docs/img/RDD%E7%9A%84%E6%93%8D%E4%BD%9C.jpg)
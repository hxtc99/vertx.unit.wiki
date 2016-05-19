##### Vertx
当我们一打开vertx的官网，我们会看到一个大大的**Scale**和下面这句话：
＂Vert.x is event driven and non blocking. This means your app can handle a lot of concurrency using a small number of kernel threads.＂ Vert.x是事件驱动的，非阻塞的．这就意味着你的app可以用少的线程处理很多并发的事件． 

![vertx component](http://allegro.tech/img/articles/2015-11-06-real-time-web-application-with-websockets-and-vert.x/vertx_architecture.png)
核心：非阻塞
实现：把阻塞的任务worker分离出eventloop执行，最后在把完成的worker结果返回给eventloop．总过程都是由event bus进行调度．

##### 同步(Synchronous)&&异步(aSynchronous)
![async or sync?](http://tutorials.jenkov.com/images/software-architecture/software-architecture-introduction-3.png)

同步和异步应用在不同的情况和场景下．
比如去取款机取钱，比如浏览百度事实热点

##### Vertx.unit 
    
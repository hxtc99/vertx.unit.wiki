##### 1. 同步(Synchronous)&&异步(aSynchronous)
![async or sync?](http://tutorials.jenkov.com/images/software-architecture/software-architecture-introduction-3.png)

同步和异步应用在不同的情况和场景下．
比如去取款机取钱，用到的肯定是同步．
比如我们的测试，最好能用到异步．

我们原来的测试代码很多是这样的．

    void "test1"(){ 
      setup: 
        def a,b,c 
 
      when: 
        'target function(a,b,c) for test' 
        sleep(time) 

      then: 
        expected result 
    } 
    void "test2"(){...sleep...} 
    void "test3"(){...sleepzzZZ} 

每次都要等sleep的时间．这个时间短了，可能目标测试还没执行完成，结果会错误；这个时间长了，空等待的时间也长了．　

因此现在用vertx.unit来对上面的代码进行优化． 

讲vertx.unit之前，先简单介绍下Vertx

##### 2. [ Vertx](http://vertx.io/)
当我们一打开vertx的官网，我们会看到一个加大的**Scale**和下面这句话：
＂Vert.x is event driven and non blocking. This means your app can handle a lot of concurrency using a small number of kernel threads.＂ Vert.x是事件驱动的，非阻塞的．这就意味着你的app可以用少的线程处理很多并发的事件． 

![vertx component](http://allegro.tech/img/articles/2015-11-06-real-time-web-application-with-websockets-and-vert.x/vertx_architecture.png)　

核心：非阻塞　

实现：把阻塞的任务worker分离出eventloop执行，最后在把完成的worker结果返回给eventloop．总过程都是由event bus进行调度．
　
　

　
　
##### 3. [Vertx.unit](http://vertx.io/docs/vertx-unit/groovy/)
"Vert.x-Unit is an unit testing tool-kit especially design to work well with asynchronous code." Vertx.unit是一个做单元测试的工具包，且对异步友好，天生自带测异步代码的属性．
	
Vertx.Unit测试的套路与模板: 
 
    void "test1"(){ 
         setup: 
            def suite 
            def a,b,c 

         when:
            suite.Test(){ar -> 
             def async = ar.async()
             'target function(a,b,c) for test' 
             async.complete() 
            } 
            suite.Run 

         then:
            expected result 
      } ---------------------------------- 3rd done
    void "test2"(){...async.complete()...} 2nd done
    void "test3"(){...async.complete()...} 1st done


##### 4. 优化后的结果
* 用vertx.unit来优化异步测试代码． 测试的速度快了很多；
* 因等待时间不够而发生的错误基本可以避免，测试更加的稳定．




**谢谢大家听我的分享**
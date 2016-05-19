##### 1. Vertx
当我们一打开vertx的官网，我们会看到一个大大的**Scale**和下面这句话：
＂Vert.x is event driven and non blocking. This means your app can handle a lot of concurrency using a small number of kernel threads.＂ Vert.x是事件驱动的，非阻塞的．这就意味着你的app可以用少的线程处理很多并发的事件． 

![vertx component](http://allegro.tech/img/articles/2015-11-06-real-time-web-application-with-websockets-and-vert.x/vertx_architecture.png)　

核心：非阻塞　

实现：把阻塞的任务worker分离出eventloop执行，最后在把完成的worker结果返回给eventloop．总过程都是由event bus进行调度．
　
　
##### 2. 同步(Synchronous)&&异步(aSynchronous)
![async or sync?](http://tutorials.jenkov.com/images/software-architecture/software-architecture-introduction-3.png)

同步和异步应用在不同的情况和场景下．
比如去取款机取钱，比如浏览百度事实热点
　
　
##### 3. Vertx.unit 
下面两个例子做对比．
 Spock测试：　
	
        def “当采集器没有在线，配置失败且提示”(){ 
	    setup: 
	    def result = [:] 
	    Map map = [sId:”00000002”, type:35072, hId:1, source:”mtConfig”] 
	
	    when: 
		    vertx.eventBus().consumer(“myConfig.Address”){ msg → 
		    	result.putAll(msg.body() as Map) 
		    } 
		    sendConfigurationCommandToServer(map) 
		    sleep(500) 

	    then: 
	    result.Status == 'fail' 
	    result.error == [cn:'请求的采集器未在线【sId= 00000002】！', en: 'Sampler offline【sId= 00000002】！'] 
        } 
　
Vertx.Unit测试 (Spock化写法): 

        def “当采集器没有在线，配置失败且提示”(){ 
	    setup: 
	    def suite = TestSuite.Create(“unit测试”) 
	    def result = [:] 
	    Map map = [sId:”00000002”, type:35072, hId:1, source:”mtConfig”] 
	    def suiteResult 

	    when: 
	    suite.Test(“unit测试”){context → 
	    	def  async = context.async() 
		      vertx.eventBus().consumer(“myConfig.Address”){ msg → 
			  result.putAll(msg.body() as Map) 
			　async.complete() 
		  } 
		  sendConfigurationCommandToServer(map) 
		  async.awaitSuccess(2000) 
	    } 
	    suiteResult = suiteRun(suite) 

	    then: 
	    suiteResult 
	    result.Status == 'fail'
	    result.error == [cn:'请求的采集器未在线【sId= 00000002】！', en: 'Sampler offline【sId= 00000002】！']
        }

        boolean suiteRun(TestSuite suite){ 
	        TestCompletion completion 
	        completion = suite.run() 
	        completion.await(5000) 
	        completion.isSucceeded() 
        }  
. 
 
. 
 
. 
 
.  

留一个问题：同步，异步，并发，并行．各是什么意思？　有什么区别？

**谢谢大家听我的分享**
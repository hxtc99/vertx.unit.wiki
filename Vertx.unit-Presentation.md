###### Vertx Unit 
目标：将原来的spock测试中有用到sleep（固定时间）用vertx.unit异步测试取代．并且尽量让vertx.unit的格式像spock
##### 1. Writing a test suite 
将suite.test套在你要测试的地方，spock中就是when: 后面所执行的语句 

    import io.vertx.groovy.ext.unit.TestSuite 
      def suite = TestSuite.create(“the_test_suite”) 
      suite.test(“my_test_case_1”, {context → 
	    //test1 
    }) 
      suite.test(“my_test_case_2”, {context →
	    //test2
    })
      suite.test(“my_test_case_3”, {context →
	    //test3
    }) 

##### 2. Asynchronous testing 
如果complete　callback没有被invoked，那么测试失败 

    suite.test(“my_test_case”, { context → 

        def async = context.async() 
 
	    eventBus.consumer(“the_address”, {msg → 

		//the event callback from the buss terminates the test 

		async.complete() 
	    }) 

	 //wait until completion of suite.test 

	 async.awaitSuccess() 
    }) 



##### 3. Running 

    def completion = suite.run(vertx) 

	completion.handler({ar → 

		if (ar.succeeded()){ 

			println(“Test suite passed!”) 

		} else { 

			println(“Test suite failed!”) 

			ar.cause().printSackTrace() 

		} 

	}) 

如果在线程中跑的测试和此时线程中的测试不一样，那么我们就需要用到 

        def completion = suite.run() 

        //wait until the test suite completes 

        completion.await() 
或者 

        def completion = suite.run() 

        //wait until the test suite succeds otherwise throw an exception 

        completion.awaitSuccess() 

　　当时写测试的时候就没有考虑到running中间的这个问题．所以测试总是出错．不过，也有偶尔正确的时候：）

##### 5. Example: 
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

			  if(result){ 
				  async.complete() 
			  } else { 
				  context.fail() 
			  } 
		  } 

		  sendConfigurationCommandToServer(map) 
		  ****async.awaitSuccess(2000) 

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
     
1，Provider启动RPC线程 
``new Thread(new Runnable() {``
            ``public void run() {``
                ``NettyServer nettyServer = new NettyServer();``
                ``try {``
                    ``nettyServer.start(9090);``
                ``} catch (Exception e) {``
                    ``e.printStackTrace();``
                ``}``
            ``}``
        ``}).start();``


2，mapping.xml中Provider配置interface和Impl的mapping关系。
``<root>``
    ``<mappings>``
        ``<mapping>``
            ``<intface>rpc.test.Test</intface>``
            ``<impl>rpc.test.TestImpl</impl>``
        ``</mapping>``
    ``</mappings>``
``</root>``


3，Consumer调用remote接口 
``void public invoke(){``
    ``ClientContainer.Instance().setClient("local","127.0.0.1",9090);``
    ``MessageSendExecutor executor = new MessageSendExecutor("local");``
    ``Test test = executor.execute(Test.class);``
    ``User user = test.testObj("Yuezhi","Liu");``
``}``
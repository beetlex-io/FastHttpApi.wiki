HttpApiServer是FastHttpApi组件的服务对象，对象内置了一些可重载的方法用于实现一些相关逻辑
```
        public override void Connected(IServer server, ConnectedEventArgs e)
        {
             //网络会话连接完成
        }

        public override void Disconnect(IServer server, SessionEventArgs e)
        {
            //会话断开
        }

        public override void Connecting(IServer server, ConnectingEventArgs e)
        {
            //网络会话连接中，可以设置关闭连接
        }

        public override void Log(IServer server, ServerLogEventArgs e)
        {
            //日志处理方法，组件所有错误和日志都会由该方法接收，可以重写记录日志
        }

        protected virtual void OnProcessResource(HttpRequest request, HttpResponse response)
        {
             //处理静态资源方法，不建议重写
        }

        public override void SessionPacketDecodeCompleted(IServer server, PacketDecodeCompletedEventArgs e)
        {
            //HTTP包解释完成，不建议重写
        }

        public virtual void ReceiveCompleted(ISession session, SocketAsyncEventArgs e)
        {
            //网络包接收完成
        }

        public virtual void SendCompleted(ISession session, SocketAsyncEventArgs e)
        {
           //网络包发送完成
        }
```
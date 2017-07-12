#MVC增强实时通讯
  .net的SignalR包可以实现双工通讯功能
SignalR支持以下传输模型
* WebSocker
* 服务器推送事件
* 永久框架
* 长轮询

***

1. 持续连接：必须继承PersistentConnection基类来创建自定义连接对象，下面展示代码——>
`using system.Threading.Tasks;
 using SignalR; //使用SignalR包
 public class CwdCustomConnection : PersistentConnection
 {
    protected override Task OnReceivedAsync(IRequest request ,string connectionID, string data) //重写OnReceivedAsync
     {
        return Connection.Broadcast(data);
}
  }
`
重写OnReceivedAsync会给连接到服务器的所有客户端广播消息
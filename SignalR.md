# 前瞻

1. 在ASP.NET Core中，WebApplication 是一个核心类，它代表了整个应用程序。

## WebApplicationBuilder
WebApplicationBuilder builder = WebApplication.CreateBuilder(args);
 WebApplicationBuilder是 ASP.NET Core 应用程序的 "构造器"（Builder），负责 配置 和 构建 你的 Web 应用。
相当于一个 "工具箱"，在应用启动前，你可以往里面添加各种工具（服务、配置、日志等），最后用它来构建完整的应用程序。


## 设计差异

1. MapControllers() 会扫描所有 Controller 基类的子类，因为一个项目可能有几十个 Controller，每个 Controller 包含多个 Action 方法，路由规则高度动态（通过 [Route] 属性或约定路由配置），需要自动发现所有可能的入口点，以构建完整的 HTTP 路由表。
1. MapHub<T>() 是显式的，因为Hub 数量通常较少（例如一个聊天应用可能只有 ChatHub、NotificationHub）。每个 Hub 是独立的通信端点，路径固定（如 /chatHub），无需复杂路由规则。更强调 显式声明，避免意外暴露未规划的实时通信入口。

## 要点
1. 需要安装Microsoft.AspNetCore.SignalR Nuget库

1. Clients 是 SignalR Hub 基类提供的一个内置属性，不需要手动创建，里面包含已连接的客户端。

1. 通过 Context.ConnectionId 获取当前客户端的连接 ID

1. Clients.Client(connectionId)：特定客户端（通过连接ID）
1. Clients.Group("groupName")：特定组

1. SignalR 的核心特性就是服务器和客户端可以相互调用对方的方法

1. 服务器发送事件：一个字符串的事件名称，客户端通过监听这个事件获取服务器的消息。客户端可以通过不同的事件名称，进行不同的处理。
1. 客户端调用服务器方法：connection.InvokeAsync("MethodName",Paramobj[])

1. 客户端在调用 StartAsync 建立连接之前就可以定义事件监听（on 方法），SignalR 的客户端设计采用了"订阅先行"模式：事件监听注册 只是在本地的客户端设置回调函数；实际连接建立 后才开始接收服务器推送；顺序无关性 监听可以在连接前或连接后设置。




# 建 Hub 类
```
public class ChatHub : Hub
{
    // 客户端可以调用的方法
    public async Task SendMessage(string user, string message)
    {
        // 广播消息给所有客户端
        await Clients.All.SendAsync("ReceiveMessage", user, message);
        
        // 也可以发送给特定组或特定客户端
        // await Clients.Group("group1").SendAsync("ReceiveMessage", user, message);
    }

    // 客户端连接时触发
    public override async Task OnConnectedAsync()
    {
        var connectionId = Context.ConnectionId;
        await Clients.Caller.SendAsync("ReceiveSystemMessage", $"已连接，您的ID: {connectionId}");
        await base.OnConnectedAsync();
    }

    // 客户端断开连接时触发
    public override async Task OnDisconnectedAsync(Exception exception)
    {
        await Clients.All.SendAsync("ReceiveSystemMessage", $"用户 {Context.ConnectionId} 已断开");
        await base.OnDisconnectedAsync(exception);
    }

    // 加入组
    public async Task JoinGroup(string groupName)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, groupName);
        await Clients.Group(groupName).SendAsync("ReceiveSystemMessage", $"{Context.ConnectionId} 加入了组 {groupName}");
    }

    // 离开组
    public async Task LeaveGroup(string groupName)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, groupName);
        await Clients.Group(groupName).SendAsync("ReceiveSystemMessage", $"{Context.ConnectionId} 离开了组 {groupName}");
    }
}
```


# 配置 SignalR 服务
```
// 添加服务
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSignalR();

// 配置路由
app.MapHub<ChatHub>("/chatHub");
```


# 客户端
```
 {
        var connection = new HubConnectionBuilder()
            .WithUrl("https://localhost:5001/chathub") // 替换为你的服务器地址
            .Build();

        // 注册接收消息的方法
        connection.On<string, string>("ReceiveMessage", (user, message) =>
        {
            Console.WriteLine($"{user}: {message}");
        });

        connection.On<string>("ReceiveSystemMessage", (message) =>
        {
            Console.WriteLine($"[系统] {message}");
        });

        // 启动连接
        try
        {
            await connection.StartAsync();
            Console.WriteLine("连接成功");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"连接失败: {ex.Message}");
            return;
        }

        // 调用服务器方法发送消息
        await connection.InvokeAsync("SendMessage", "客户端1", "Hello from C# client!");

        // 调用服务器方法加入组
        await connection.InvokeAsync("JoinGroup", "group1");
 }
```
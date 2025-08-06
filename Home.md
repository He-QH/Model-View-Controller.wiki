1. MVC 是 Model-View-Controller（模型-视图-控制器）的缩写，是一种软件架构设计模式，广泛应用于Web应用程序开发中。
1. MVC模式将应用程序分为三个核心组件，模型 (Model)———模型代表了应用程序的数据结构以及操作这些数据的逻辑；视图 (View)———视图是用户看到并与之交互的界面。它可以显示模型中的数据，但不处理任何业务逻辑或与数据库的交互；控制器 (Controller)———控制器作为模型和视图之间的中介，监听用户输入（例如点击按钮或提交表单），解释输入并将它们转化为命令发送给模型或视图。
1. [NonAction] ：默认情况下，ASP.NET Core 会把 public 方法当作可路由的 Action，但有时我们可能只是想在控制器内部复用逻辑，而不希望它变成 API 接口。使用 [NonAction] 可以 显式排除某个方法，使其不会成为 HTTP 请求的入口点。如果控制器继承自某个基类，而基类有一些 public 方法，但你 不想让它们变成 API，可以用 [NonAction] 屏蔽
1. [AllowAnonymous] 用于允许未经身份验证的用户访问特定的控制器或动作方法。

# Controller
1. URL的主机名会被自动解析为IP地址

## Microsoft.AspNetCore.Mvc：
1. HTTP 请求到控制器的映射 
1. 请求的解析及动作方法的调用
1. 动作方法参数的填充，参数验证
1. 序列化    		如：返回 return Ok(data);，框架自动：设置 HTTP 状态码 200，把 data 转成 JSON
1. 反序列化		如：public IActionResult CreateProduct([FromBody] Product product)  MVC 框架从请求体中读取数据，并将其反序列化为 Product 对象。

## Controller类
1. 只需要负责按照格式定义接口、特性等


1. 在普通类库写一个Controller类
1. 引用 Microsoft.AspNetCore.Mvc
1. 在 Program.cs 中注册 Controller

## 主程序中使用自己的controller
```
{
// 1. 创建Web应用构建器（自动加载appsettings.json、环境变量等配置）
var builder = WebApplication.CreateBuilder(args);
// 依赖注入配置：自动注册所有Controller（继承ControllerBase/Controller的类），动态创建实例
builder.Services.AddControllers();
var app = builder.Build();//处理传入的 HTTP 请求、运行和监听
app.UseHttpsRedirection();//将 HTTP 请求重定向到 HTTPS，提高安全性
app.UseAuthorization();//启用授权中间件，用于处理基于角色的访问控制
app.MapControllers(); // 映射控制器路由
app.Run();  //运行应用并开始监听
}
```
## 主程序中使用DLL的controller
```
{
string binPath = Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location);

// 扫描所有DLL
foreach (var dll in Directory.GetFiles(binPath, "*.dll"))
{
// 简单过滤：排除常见系统/框架程序集（可根据实际命名规则调整）
    if (fileName.StartsWith("System.") ||
        fileName.StartsWith("Microsoft.") ||
        fileName.StartsWith("Newtonsoft.") ||
        fileName.StartsWith("netstandard") ||
        fileName.StartsWith("mscorlib"))
    {
        continue;
    }
    try
    {
        // 加载程序集
        var assembly = Assembly.LoadFrom(dll);

// 检查是否包含ControllerBase派生类
    if (assembly.GetTypes().Any(t => 
        !t.IsAbstract && 
        typeof(ControllerBase).IsAssignableFrom(t)))
    {
        builder.Services.AddControllers()
            .AddApplicationPart(assembly)       
    }
    catch (Exception ex)
    {
        Console.WriteLine($"加载 {dll} 失败: {ex.Message}");
    }
}
}
```


1. ApplicationPartManager：MVC 框架用来发现控制器、视图、页面等组件的核心服务。它维护一个 ApplicationParts 集合，该集合包含了所有需要被扫描的“应用部分”

1. ApplicationPart：表示一个“应用部分”，即 MVC 功能（如控制器）的来源。AssemblyPart 是 ApplicationPart 的一个具体实现，代表一个程序集（.dll）。

1. AddApplicationPart：用于向 ApplicationPartManager 添加一个 ApplicationPart。这个过程允许MVC框架识别并加载来自不同程序集的控制器、视图、页面模型等组件。

# SignalR
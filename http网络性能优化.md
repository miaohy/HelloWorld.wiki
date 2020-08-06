1、简述http
http协议是超文本传输协议
基于tcp/ip通信协议来传递数据
工作在客户端-服务端架构上，浏览器作为http客户端通过url向http服务端发送请求，服务端响应
默认是80端口，也可以修改端口
http协议是无连接的，每次连接只处理一个请求，服务端处理完客户端请求并收到客户端回应后断开连接，比较节省时间
http协议是媒体独立的，任何数据都可以通过http传输，指定适合的mime-type内容类型 （客户端自己定义的用application/x开头）
http是无状态的，缺点是如果后面处理需要前面信息就必须重传，导致每次连接传送数据比较大，优点响应比较迅速
（因为无状态，所以我们可以做工作）
http消息结构
发送一个请求消息包含 
请求行 请求方法（post 、get、delete）url 协议的版本号
请求头部 key-value格式 useragent：“” host：‘’ accept-language
请求数据 

服务器端
状态行  协议版本号 成功与否（200）
消息报头 key-value date：‘’ content-type：“‘ content-lenght：’‘ last-modified
响应正文


缓存
功能分 优化行缓存 存储型缓存
形式 内存缓存 磁盘缓存

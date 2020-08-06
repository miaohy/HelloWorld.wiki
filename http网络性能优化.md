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

设置伪造证书
//cerPath为证书在bundle里的路径
NSData *certData = [NSData dataWithContentsOfFile:cerPath];

SecCertificateRef httpBinCertificate = SecCertificateCreateWithData(NULL, (__bridge CFDataRef)(certData));
NSSet *certSet = [[NSSet alloc] initWithObjects:(__bridge_transfer NSData *)SecCertificateCopyData(httpBinCertificate), nil];
    
AFSecurityPolicy *securityPolicy = [AFSecurityPolicy policyWithPinningMode:AFSSLPinningModePublicKey];
// 是否允许,NO-- 不允许无效的证书
[securityPolicy setAllowInvalidCertificates:NO];
// 设置证书
[securityPolicy setPinnedCertificates:certSet];
[AFHTTPSessionManager manager].securityPolicy = securityPolicy;

设置请求并发数
哪些需要失败重发
将数据库的读写放在子线程操作
数据列表删除插入请求网络的同时会存入本地数据库，这样做的目的是防止用户看到数据与自己操作不一致不同步的问题
针对网络请求错误码的规划
请求设置依赖关系
数据上我么可以使用protocolbuffer，数据量比较小，会减少流量，
测试环境使用http请求
http证书验证


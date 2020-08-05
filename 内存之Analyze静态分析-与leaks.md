1、在xcode product菜单下，点击analyze 对app进行静态检测
主要分析四种问题：逻辑错误：访问空指针或未初始化变量
                内存管理错误：内存泄漏
                声明错误：从未使用过的变量 （编译时会有警告）
                api调用错误：未包含使用的库和框架（编译时会有警告）
2、product-profile-leaks
动态分析内存泄漏工具，需要操作app，然后观察图形区有没有❌，有的话选中在数据列表区可以看到内存泄漏的对象
3、product-profile-timeprofile
时间分析工具，会按照设定的时间来跟踪每一线程的堆栈信息，我们可以比较时间间隔之间的状态，来算方法执行时间
invert call tree 把调用层级最深的方法显示在上面
hide missing symblols 隐藏缺失符号，如果dsym文件或者架构缺失的话会多出很多奇怪符号，改选项可以把这些干扰元素屏蔽掉
top functions 找到最耗时的函数与方法

4 energylog  sleep/wake log brighteness log gps on off wifi on off bluetooth on off
5、network 检测
 用鼠标拦截一块区域可以查看区间发生的网络消耗还是其他进程发生的，还可以查看网络请求的本地地址和
服务器地址，输入输出的大小等信息

1、process 查看网络进程 自己app与其他程序app使用流量的情况
 process 进程名
 data in 请求数据大小
 packages in 请求数据包大小
 data out 发送数据大小
packages out 发送数据大小
duplicate data recv 重传数据大小
out-of-order data 传输失败数据大小
retransmissions 网络重传次数

2、connections 所有的访问网络请求的端口，输入输出大小，本地地址，数据包大小，往返时间
local 本地访问地址
remote 远程服务地址
shortes roundtrip 最短往返时间
avg roundtrip 平均往返时间

3、interfaces 用户角度当前手机的整体网络使用情况

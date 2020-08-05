一、介绍
MachOview 是一种文件格式，是mac上的可执行文件格式

二、类型
MH_OBJECT 目标文件（.o） 静态库文件（.a）
MH_EXECUTE 可执行文件 比如.app
MH_DYLIB 动态库文件 .dylib文件 .framework
MH_DYLINKER 动态链接编辑器 usr/lib/dyld
MH_DYSM 符号文件

三、Mach-O 格式
Mach-o 是一个以数据块分组的二进制字节流，数据块包含字节顺序，cpu类型、数据块大小等
具体包含三个区域
1、header 保存基本信息，比如文件类型、平台、指令数、指令大小、dyld标记，reserved字段
2、load commands 在header后面，加载mach-o文件会使用这部分数据确定内存分布，对系统的内核加载和动态链接起主导作用
3、data 具体数据，包含代码、数据


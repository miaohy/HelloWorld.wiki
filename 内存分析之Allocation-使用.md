1、打开Instruments->allocations
2、点击红点可以运行，点击暂停可以暂停
3、graph区，可以看到相关选择对象的运行时内存占用大小
4、数据区列表
  grap 标记是否需要在graph区展示
  category表示内存的类型，比如对象，malloc、cfstring
  persistent bytes 没有释放的大小
  persistent 没有释放的个数
  transient  已经释放的个数
  totalbytes 总共分配大小
   total 总共个数
  persistent/total bytes 没有释放占总分配的图形比例
5、通过graph区波动情况及数据列表没有释放的大小可以基本确定耗内存问题所在
6、点击category区相关好内存类型的箭头，跳转具体对象类型分析界面，可以看对象相关的库及调用对象的caller，在stack trace 可以看到具体代码位置，进入代码片段可以看到每行代码对象所占字节


 
  

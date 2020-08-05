1 oc调用c函数
  直接调用即可
2 c函数调用oc方法
  首先， 定义一个全局静态变量selfclass指针保存当前类的地址
  然后， 函数指针指向自己selfclass=self；
  最后  【selfclass testaction】
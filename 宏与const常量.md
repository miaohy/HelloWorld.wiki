宏在预处理器进行文本替换，不做类型检查，会导致二进制文件变大
变量共享一块内存空间不会导致二进制文件变大，会进行类型检查，可以被修改
常量共享一块内存空间，不会导致二进制文件变大，在编译阶段进行类型检查，根据const的位置设定是否可以修改

全局常量 不管在任何位置都可以访问
比如 const NSString *HSCoder = @"汉斯哈哈哈"; 在别的文件 extern NSString *HSCoder;后即可访问

局部常量 只能在作用域访问
比如 static const NSString *HSCoder = @"汉斯哈哈哈"; 在别的文件 extern NSString *HSCoder;会报错


const 右边的不可以修改
const NSString *HSCoder = @"汉斯哈哈哈"; //HSCoder可以修改，*HSCoder不可以修改
 NSString * const HSCoderr = @"汉斯哈哈哈"; //HSCoderr不可以修改 ，*HSCoderr可以修改
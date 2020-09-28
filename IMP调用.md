无参数情况：
``- (void)testIMP{
    NSLog(@"SUCCESS");
}
``
``
- (void)dowork{
    NSLog(@"dowork");
    SEL asel = NSSelectorFromString(@"testIMP");
   // SEL asell = @selector(did);
   // Method method = class_getInstanceMethod([self class], asel);
    //IMP imp = class_getMethodImplementation([self class], asel);
    //IMP impp = method_getImplementation(method);
    IMP imp =  [self methodForSelector:asel];

//imp调用 返回类型 函数名 参数
    void (*testIMP)(id,SEL) = (void*)imp;
    testIMP(self,asel);
}
``

有一个参数情况
- (void)testIMP:(NSString*)str{
    NSLog(@"SUCCESS   %@",str);
}

- (void)dowork{
    NSLog(@"dowork");
    SEL asel = NSSelectorFromString(@"testIMP:");
   // SEL asell = @selector(did);
   // Method method = class_getInstanceMethod([self class], asel);
    //IMP imp = class_getMethodImplementation([self class], asel);
    //IMP impp = method_getImplementation(method);
    IMP imp =  [self methodForSelector:asel];
    void (*testIMP)(id,SEL,id) = (void*)imp;
    testIMP(self,asel,@"dd");
}


有两个参数情况且有返回值
- (NSString*)testIMP:(NSString*)str seg:(NSString*)seg{
    NSLog(@"SUCCESS   %@ %@",str,seg);
    return @"hdhd";
}

- (void)dowork{
    NSLog(@"dowork");
    SEL asel = NSSelectorFromString(@"testIMP:seg:");
   // SEL asell = @selector(did);
   // Method method = class_getInstanceMethod([self class], asel);
    //IMP imp = class_getMethodImplementation([self class], asel);
    //IMP impp = method_getImplementation(method);
    IMP imp =  [self methodForSelector:asel];
    NSString* (*testIMP)(id,SEL,id,id) = (void*)imp;
    NSString* str = testIMP(self,asel,@"dd",@"cc");
    NSLog(@"%@",str);
}


有多个参数
- (NSString*)testIMP:(NSString*)str seg:(NSString*)seg dr:(NSString*)dr{
    NSLog(@"SUCCESS   %@ %@",str,seg);
    return @"hdhd";
}

- (void)dowork{
    NSLog(@"dowork");
    SEL asel = NSSelectorFromString(@"testIMP:seg:dr:");
   // SEL asell = @selector(did);
   // Method method = class_getInstanceMethod([self class], asel);
    //IMP imp = class_getMethodImplementation([self class], asel);
    //IMP impp = method_getImplementation(method);
    IMP imp =  [self methodForSelector:asel];
    NSString* (*testIMP)(id,SEL,id,id,id) = (void*)imp;
    NSString* str = testIMP(self,asel,@"dd",@"cc",@"dd");
    NSLog(@"%@",str);
}
``
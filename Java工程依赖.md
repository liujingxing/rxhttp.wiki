Java 工程在编译时，需要传递一个platform参数给注解编译器
如下：
```
//Java平台需要传入platform参数，传入java即可，与Android 平台的区别是少了RxHttp#asBitmap方法                
javaCompileOptions {                                                              
    annotationProcessorOptions {                                                  
        arguments = [platform: 'java']                                            
    }                                                                             
}                                                                                 
```
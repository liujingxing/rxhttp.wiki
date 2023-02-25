[首次集成RxHttp，却没有RxHttp这个类？](https://github.com/liujingxing/rxhttp/wiki/FAQ#%E9%A6%96%E6%AC%A1%E9%9B%86%E6%88%90rxhttp%E5%8D%B4%E6%B2%A1%E6%9C%89rxhttp%E8%BF%99%E4%B8%AA%E7%B1%BB)

[Android Studio提示找不到RxHttp类？](https://github.com/liujingxing/rxhttp/wiki/FAQ#android-studio%E6%8F%90%E7%A4%BArxhttp%E7%B1%BB%E6%89%BE%E4%B8%8D%E5%88%B0)

[使用了相关注解，没生成相关方法？](https://github.com/liujingxing/rxhttp/wiki/FAQ#%E4%BD%BF%E7%94%A8%E4%BA%86%E7%9B%B8%E5%85%B3%E6%B3%A8%E8%A7%A3%E6%B2%A1%E7%94%9F%E6%88%90%E7%9B%B8%E5%85%B3%E6%96%B9%E6%B3%95)

[集成了RxHttp，却找不到toObservableResponse(Class<T>)方法？](https://github.com/liujingxing/rxhttp/wiki/FAQ#%E9%9B%86%E6%88%90%E4%BA%86rxhttp%E5%8D%B4%E6%89%BE%E4%B8%8D%E5%88%B0asresponseclasst%E6%96%B9%E6%B3%95)

[关于超时问题](https://github.com/liujingxing/rxhttp/wiki/FAQ#%E5%85%B3%E4%BA%8E%E8%B6%85%E6%97%B6%E9%97%AE%E9%A2%98)

[生成了RxHttp类，却没有toObservableXxx方法?](https://github.com/liujingxing/rxhttp/wiki/FAQ#%E7%94%9F%E6%88%90%E4%BA%86rxhttp%E7%B1%BB%E5%8D%B4%E6%B2%A1%E6%9C%89asxxx%E6%96%B9%E6%B3%95)

[token过期，如何处理？](https://github.com/liujingxing/rxhttp/wiki/FAQ#token%E8%BF%87%E6%9C%9F%E5%A6%82%E4%BD%95%E5%A4%84%E7%90%86)

[如何切换主线程](https://github.com/liujingxing/rxhttp/wiki/FAQ#%E5%A6%82%E4%BD%95%E5%88%87%E6%8D%A2%E4%B8%BB%E7%BA%BF%E7%A8%8B)

[如何发送同步请求](https://github.com/liujingxing/okhttp-RxHttp/wiki/%E6%8C%87%E5%AE%9A%E8%AF%B7%E6%B1%82%E3%80%81%E5%9B%9E%E8%B0%83%E7%BA%BF%E7%A8%8B)

[找不到`as(RxLife.as(this))`方法？](https://github.com/liujingxing/rxhttp/wiki/FAQ#%E6%89%BE%E4%B8%8D%E5%88%B0asrxlifeasthis%E6%96%B9%E6%B3%95)

[显示/销毁loading弹窗](https://github.com/liujingxing/rxhttp/wiki/FAQ#%E6%98%BE%E7%A4%BA%E9%94%80%E6%AF%81loading%E5%BC%B9%E7%AA%97)

[服务器返回数据不规范，导致数据解析异常](https://github.com/liujingxing/rxhttp/wiki/FAQ#%E6%9C%8D%E5%8A%A1%E5%99%A8%E8%BF%94%E5%9B%9E%E6%95%B0%E6%8D%AE%E4%B8%8D%E8%A7%84%E8%8C%83%E5%AF%BC%E8%87%B4%E6%95%B0%E6%8D%AE%E8%A7%A3%E6%9E%90%E5%BC%82%E5%B8%B8)


## 首次集成RxHttp，却没有RxHttp这个类？

***@Override、[@DefaultDomain](https://github.com/liujingxing/okhttp-RxHttp/wiki/%E6%B3%A8%E8%A7%A3%E4%BD%BF%E7%94%A8#defaultdomain)、[@Doman](https://github.com/liujingxing/okhttp-RxHttp/wiki/%E6%B3%A8%E8%A7%A3%E4%BD%BF%E7%94%A8#domain)、[@Param](https://github.com/liujingxing/okhttp-RxHttp/wiki/%E9%AB%98%E7%BA%A7%E5%8A%9F%E8%83%BD#%E8%87%AA%E5%AE%9A%E4%B9%89param)、[@Parser](https://github.com/liujingxing/okhttp-RxHttp/wiki/%E9%AB%98%E7%BA%A7%E5%8A%9F%E8%83%BD#%E8%87%AA%E5%AE%9A%E4%B9%89parser)、[@OkClient](https://github.com/liujingxing/okhttp-RxHttp/wiki/%E6%B3%A8%E8%A7%A3%E4%BD%BF%E7%94%A8#okclient)、[@Converter](https://github.com/liujingxing/okhttp-RxHttp/wiki/%E6%B3%A8%E8%A7%A3%E4%BD%BF%E7%94%A8#converter)***

如果你使用`kapt/annotationProcessor`依赖`rxhttp-compiler`，则会在编译期间检索以上7个注解，如果一个注解都未检索到，就不会工作(ksp检索不到注解，照样工作)，也就不会生成RxHttp类；

对于大部分人来说，项目中都会用到`@Override`注解，所以我们无需手动添加任何注解就可以，但如果你是新建子Module，并在该module依赖了`rxhttp-compiler`,则需要手动使用以上任一注解

 **注意：rxhttp-compiler只会在本Module检索注解，故请不要在A Module依赖rxhttp-compiler，却在B Module使用以上任一注解，即使A依赖B或者B依赖A**

[ksp、kapt、annotationProcessor 用法及区别](https://github.com/liujingxing/rxhttp/wiki/ksp%E3%80%81kapt%E3%80%81annotationProcessor-%E7%94%A8%E6%B3%95%E5%8F%8A%E5%8C%BA%E5%88%AB)

检查步骤如下：

1. 检查是否有依赖`rxhttp-compiler`如：
```gradle
//x.x.x为具体版本号
ksp/kapt/annotationProcessor 'com.github.liujingxing.rxhttp:rxhttp-compiler:x.x.x' 
``` 

2. 检查依赖`rxhttp-compiler`的Module有没有使用以上任一注解，如果没有，请手动使用其中一个

3. 如果项目集成了kotlin，请使用`ksp/kapt`关键字依赖注解处理器，并且要导入`kotlin-kapt/ksp`插件，如下：
```gradle
plugins {
    // ksp/kapt choose one
    // id 'kotlin-kapt'
    id 'com.google.devtools.ksp' version '1.8.0-1.0.9'   //1.8.0为kotlin版本号，1.0.9为ksp版本号
}
dependencies {
   ksp/kapt 'com.github.liujingxing.rxhttp:rxhttp-compiler:x.x.x’ (x.x.x为具体版本号)
}
```

4. 如果你使用`ksp`依赖`rxhttp-compiler`,还需要通过以下代码告诉`Android Studio`ksp生成的kotlin代码路径，如下：

```gradle

//gradle 插件4.x及以下版本，在android.defaultConfig标签
sourceSets.debug {
    java.srcDir("build/generated/ksp/debug/kotlin")
}

//gradle 插件4.x以上版本
kotlin {
    sourceSets.debug {
        //如果通过productFlavors配置了多渠道，则配置 /build/generated/ksp/xxxDebug/kotlin 其中xxx就是渠道号
        kotlin.srcDir("build/generated/ksp/debug/kotlin")
    }
} 

//当然，如果你通过productFlavors配置了多渠道，也可通过以下方式动态告知Android studio 
android.applicationVariants.all { variant ->                              
    if (variant.buildType.name == 'debug') {                              
        sourceSets {                                                      
            main {                                                        
                java.srcDir("build/generated/ksp/${variant.name}/kotlin") 
            }                                                             
        }                                                                 
    }                                                                     
}                                                                         
```

5. 最后rebuild一下项目，这是必须的

经过以上步骤，就会在`build`文件夹下生成RxHttp类，然而，少部分人的项目会将`build`文件夹设置为忽略，如下：

![ignore_build.png](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/3a5619d76730447584bb5489be3c596f~tplv-k3u1fbpfcp-watermark.image)

此时项目中`build`文件夹下的类是无法被引用到的，需要你在上面配置中将`build`文件夹移除，此时项目中就可以引用到`RxHttp`类。

经过以上步骤后还未生成RxHttp类，请联系我。

## Android Studio提示RxHttp类找不到？

首先，明确一点，该问题并不是RxHttp的问题，而是项目中其它代码存在问题，导致编译不通过，从而无法生成RxHttp类，只需要在Android studio中的错误列表中，找出罪魁祸首，把它解决即可，如下图所示：

![rxhttp_not_found_case.png](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/f79ddcb68cee43dd88ad4da3372c282c~tplv-k3u1fbpfcp-watermark.image)

## 使用了相关注解，没生成相关方法？

***rxhttp-compiler只会在本Module检索注解，检索不到，就不会生成相关方法，故请不要在A Module依赖rxhttp-compiler，却在B Module使用注解***

## 集成了RxHttp，却找不到`toObservableResponse(Class<T>)`方法？

- 1、该方法是通过RxJava实现的，需要你依赖RxJava

- 2、该方法是通过自定义解析器+注解在编译期间通过`rxhttp-compiler`自动生成的，详情查看[自定义Parser](https://github.com/liujingxing/okhttp-RxHttp/wiki/%E9%AB%98%E7%BA%A7%E5%8A%9F%E8%83%BD#%E8%87%AA%E5%AE%9A%E4%B9%89Parser)

## 生成了RxHttp类，却没有toObservableXxx方法?

toObservableXxx方法内部是通过RxJava实现的，所以需要你单独依赖RxJava，并告知RxHttp你依赖的RxJava版本，如下：
```java
dependencies {    
    //rxjava2   (RxJava2/Rxjava3二选一，使用asXxx方法时必须)
    implementation 'io.reactivex.rxjava2:rxjava:2.2.8'
    implementation 'io.reactivex.rxjava2:rxandroid:2.1.1'
    implementation 'com.github.liujingxing.rxlife2:rxlife-rxjava2:2.2.2' //管理RxJava2生命周期，页面销毁，关闭请求

    //rxjava3
    implementation 'io.reactivex.rxjava3:rxjava:3.1.6'
    implementation 'io.reactivex.rxjava3:rxandroid:3.0.2'
    implementation 'com.github.liujingxing.rxlife:rxlife-rxjava3:2.2.2' //管理RxJava3生命周期，页面销毁，关闭请求
}
```

<details open>
<summary>通过ksp告知RxHttp你依赖的RxJava版本</summary>
 
```java
ksp {
    //依赖了RxJava时，rxhttp_rxjava参数为必须，传入RxJava版本号
    arg("rxhttp_rxjava", "3.1.6") 
}
```
 
</details>

<details>
<summary>通过kapt告知RxHttp你依赖的RxJava版本</summary>
 
```java
kapt {
    arguments {
        //依赖了RxJava时，rxhttp_rxjava参数为必须，传入RxJava版本号
        arg("rxhttp_rxjava", "3.1.6")  
    }
}
```
 
</details>
 
<details>
<summary>通过javaCompileOptions告知RxHttp你依赖的RxJava版本</summary>
 
```java
android {
    defaultConfig {
        javaCompileOptions {
            annotationProcessorOptions {
                arguments = [
                    //使用toObservableXxx方法时必须，传入你依赖的RxJava版本
                    rxhttp_rxjava: '3.1.6', 
                ]
            }
        }
    }
}
```
 
</details>

`注：ksp/kapt/javaCompileOptions选其一`

配置好后，rebuild即可

## token过期，如何处理？

token过期涉及到具体的业务逻辑，RxHttp不可能做出深度封装。但在Demo中，已经有相关案例，详细请查看[TokenInterceptor](https://github.com/liujingxing/okhttp-RxHttp/blob/master/app/src/main/java/com/example/httpsender/interceptor/TokenInterceptor.java)类。

## 如何切换主线程

RxHttp默认在IO线程发请求，也默认在IO线程回调，可以通过以下两种方式将回调切换到主线程

```java
//方式1 通过RxAndroid
RxHttp.get("/service/...")                                             
    .toObservableString()                                                        
    .observeOn(AndroidSchedulers.mainThread())  //通过RxAndroid切换主线程     
    .subscribe(s -> {                                                  
                                                                       
    }, throwable -> {                                                  
                                                                       
    });                                                                
                                                                       
//方式2，通过RxLife                                                                       
RxHttp.get("/service/...")                                             
    .toObservableString()                                                        
    .as(RxLife.asOnMain(this))  //kotlin 使用lifeOnMain(this)替代       
    .subscribe(s -> {                                                  
                                                                       
    }, throwable -> {                                                  
                                                                       
    });                                                                
```
第一种方式不依赖于任何环境，任何地方都可直接调用；

第二种方式依赖于FragmentActivity/Fragment/ViewMode/View等环境，既切换主线程，又可绑定当前环境生命周期，做到页面销毁，自动关闭请求

## 显示/销毁loading弹窗

有两种方式，如下：

```java
//方式1 监听各个回调
RxHttp.get("/service/...")                                                     
    .toObservableString()                                                                
    .observeOn(AndroidSchedulers.mainThread())   //控制下游在主线程执行                 
    .doOnSubscribe(disposable -> {                                            
        //请求开始                                                                
    })                                                                         
    .doFinally(() -> {                                                        
        //请求结束，不管成功/失败都会回调                                                    
    })                                                                         
    .subscribe(s -> {                                                         
        //请求成功                                                                
    }, throwable -> {                                                         
        //请求失败                                                                
    });                                                                       
  
//方式2 自定义Observer对象，订阅时传入
public class LoadingObserver<T> implements Observer<T>() {                                       
     @Override                                                             
     public void onSubscribe(Disposable d) {                               
         //请求开始，显示弹窗                                                           
     }                                                                     
                                                                              
     @Override                                                             
     public void onNext(T t) {                                        
         //请求成功                                                            
     }                                                                     
                                                                              
     @Override                                                             
     public void onError(Throwable e) {                                    
         //请求失败，销毁弹窗                                                            
     }                                                                     
                                                                              
     @Override                                                             
     public void onComplete() {                                            
         //请求完成，仅在成功时才会回调 ，销毁弹窗                                                 
     }                                                                     
}                                                                           
RxHttp.get("/service/...")                                                    
    .toObservableString()                                                               
    .observeOn(AndroidSchedulers.mainThread())   //控制下游在主线程执行                 
    .subscribe(new LoadingObserver<String>());                                                                                                                                            
```
***注: 第二种方式，onComplete回调，仅在请求成功时才会回调***

## 服务器返回数据不规范，导致数据解析异常

服务器正常情况下返回如下格式
```java
{"code":200,"msg":"success","data":{}}
```
然而在异常情况下，返回的`data`字段却是五花八门，如：
```java
//data是空字符串
{"code":100,"msg":"fail","data":""}
//或者 data是详细的错误描述
{"code":100,"msg":"fail","data":"请求失败"}
//甚至 data是一个数组对象
{"code":100,"msg":"fail","data":[]}
```
此时，如果我们传入对象去解析`data`字段，必将解析失败，从而拿不到`code`、`msg`字段。

对于以上情况，我们分两种场景：

***1、客户端不需要`data`字段***

现实开发中，客户端常会遇到不需要`data`字段的接口，例如关注接口，不管成功/失败，我们只需要拿到`code`字段，给出对应的提示即可，所以此时，我们不用管服务端返回的`data`字段是什么样的，因为我们用不上，故我们只需要传入`String`类型去解析`data`字段即可，如下：
```java
RxHttp.get("/service/...")                                             
    .toObservableResponse(String.class)  //传入String类型，不管服务端返回的data字段是什么类型，都不会解析失败                                            
    .subscribe(s -> {                                                  
                                                                       
    }, throwable -> {                                                  
                                                                       
    });
```
然而，还有一种情况，服务端可能不返回`data`字段，此时我们传入的String类型的`data`字段就会为`null`，而自定义解析器不允许返回`null`(RxJava不允许传递null值)，故我们需要在解析器里做下额外的判断，如下：
```java
    @Override
    public T onParse(okhttp3.Response response) throws IOException {
        Response<String> data = Converter.convertTo(response, Response.class, types)
        T t = data.getData();
        if (t == null && types[0] == String.class) {
            //判断我们传入的泛型是String对象，就给t赋值""字符串，确保t不为null
            t = (T) ""; 
        }
        if (data.getCode() != 200 || t == null) {
            throw new ParseException(String.valueOf(data.getCode()), data.getMsg(), response);
        }
        return t;
    }
```
以上代码，会在`data`字段为`null`时，判断我们传入的泛型是不是String类型，是的话，赋值空字符串，确保data不为空，这样就能确保数据正常解析。

***2、客户端需要`data`字段***

正常情况，data是一个对象，而异常情况下，服务端返回data为`""`或者`[]`，这样如果我们直接用Gson一次性解析，肯定会报`JsonSyntaxException`异常，此时，我们只能分两步解析，如下：

```java
    @Override
    public T onParse(okhttp3.Response response) throws IOException {
        //第一步，解析code、msg字段，把data当成String对象
        Response<String> data = Converter.convertTo(response, Response.class, String.class)
        T t = null;
        if (data.getCode() == 200) {  //假设200代表正常情况
            //第二步，取出data字段，转换成我们想要的对象
            t = GsonUtil.getObject(data.getData(), types[0]);
        }
        if (t == null && types[0] == String.class) {
            //判断我们传入的泛型是String对象，就给t赋值""字符串，确保t不为null
            t = (T) ""; 
        }
        if (data.getCode() != 200 || t == null) {
            throw new ParseException(String.valueOf(data.getCode()), data.getMsg(), response);
        }
        return t;
    }
```
以上代码，结合了第一种`客户端不需要data字段`的情况，第一步就是先解析code、msg字段，如果code正确，再去解析data字段，这样就确保解析不会抛出异常。

## 找不到`as(RxLife.as(this))`方法？

该方法RxJava2才有，RxJava3请使用`to`操作符替代，如：`to(RxLife.to(this))`或`to(RxLife.toMain(this))`


## 关于超时问题

RxHttp内部并不会直接抛出超时异常，超时异常是由`OkHttp`抛出，`RxHttp`负责原样传递而已，所以，遇到超时问题，请不要怀疑是RxHttp的问题，你可根据以下规则去排查超时原因：

- 先检查网络问题，`流量、wifi`都试试，还是超时，换个手机再试试
- 使用postman等工具试试正常响应时间需要多久，如果正常响应时间都比较慢，在代码中可以适当加大超时时间，RxHttp内部默认的读、写、连接超时均为10s，[如何配置超时时间，点击这样](https://github.com/liujingxing/okhttp-RxHttp/wiki/%E8%B6%85%E6%97%B6%E8%AE%BE%E7%BD%AE)
- 如果是下载遇到偶现超时问题，请不要在下载链接后带时间戳等动态参数(即每次发请求，key对应的参数值都不一样)，因为大多数服务器都有自带缓存，如果你每次传递的参数都不一样，服务器就不会走缓存，下载可能就会很慢，从而导致超时




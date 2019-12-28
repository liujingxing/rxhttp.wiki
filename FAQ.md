## RxHttp类没有自动生成，报红检查步骤

1. 检查有没有依赖注解处理器
如：annotationProcessor 'com.rxjava.rxhttp:rxhttp-compiler:x.x.x’ (x.x.x为具体版本号)

2. rebuild一下项目

3. kotlin用户，要使用kapt依赖注解处理器，
如：kapt 'com.rxjava.rxhttp:rxhttp-compiler:x.x.x’ (x.x.x为具体版本号)

4. kotlin用户，检查Module的build.gradle文件中，有没有导入kapt插件
如：apply plugin: 'kotlin-kapt'

经过以上步骤后还未生成RxHttp类，请联系我。

## 1、RxHttp支持Https吗？

答：支持，RxHttp内置默认的OkHttpClient对象，如下：

```java
new OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS)
    .readTimeout(10, TimeUnit.SECONDS)
    .writeTimeout(10, TimeUnit.SECONDS)
    .sslSocketFactory(sslSocketFactory, trustAllCert) //添加信任证书
    .hostnameVerifier((hostname, session) -> true) //忽略host验证
    .build();
```
## 2、RxHttp支持缓存处理吗？

答：支持，但是RxHttp默认没有做任何缓存处理，如有需要，请自定义OkHttpClient对象开启缓存，并使用RxHttp发送请求时，使用`cacheControl(CacheControl cacheControl)`设置缓存策略

## 3、RxHttp如何支持session或者token？

答：session或者token涉及到具体的业务逻辑，故RxHttp暂时并没有做深度封装。如有需要，可自定义OkHttpClient对象通过拦截器去实现。

## 4、RxHttp支持kotlin吗？

答：必须支持，但是依赖注解处理器时，需要使用kapt代替annotationProcessor

## 5、RxHttp如何支持多任务列表下载

答：在最新的Demo中，已有案例，欢迎下载Demo体验
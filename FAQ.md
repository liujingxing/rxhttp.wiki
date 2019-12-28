## 问题简答
最后，借此机会，简单解答一下读者反馈的问题

#### 1、RxHttp支持Https吗？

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
#### 2、RxHttp支持缓存处理吗？

答：支持，但是RxHttp默认没有做任何缓存处理，如有需要，请自定义OkHttpClient对象开启缓存，并使用RxHttp发送请求时，使用`cacheControl(CacheControl cacheControl)`设置缓存策略

#### 3、RxHttp如何支持session或者token？

答：session或者token涉及到具体的业务逻辑，故RxHttp暂时并没有做深度封装。如有需要，可自定义OkHttpClient对象通过拦截器去实现。

#### 4、RxHttp支持kotlin吗？

答：必须支持，但是依赖注解处理器时，需要使用kapt代替annotationProcessor

#### 5、RxHttp如何支持多任务列表下载

答：在最新的Demo中，已有案例，欢迎下载Demo体验
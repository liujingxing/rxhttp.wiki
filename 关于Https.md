关于`https`,需要你自定义OkHttpClient对象，RxHttp内部默认的OkHttpClient对象如下：

```java
private static OkHttpClient getDefaultOkHttpClient() {                                 
    SSLParams sslParams = HttpsUtils.getSslSocketFactory();                            
    return new OkHttpClient.Builder()                                                  
        .connectTimeout(10, TimeUnit.SECONDS)                                          
        .readTimeout(10, TimeUnit.SECONDS)                                             
        .writeTimeout(10, TimeUnit.SECONDS)                                            
        .sslSocketFactory(sslParams.sSLSocketFactory, sslParams.trustManager) //添加信任证书 
        .hostnameVerifier((hostname, session) -> true) //忽略host验证                      
        .build();                                                                      
}                                                                                      
```
以上代码在`RxHttpPlugins`类中可找到


- 设置可访问所有的https网站
```java
HttpsUtils.SSLParams sslParams = HttpsUtils.getSslSocketFactory();
OkHttpClient okHttpClient = new OkHttpClient.Builder()
        .sslSocketFactory(sslParams.sSLSocketFactory, sslParams.trustManager)
         //其他配置
        .build();
RxHttpPlugins.init(okHttpClient);
```

- 设置具体的证书
```java
HttpsUtils.SSLParams sslParams = HttpsUtils.getSslSocketFactory(证书的inputstream, null, null);
OkHttpClient okHttpClient = new OkHttpClient.Builder()
        .sslSocketFactory(sslParams.sSLSocketFactory, sslParams.trustManager))
         //其他配置
        .build();
RxHttpPlugins.init(okHttpClient);
```


- 双向认证

```java
HttpsUtils.SSLParams sslParams = HttpsUtils.getSslSocketFactory(
	证书的inputstream, 
	本地证书的inputstream, 
	本地证书的密码)
OkHttpClient okHttpClient = new OkHttpClient.Builder()
        .sslSocketFactory(sslParams.sSLSocketFactory, sslParams.trustManager))
         //其他配置
        .build();
RxHttpPlugins.init(okHttpClient);
```
框架中只是提供了几个实现类，你可以自行实现SSLSocketFactory，传入sslSocketFactory即可。

***注: HttpsUtils类来源于[鸿洋的okhttputils](https://github.com/hongyangAndroid/okhttputils/blob/master/okhttputils/src/main/java/com/zhy/http/okhttp/https/HttpsUtils.java)，其中原理请查看[Android Https相关完全解析 当OkHttp遇到Https](https://blog.csdn.net/lmj623565791/article/details/48129405)***


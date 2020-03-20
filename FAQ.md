## 1、RxHttp类没有生成，检查步骤

RxHttp类是注解处理器`rxhttp-compiler`通过在本Module检索`@Override、@DefaultDomain、@Doman、@Param、@Parser、@Converter`中任一注解自动生成的，如果一个注解都没检索到，就不会生成RxHttp类。需要注意的是，注解处理器只会在本Module检索注解，所以，注解处理器的依赖及注解的使用要在同一个Module。

检查步骤如下：

1. 检查有没有依赖注解处理器
如：annotationProcessor 'com.rxjava.rxhttp:rxhttp-compiler:x.x.x’ (x.x.x为具体版本号)

2. 检查项目依赖注解处理器的Module有没有使用以上任一注解，如果没有，请手动使用其中一个

3. rebuild一下项目，到这，纯Java项目检查完毕

4. 项目集成了kotlin，要使用`kapt`关键字依赖注解处理器，并且要导入`kapt`插件，如下：
```java
apply plugin: 'kotlin-kapt'
dependencies {
   kapt 'com.rxjava.rxhttp:rxhttp-compiler:x.x.x’ (x.x.x为具体版本号)
}
```

经过以上步骤后还未生成RxHttp类，请联系我。

## 2、使用了注解，没生成相关方法？

答：由于注解处理器只会在本Module检索注解，故需要在注解处理器所在的Module中使用相关注解，否则将检索不到注解，就不会生成对应方法

## 3、RxHttp支持Https吗？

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
## 4、RxHttp支持缓存处理吗？

答：支持，详情查看[缓存策略](https://github.com/liujingxing/okhttp-RxHttp/wiki/%E7%BC%93%E5%AD%98%E7%AD%96%E7%95%A5)

## 5、RxHttp如何处理token过期的情况？

答：token过期涉及到具体的业务逻辑，故RxHttp不可能做出深度封装。但在Demo中，已经有相关案例，详细请查看TokenInterceptor类。

## 6、RxHttp支持kotlin吗？

答：必须支持，但是依赖注解处理器时，需要使用kapt代替annotationProcessor

## 7、RxHttp如何支持多任务列表下载

答：在最新的Demo中，已有案例，欢迎下载Demo体验
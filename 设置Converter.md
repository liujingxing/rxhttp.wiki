RxHttp提供了5个Converter，如下：
```java
//非必须，根据自己需求选择 RxHttp默认内置了GsonConverter
implementation 'com.github.liujingxing.rxhttp:converter-fastjson:2.7.3'
implementation 'com.github.liujingxing.rxhttp:converter-jackson:2.7.3'
implementation 'com.github.liujingxing.rxhttp:converter-moshi:2.7.3'
implementation 'com.github.liujingxing.rxhttp:converter-protobuf:2.7.3'
implementation 'com.github.liujingxing.rxhttp:converter-simplexml:2.7.3'
```

## 1、设置全局Converter
在初始化时，配置全局Converter，如下:

```java
IConverter converter = FastJsonConverter.create();
RxHttpPlugins.init(OKHttpClient)
    .setConverter(converter)
    ...  //其它初始化配置
```
## 2、为请求设置单独的Converter

首先需要在任意public类中通过@Converter注解声明Converter，如下：
```java
public class RxHttpManager {
    @Converter(name = "XmlConverter") //指定Converter名称
    public static IConverter xmlConverter = XmlConverter.create();
}
```
然后，rebuild 一下项目，就在自动在RxHttp类中生成`setXmlConverter()`方法，随后就可以调用此方法为单个请求指定Converter，如下：

```java
RxHttp.get("/service/...")
    .setXmlConverter()   //指定使用XmlConverter，不指定，则使用全局的Converter
    .asObject(NewsDataXml.class)
    .as(RxLife.asOnMain(this))  //感知生命周期，并在主线程回调
    .subscribe(dataXml -> {
        //成功回调
    }, error -> {
        //失败回调
    });
```
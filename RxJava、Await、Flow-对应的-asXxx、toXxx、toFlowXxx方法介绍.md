| 方法说明 | RxJava | Await | Flow |
| --- | --- | --- | --- |
| 获取String | `asString()` | `toStr()` | `toFlow<String>()` |
| 获取任意Bean类| `asClass<Bean>()`<br>`asClass(Bean.class)` | `toClass<Bean>()` | `toFlow<Bean>()`|
| 获取List\<Bean>| `asList<Bean>()` <br> `asList(Bean.class)`| `toList<Bean>()`| `toFlow<List<Bean>>()` |
| 获取Bitmap| `asBitmap()`| `toBitmap()`| `toFlowBitmap()` |
| 获取响应头| `asHeaders()`| `toHeaders()`| `toFlowHeaders`|
| 获取okhttp3.Response| `asOkResponse()`| `toOkResponse()`| `toFlowOkResponse()`|
| 获取自定义解析器返回值| `asParser(Parser)`| `toParser(Parser)`| `toParser(Parser).asFlow()`|
| 下载| `asDownload(String)`| `toDownload(String)`| `toFlow(String)`|
| 断点下载|`asAppendDownload(String)`|`toDownload(String, Boolean)` | `toFlow(String, Boolean)`|
| Android 10下载| `asDownload(Context, Uri)`| `toDownload(Context, Uri)`| `toFlow(Context, Uri)`|
| Android 10断点下载|`asAppendDownload(Context, Uri)` | `toDownload(Context, Uri, Boolead)`| `toFlow(Context, Uri, Boolean)`|
| 下载进度监听| 以上下载方法均支持传入进度回调接口| 同理| 同理|
| 上传进度监听| asXxx方法前调用<br>`upload(progressCallback)`| toXxx方法前调用<br>`upload(CoroutineScope, progressCallback)`<br>但不推荐，Flow性能更优 | `toFlow<T> { 进度回调 }`|
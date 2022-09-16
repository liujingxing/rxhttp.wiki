| 方法说明 | RxJava<br>(Java)| RxJava<br>(kotlin) | Await | Flow |
| --- | --- | --- | --- | --- |
| 获取String | `asString()`| `asString()` | `toStr()` | `toFlow<String>()` |
| 获取任意Bean类| `asClass(Bean.class)`| `asClass<Bean>()` | `toClass<Bean>()` | `toFlow<Bean>()`|
| 获取List\<Bean>|  `asList(Bean.class)`| `asList<Bean>()` | `toList<Bean>()`| `toFlow<List<Bean>>()` |
| 获取Bitmap| `asBitmap()`| `asBitmap()`| `toBitmap()`| `toFlowBitmap()` |
| 获取响应头| `asHeaders()`| `asHeaders()`| `toHeaders()`| `toFlowHeaders`|
| 获取okhttp3.Response| `asOkResponse()`| `asOkResponse()`| `toOkResponse()`| `toFlowOkResponse()`|
| 获取自定义解析器返回值| `asParser(Parser)`| `asParser(Parser)`| `toParser(Parser)`| `toParser(Parser).asFlow()`|
| 下载| `asDownload(String)`| `asDownload(String)`| `toDownload(String)`| `toFlow(String)`|
| 断点下载|`asAppendDownload(String)`|`asAppendDownload(String)`|`toDownload(String, Boolean)` | `toFlow(String, Boolean)`|
| Android 10下载| `asDownload(Context, Uri)`| `asDownload(Context, Uri)`| `toDownload(Context, Uri)`| `toFlow(Context, Uri)`|
| Android 10断点下载|`asAppendDownload(Context, Uri)`|`asAppendDownload(Context, Uri)` | `toDownload(Context, Uri, Boolean)`| `toFlow(Context, Uri, Boolean)`|
| 下载进度监听| 以上下载方法均支持传入进度回调接口| 同理| 同理|同理|
| 上传进度监听| `RxHttp.postXxx("")`<br>`.upload(progressCallback)`<br>`.asXxx()`| `RxHttp.postXxx("")`<br>`.upload(progressCallback)`<br>`.asXxx()`| `RxHttp.postXxx("")`<br>`.upload(CoroutineScope, progressCallback)`<br>`.toXxx`<br>不推荐，Flow性能更优 | `toFlow<T> { 进度回调 }`|

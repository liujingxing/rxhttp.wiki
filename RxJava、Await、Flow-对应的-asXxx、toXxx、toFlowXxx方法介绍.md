
# v3.1.0及以上版本

<table>
  <tr>
     <th align="center">方法说明</th>
     <th align="center">Await</th>
     <th align="center">Flow</th>
     <th align="center">RxJava<br>(Java)</th>
     <th align="center">RxJava<br>(kotlin)</th>
  </tr>


<tr>
<td align="center">

```获取自定义解析器返回值```
</td>

<td align="center">

```toAwait(Parser)```
</td>
<td align="center">

```toFlow(Parser)```
</td>
<td align="center">

```toObservable(Parser)```
</td>
<td align="center">

```toObservable(Parser)```
</td>
</tr>




<tr>
<td align="center">

```自定义解析器```
</td>

<td align="center">

```toAwaitXxx<T>()```
</td>
<td align="center">

```toFlowXxx<T>()```
</td>
<td align="center">

```toObservableXxx(Class<T>)```
</td>
<td align="center">

```toObservableXxx<T>()```
</td>
</tr>




<tr>
<td align="center">

```获取String```
</td>
<td align="center">

```toAwaitString()```
</td>
<td align="center">

```toFlowString()```
</td>
<td align="center">

```toObservableString()```
</td>
<td align="center">

```toObservableString()```
</td>
</tr>




<tr>
<td align="center">

```获取任意Bean类```
</td>

<td align="center">

```toAwait<Bean>()```
</td>
<td align="center">

```toFlow<Bean>()```
</td>
<td align="center">

```toObservable(Bean.class)```
<td align="center">

```toObservable<Bean>()```
</td>
</tr>



<tr>
<td align="center">

```获取List<Bean>```
</td>

<td align="center">

```toAwaitList<Bean>()```
</td>
<td align="center">

```toFlowList<Bean>()```
</td>
<td align="center">

```toObservableList(Bean.class)```
</td>
<td align="center">

```toObservableList<Bean>()```
</td>
</tr>

<tr>
<td align="center">

```获取Bitmap```
</td>

<td align="center">

```toAwait<Bitmap>()```
</td>
<td align="center">

```toFlow<Bitmap>()```
</td>
<td align="center">

```toObservable(Bitmap.class)```
</td>
<td align="center">

```toObservable<Bitmap>()```
</td>
</tr>

<tr>
<td align="center">

```同时获取Bean类、okhttp3.Headers、okhttp3.Response```
</td>

<td>

```Java
RxHttp.get("/server/...")
  .toAwait<User>()
  .toAwaitOkResponse()
  .awaitResult {
    val user = it.body()
    val response = it.raw()
    val headers = it.headers()
  }
```
</td>
<td>

```Java
RxHttp.get("/server/...")
  .toFlow<User>()
  .toFlowOkResponse()
  .collect {
    val user = it.body()
    val response = it.raw()
    val headers = it.headers()
  }
```
</td>
<td>

```Java
RxHttp.get("/server/...")
  .toObservable(User.class)
  .toObservableOkResponse()
  .subscribe(res -> {
    User user = res.body()
    Response response = res.raw()
    Headers headers = res.headers()
  });
```
</td>
<td>

```Java
RxHttp.get("/server/...")
  .toObservable<User>()
  .toObservableOkResponse()
  .subscribe {
    val user = it.body()
    val response = it.raw()
    val headers = it.headers()
  }
```
</td>
</tr>


<tr>
<td align="center">

```下载/断点下载/带进度下载```
</td>

<td>

```Java
//普通下载
RxHttp.get("/server/...")
  .toDownloadAwait("本地绝对路径")
  ...

//断点下载
RxHttp.get("/server/...")
  .toDownloadAwait("本地绝对路径", true)
  ...

//如需监听进度，请使用Flow实现
```

<td>

```Java
//普通下载
RxHttp.get("/server/...")
  .toDownloadFlow("本地绝对路径")
  .onProgress {
    //下载进度回调
  }
  ...

//断点下载
RxHttp.get("/server/...")
  .toDownloadFlow("本地绝对路径", true)
  .onProgress {
    //下载进度回调
  }
  ...
```
</td>
<td>

```Java
//普通下载
RxHttp.get("/server/...")
  .toDownloadObservable("本地绝对路径")
  .onMainProgress(p -> {
    //下载进度回调，亦可调用onProgress方法
  })
  ...

//断点下载
RxHttp.get("/server/...")
  .toDownloadObservable("本地绝对路径", true)
  .onMainProgress(p -> {
    //下载进度回调，亦可调用onProgress方法
  })
  ...
```
</td>
<td>

```Java
//普通下载
RxHttp.get("/server/...")
  .toDownloadObservable("本地绝对路径")
  .onMainProgress {
    //下载进度回调，亦可调用onProgress方法
  }
  ...

//断点下载
RxHttp.get("/server/...")
  .toDownloadObservable("本地绝对路径", true)
  .onMainProgress {
    //下载进度回调，亦可调用onProgress方法
  }
  ...
```
</td>
</tr>


<tr>
<td align="center">

```Android 10下载/断点下载/带进度下载```
</td>

<td>

```Java
//断点下载，普通下载第3个参数不传即可
toDownloadAwait(Context, Uri, true)

//如需监听下载进度，请使用Flow实现
```

</td>
<td>

```Java
//断点下载，普通下载第3个参数不传即可
toDownloadFlow(Context, Uri, true)
  .onProgress { 
     //进度回调 
  }  
```
</td>
<td>

```Java
//断点下载，普通下载第3个参数不传即可
toDownloadObservable(Context, Uri, true) 
  .onMainProgress(p -> {
    //下载进度回调，亦可调用onProgress方法
  })
```
</td>
<td>

```Java
//断点下载，普通下载第3个参数不传即可
toDownloadObservable(Context, Uri, true) 
  .onMainProgress {
    //下载进度回调，亦可调用onProgress方法
  }
```
</td>
</tr>



<tr>
<td align="center">

```上传进度监听```
</td>

<td align="center">

```无，请使用Flow替代```
</td>
<td>

```Java
RxHttp.postXxx("")
  .toFlow<T>()
  .onProgress {
    //上传进度回调 
  }
  ...
```
</td>
<td>

```Java
RxHttp.postXxx("")
  .toObservableXxx(T.class)
  .onMainProgress(p -> { 
    //下载进度回调，亦可调用onProgress方法
  })      
  ...
```
</td>
<td>

```Java
RxHttp.postXxx("")
  .toObservableXxx<T>()
  .onMainProgress {
    //下载进度回调，亦可调用onProgress方法
  }
  ...
```
</td>
</tr>


</table>



# v3.0.0以下版本

<table>
  <tr>
     <th align="center">方法说明</th>
     <th align="center">Await</th>
     <th align="center">Flow</th>
     <th align="center">RxJava<br>(Java)</th>
     <th align="center">RxJava<br>(kotlin)</th>
  </tr>


<tr>
<td align="center">

```获取String```
</td>
<td align="center">

```toStr()```
</td>
<td align="center">

```toFlowString()```
</td>
<td align="center">

```asString()```
</td>
<td align="center">

```asString()```
</td>
</tr>




<tr>
<td align="center">

```获取任意Bean类```
</td>
<td align="center">

```toClass<Bean>()```
</td>
<td align="center">

```toFlow<Bean>()```
</td>
<td align="center">

```asClass(Bean.class)```
<td align="center">

```asClass<Bean>()```
</td>
</tr>



<tr>
<td align="center">

```获取List<Bean>```
</td>
<td align="center">

```toList<Bean>()```
</td>
<td align="center">

```toFlow<List<Bean>>()```
</td>
<td align="center">

```asList(Bean.class)```
</td>
<td align="center">

```asList<Bean>()```
</td>
</tr>



<tr>
<td align="center">

```获取Bitmap```
</td>
<td align="center">

```toBitmap()```
</td>
<td align="center">

```toFlowBitmap()```
</td>
<td align="center">

```asBitmap()```
</td>
<td align="center">

```asBitmap()```
</td>
</tr>

<tr>
<td align="center">

```获取响应头Headers```
</td>
<td align="center">

```toHeaders()```
</td>
<td align="center">

```toFlowHeaders()```
</td>
<td align="center">

```asHeaders()```
</td>
<td align="center">

```asHeaders()```
</td>
</tr>



<tr>
<td align="center">

```获取okhttp3.Response```
</td>
<td align="center">

```toOkResponse()```
</td>
<td align="center">

```toFlowOkResponse()```
</td>
<td align="center">

```asOkResponse()```
</td>
<td align="center">

```asOkResponse()```
</td>
</tr>



<tr>
<td align="center">

```获取自定义解析器返回值```
</td>
<td align="center">

```toParser(Parser)```
</td>
<td align="center">

```toParser(Parser).asFlow()```
</td>
<td align="center">

```asParser(Parser)```
</td>
<td align="center">

```asParser(Parser)```
</td>
</tr>



<tr>
<td align="center">

```下载```
</td>
<td align="center">

```toDownload(String)```
</td>
<td align="center">

```toFlow(String)```
</td>
<td align="center">

```asDownload(String)```
</td>
<td align="center">

```asDownload(String)```
</td>
</tr>



<tr>
<td align="center">

```断点下载```
</td>
<td align="center">

```toDownload(String, Boolean)```
</td>
<td align="center">

```toFlow(String, Boolean)```
</td>
<td align="center">

```asAppendDownload(String)```
</td>
<td align="center">

```asAppendDownload(String)```
</td>
</tr>



<tr>
<td align="center">

```Android 10下载```
</td>
<td align="center">

```toDownload(Context, Uri)```
</td>
<td align="center">

```toFlow(Context, Uri)```
</td>
<td align="center">

```asDownload(Context, Uri)```
</td>
<td align="center">

```asDownload(Context, Uri)```
</td>
</tr>



<tr>
<td align="center">

```Android 10断点下载```
</td>
<td align="center">

```toDownload(Context, Uri, Boolean)```
</td>
<td align="center">

```toFlow(Context, Uri, Boolean)```
</td>
<td align="center">

```asAppendDownload(Context, Uri)```
</td>
<td align="center">

```asAppendDownload(Context, Uri)```
</td>
</tr>



<tr>
<td align="center">

```下载进度监听```
</td>
<td align="center" colspan=4>

```以上下载方法均有重载的方法，支持最后一个参数传入进度回调接口```
</td>

</tr>



<tr>
<td align="center">

```上传进度监听```
</td>

<td>

```java
//不推荐，推荐Flow性能更优
RxHttp.postXxx("")
    .upload(CoroutineScope) {
        //进度回调 
    }
    .toXxx()
    ...
```
</td>
<td>

```java
RxHttp.postXxx("")
    .toFlow<T> {
        //进度回调 
    }
    ...
```
</td>
<td>

```java
RxHttp.postXxx("")
    .upload(progress -> { 
        //进度回调 
    })      
    .asXxx()
    ...
```
</td>
<td>

```java
RxHttp.postXxx("")
    .upload {
        //进度回调 
    }
    .asXxx()
    ...
```
</td>
</tr>


</table>
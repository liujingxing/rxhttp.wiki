
# v3.0.0及以上版本(计划中...)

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

```toAwaitBitmap()```
</td>
<td align="center">

```toFlowBitmap()```
</td>
<td align="center">

```toObservableBitmap()```
</td>
<td align="center">

```toObservableBitmap()```
</td>
</tr>

<tr>
<td align="center">

```获取响应头Headers```
</td>

<td align="center">

```toAwaitHeaders()```
</td>
<td align="center">

```toFlowHeaders()```
</td>
<td align="center">

```toObservableHeaders()```
</td>
<td align="center">

```toObservableHeaders()```
</td>
</tr>



<tr>
<td align="center">

```获取okhttp3.Response```
</td>

<td align="center">

```toAwaitOkResponse()```
</td>
<td align="center">

```toFlowOkResponse()```
</td>
<td align="center">

```toObservableOkResponse()```
</td>
<td align="center">

```toObservableOkResponse()```
</td>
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

```下载```
</td>

<td align="center">

```toAwait(String)```
</td>
<td align="center">

```toFlow(String)```
</td>
<td align="center">

```toObservable(String)```
</td>
<td align="center">

```toObservable(String)```
</td>
</tr>



<tr>
<td align="center">

```断点下载```
</td>

<td align="center">

```toAwait(String, Boolean)```
</td>
<td align="center">

```toFlow(String, Boolean)```
</td>
<td align="center">

```toObservable(String, boolean)```
</td>
<td align="center">

```toObservable(String, Boolean)```
</td>
</tr>



<tr>
<td align="center">

```Android 10下载```
</td>

<td align="center">

```toAwait(Context, Uri)```
</td>
<td align="center">

```toFlow(Context, Uri)```
</td>
<td align="center">

```toObservable(Context, Uri)```
</td>
<td align="center">

```toObservable(Context, Uri)```
</td>
</tr>



<tr>
<td align="center">

```Android 10断点下载```
</td>

<td align="center">

```toAwait(Context, Uri, Boolean)```
</td>
<td align="center">

```toFlow(Context, Uri, Boolean)```
</td>
<td align="center">

```toObservable(Context, Uri, boolean)```
</td>
<td align="center">

```toObservable(Context, Uri, Boolean)```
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
    .toAwaitXxx()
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
    .toObservableXxx()
    .onUploadProgress(progress -> { 
        //进度回调 
    })      
    ...
```
</td>
<td>

```java
RxHttp.postXxx("")
    .toObservableXxx()
    .onUploadProgress {
        //进度回调 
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
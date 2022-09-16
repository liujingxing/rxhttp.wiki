<table>
  <tr>
     <th align="center">方法说明</th>
     <th align="center">RxJava<br>(Java)</th>
     <th align="center">RxJava<br>(kotlin)</th>
     <th align="center">Await</th>
     <th align="center">Flow</th>
  </tr>

  <tr>
     <td align="center">

```获取String```
</td>
     <td align="center">

```asString()```
</td>
     <td align="center">

```asString()```
</td>
     <td align="center">

```toStr()```
</td>
     <td align="center">

```toFlowString()```
</td>
  </tr>


  <tr>
<td align="center">

```获取任意Bean类```
</td>
<td align="center">

```asClass(Bean.class)```
<td align="center">

```asClass<Bean>()```
</td>
<td align="center">

```toClass<Bean>()```
</td>
<td align="center">

```toFlow<Bean>()```
</td>
  </tr>

  <tr>
<td align="center">

```获取List<Bean>```
</td>
<td align="center">

```asList(Bean.class)```
</td>
<td align="center">

```asList<Bean>()```
</td>
<td align="center">

```toList<Bean>()```
</td>
<td align="center">

```toFlow<List<Bean>>()```
</td>
  </tr>

<tr>
<td align="center">

```获取Bitmap```
</td>
<td align="center">

```asBitmap()```
</td>
<td align="center">

```asBitmap()```
</td>
<td align="center">

```toBitmap()```
</td>
<td align="center">

```toFlowBitmap()```
</td>
</tr>

<tr>
<td align="center">

```获取响应头Headers```
</td>
<td align="center">

```asHeaders()```
</td>
<td align="center">

```asHeaders()```
</td>
<td align="center">

```toHeaders()```
</td>
<td align="center">

```toFlowHeaders()```
</td>
</tr>



<tr>
<td align="center">

```获取okhttp3.Response```
</td>
<td align="center">

```asOkResponse()```
</td>
<td align="center">

```asOkResponse()```
</td>
<td align="center">

```toOkResponse()```
</td>
<td align="center">

```toFlowOkResponse()```
</td>
</tr>



<tr>
<td align="center">

```获取自定义解析器返回值```
</td>
<td align="center">

```asParser(Parser)```
</td>
<td align="center">

```asParser(Parser)```
</td>
<td align="center">

```toParser(Parser)```
</td>
<td align="center">

```toParser(Parser).asFlow()```
</td>
</tr>



<tr>
<td align="center">

```下载```
</td>
<td align="center">

```asDownload(String)```
</td>
<td align="center">

```asDownload(String)```
</td>
<td align="center">

```toDownload(String)```
</td>
<td align="center">

```toFlow(String)```
</td>
</tr>



<tr>
<td align="center">

```断点下载```
</td>
<td align="center">

```asAppendDownload(String)```
</td>
<td align="center">

```asAppendDownload(String)```
</td>
<td align="center">

```toDownload(String, Boolean)```
</td>
<td align="center">

```toFlow(String, Boolean)```
</td>
</tr>



<tr>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
</tr>



<tr>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
<td align="center">

</td>
</tr>



<tr>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
</tr>



<tr>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
<td align="center">

``````
</td>
</tr>


  <tr>
     <td>

```java
RxHttp.postJson("")
    .upload{}      
    .asString()    
    .subscribe()   
```

</td>
     <td>第二列</td>
  </tr>

</table>
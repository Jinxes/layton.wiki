## 请求对象 (Request)

### Request 是什么？
Request 是一个可注入类，在初始化时加载请求的 Request 和 Header 信息，并支持对现有信息的增删改查。  
如果您使用依赖注入获取 Request 实例，就可以利用容器的特性携带自定义数据在各组件间传递。

### 如何使用 Request 对象？
Request 对象包含方法(部分):
* `getBodyParams()` 获取所有的 POST 或 PUT 参数
* `getBodyParam($key, $default = null)` 获取一个 POST 或 PUT 参数
* `withBodyParam($key, $value)` 设置一个 POST 或 PUT 参数
* `getQueryParams()`  获取所有 URL 参数
* `withQueryParams(array $query)`  设置一组 URL 参数
* `getParams()` 获取所有 input 参数
* `getContentType()` 获取请求的 Content-Type
* `withAttribute($key, $value)` 设置一个自定义参数
* `getAttribute($key)` 获取一个自定义参数
* `withHeader($name, $value)` 设置一条 HTTP 头信息
* `withoutHeader($name)` 删除一条 HTTP 头信息

```php
use Layton\Library\Http\Request;

// /test?id=1
$app->get('/test', function (Request $request) {
    $id = $request->getQueryParam('id');
    echo $id;
});
```
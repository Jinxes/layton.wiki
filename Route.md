## 路由组件 (Route)

### 路由是什么？
* 路由是 Layton 的请求匹配器，负责匹配和转发请求到中间件和控制器。
* 路由是 业务逻辑层的核心，所有用户态逻辑都由 route 匹配连接。

## 如何使用路由？
_路由的形式：_
1. 基于 app 的 root 路由:
```php
// /user
$app->get('/user', function () {

});
```
2. 路由组:
```php
// /api/user
$app->group('/api', function($route) {
    $route->get('/user', function () {

    });
});
```

_路由的种类：_
1. 闭包路由
```php
$app->get('/user', function () {

});
```
2. 控制器路由
```php
// TestController::index()
$app->get('/test', TestController::class . '>index');
```

### 路由的参数
路由可以通过 `:num`, `:str`, `all` 关键字匹配参数
1. 通过闭包函数接收:
```php
$app->get('/test/:num', function ($id) {
    echo $id;
});
```
访问 `/test/1`，输出 `1`

2. 通过控制器方法接收:
```php
class TestController
{
    public function test($id)
    {
        echo $id;
    }
}

$app->get('/test/:num', TestController::class . '>test');
```
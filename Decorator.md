## 装饰器 (Decorator)
装饰器是一种非常实用的设计模式，它可以在不改变现有函数内部结构的情况下，对函数进行扩展，极大的提升代码的复用率。  
很多流行的编程语言都在语言层面上实现了装饰器（如 Python， Java 和 ES7），但是，想在 PHP 中使用装饰器模式却并不那么优雅。  
**Layton 的 Decorator 意在解决这一痛点。**

### 如何使用装饰器？
_编写一个装饰器函数：_
```php
use Layton\Library\Http\Response;

// 将返回的数据用 json 格式输出
function jsonDecorator($callback) {
    return function(Response $response, $id) use ($callback) {
        $data = $callback($id);
        return $response->json($data);
    };
}
```
_在路由中添加装饰器：_
```php
$app->route('/app/:num', 'GET')->wrappers([
    jsonDecorator::class
])
(function($id) {
    return ['id' => $id];
});
```
当访问 http://localhost:8000/app/12 时，将输出
```
{"id":"12"}
```

### 添加装饰器的方式
1. 在路由生成器上添加
```php
$app->route('/app/:num', 'GET')->wrappers([
    decorator::class,
    ...
])
```
2. 在 Route 实例的末尾添加
```php
$app->route('/app/:num', 'GET')(Controller::class, 'index')->wrappers([
    decorator::class,
    ...
]);

$app->get('/api/user/:num', Ctrl::class . '>test')->wrappers([
    decorator::class,
    ...
]);
```

### Layton 对装饰器的定义：
* 必须是可调用对象
* 接收一个 Closure 对象作为参数
* 必须返回一个可调用对象
* 返回的可调用对象支持依赖注入
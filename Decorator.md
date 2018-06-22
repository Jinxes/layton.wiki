## 装饰器 (Decorator)
装饰器是一种非常实用的设计模式，它可以在不改变现有函数内部结构的情况下，对函数进行扩展，极大的提升代码的复用率。  
很多流行的编程语言都在语言层面上实现了装饰器（如 Python， Java 和 ES7），但是，想在 PHP 中使用装饰器模式却并不那么优雅。  
**Layton 的 Decorator 意在解决这一痛点。**

### Layton 装饰器的特点
* 必须是可调用对象
* 接收一个 Closure 对象作为参数
* 必须返回一个可调用对象
* 返回的可调用对象支持依赖注入

### 如何使用装饰器？
_编写一个装饰器函数：_
```php
use Layton\Library\Http\Response;

// 将返回的数组用 json 格式输出
function jsonDecorator($callback) {
    return function(Response $response) use ($callback) {
        $data = $callback();
        return $response->json($data);
    };
}
```

#### 为路由字段添加装饰器
_在快速路由中添加装饰器：_
```php
$app = new \Layton\App();

$app->get('/app', function() {
    return ['hello' => 'world'];
})->wrappers([
    jsonDecorator::class
]);
```
http://localhost/app  
```
{"hello":"world"}
```
_在路由生成器上添加装饰器：_
```php
$app->route('/app', ['GET'])
([ jsonDecorator::class ])
(function() {
    return ['hello' => 'world'];
});
```
http://localhost/app  
```
{"hello":"world"}
```

_在路由装饰器上添加装饰器：_
```php
$app->route('/app', ['GET'])
(function() {
    return ['hello' => 'world'];
})->wrappers([jsonDecorator::class]);
```
http://localhost/app  
```
{"hello":"world"}
```

### 通过装饰器添加参数
装饰器接收一个 $callback 参数，指向下一个装饰器或控制器，开发者可以利用 callback 函数给后续的组件添加参数：  
```php
$app = new \Layton\App();

function jsonDecorator($callback) {
    return function() use ($callback) {
        $name = 'Hello';
        return $callback($name);
    };
}

$app->get('/app', function($name) {
    echo $name;
})->wrappers([
    jsonDecorator::class
]);
```
http://localhost:8000/app
```
hello
```

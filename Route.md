## 路由组件 (Route)

### 路由是什么？
路由是 Layton 的请求匹配器，负责匹配和转发请求到中间件、装饰器和控制器，路由是业务逻辑层的核心，所有用户态逻辑都由 route 匹配连接。
Layton 实现了两种样式的路由，开发者可以自由选择，以适应不同的场景和习惯。

### 路由的原理
路由映射的原理是将收集到的路由信息拼装成几组 Route 对象，一个 Route 对象 称为一个“路由字段”，之后在 App 中对所有路由字段进行匹配，提取 URL 参数(attribute)后，将请求转发给对应的下层组件(中间件、控制器 等)。

### 快速路由 (Fast Route)
快速路由会在第一时间生成路由字段，并注册控制器。后续可以通过 middleWare 方法和 wrappers 方法注册中间件和装饰器。  
快速路由更加符合开发者对“路由”的主管印象，写法简洁易懂，更适合在传统架构中构建请求的映射关系表。  
_配合 Closure 的路由_
```php
$app = new \Layton\App();

$app->get('/app', function() {
    echo 'Hello World';
});

$app->start();
```
http://localhost/app   
_控制器路由_
```php
$app = new \Layton\App();

class Controller
{
    public function test()
    {
        echo 'Hello World';
    }
}

$app->get('/app', 'Controller>test');

$app->start();
```
http://localhost/app   

### 路由生成器 (Route Factory)
路由生成器会生成一个装饰器，用来产生路由字段，生成器可以接收一个数组用来匹配多个 Http Method。  
路由装饰器接收一个闭包或控制器、方法两个参数。  
_配合 Closure 的路由生成器_
```php
$app = new \Layton\App();

$app->route('/app', ['GET', 'POST'])
(function() {
    echo 'Hello World';
});

$app->start();
```
http://localhost/app   

_控制器路由_
```php
$app = new \Layton\App();

$app->route('/app', 'GET')('Controller', 'test');

$app->start();
```
http://localhost/app   

### 路由组(Route Group)
路由组帮助开发者管理相同前缀的路由字段，并且可以为多个路由字段绑定统一的中间件。  
两种方式编写路由组：
```php
$app = new \Layton\App();

$app->group('/app', function($route) {
    $route->get('/hello', function() {
        echo 'Hello World';
    });
});

$app->start();
```
http://localhost/app/hello   

### 嵌套路由组
```php
$app = new \Layton\App();

$app->group('/app', function($route) {
    $route->group('/hello', function($route) {
        $route->get('/world', function() {
            echo 'Hello World';
        });
    });
});

$app->start();
```
http://localhost/app/hello/world

### 设置和获取 URL 参数
在 URL 中通过 <参数名称> 格式设置一个 URL 参数，之后可以通过 Request::getAttribute 方法取出对应的参数，关于 Request 对象有专门的章节介绍。   
```php
$app->get('/app/<name>', function(Request $request, Response $response) {
    $name = $request->getAttribute('name');
    return $response->html($name);
});
```
http://localhost/app/hello
```
hello
```

## 控制器 (Controller)

### 什么是控制器？
控制器是处理业务逻辑的区域，它负责返回生成业务数据并对请求作出应答。  
在 Layton 中，装饰器是控制器的扩展，也算作控制器的一部分。  
控制器必须为可调用对象，支持依赖注入。

### 在控制器中生成并返回应答消息
```php
$app = new \Layton\App();

$app->get('/app/<id>/<name>', function(Request $request, Response $response) {
    $id = $request->getAttribute('id');
    $name = $request->getAttribute('name');
    return $response->json([
        'id' => $id,
        'name' => $name
    ]);
});
```
http://localhost/app/10/layton
> {"id":"12","name":"layton"}

### 在控制器中使用容器
容器(Container)默认以属性的方式注入到控制器中 (装饰器并不支持)，你可以通过 $this->container 的方式得到容器对象。
```php
$app = new \Layton\App();

$app->container->text = 'test';

$app->get('/app', function(Response $response) {
    $text = $this->container->text;
    return $response->html($text);
});
```
http://localhost/app
> test

### 类控制器
我们可以在路由中注册类控制器
```php
class Controller
{
    public function test()
    {
        echo 'Hello World';
    }
}

$app = new \Layton\App();

$app->get('/app', 'Controller>test');
```
http://localhost/app
> Hello World
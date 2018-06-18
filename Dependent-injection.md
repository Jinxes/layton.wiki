## 依赖注入 (Dependent injection)

### 什么是依赖注入？
依赖注入是一种流行的设计模式，通过指定参数类型 将对象实例注入到方法或函数内，极大的降低代码的耦合性  
Layton 将依赖注入与容器结合，使得被注入的对象在整个声明周期保持唯一性，所以，我们可以利用依赖注入的对象保存状态，传递数据  
如 Request 对象的 withAttribute 方法，就是利用了这一特性。

### 如何使用依赖注入？
在控制器方法或函数的参数中声明对象类型，路由参数在注入参数之后，并且，除被注入参数之外的其他参数不可显式声明类型。
```php
use Layton\Library\Http\Response;

// 注入 Response 实例到 $response
$app->get('/user/:num', function (Response $response, $id) {
    return $response->html('Hello World');
});
```
在中间件中，被注入参数在 $next 参数之前
```php
use Layton\Library\Http\Request;

class TestMiddleware extends BaseMiddleware
{
    // /test/:num
    public function handle(Request $request, $next, $id)
    {
        $next();
    }
}
```

### 如何编写可注入类？
可注入类有如下特点：
1. 可注入类的构造方法也是可注入的
2. 可注入类的构造方法不支持传递除被注入对象以外的任何参数
3. 可注入类在整个生命周期是以单例模式存在的，所以，需要反复初始化的类不适合作为可注入类

一个可注入类的例子：
```php
use Layton\Library\Http\Response;

class Test
{
    public function __construct(Response $response)
    {
        $this->response = $response;
    }
}
```
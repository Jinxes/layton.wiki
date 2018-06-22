## 中间件 (Middleware)

### 什么是中间件？
中间件是请求转发至控制器或闭包函数前调用的组件。

### 中间件的职责
1. 处理多个控制器之间重复的业务逻辑
2. 向后续的中间件或控制器传递数据
3. 过滤不符合要求的请求，终止流程 并返回应答消息

### 中间件的原理？
路由组件会将请求转发至中间件的 handle 方法，handle方法默认接收一个 $next 参数，以及路由匹配的参数（$next 参数放在参数列表的最后）  
App 会将 Container 注入到中间件的 $container 属性中  
调用 $next() 函数，将请求转发至下一个中间件或控制器  
如果没有调用 $next() 函数则流程终止，这时，中间件可以返回一个 Response 作为请求的应答  
中间件可以通过 Container 和依赖注入特性向后传递数据。

### 如何绑定中间件？
在路由字段上使用 middleWare 方法绑定一个或多个参数
```php
$app->get('/app'， 'Controller>test')->middleWare(MiddleWare1::class, MiddleWare2::class, ...)
```

### 通过中间件传递参数：
```php
use Layton\Library\Http\Request;
use Layton\Library\Http\Response;

class TestMiddleware extends BaseMiddleware
{
    public function handle(Request $request, $next)
    {
        $request->withAttribute('pass', 'TestMiddleware');
        $next();
    }
}

$app->get('/app', function (Request $request, Response $response) {
    $pass = $request->getAttribute('pass');
    return $response->html($pass);
})->middleWare(TestMiddleware::class);

```
http://localhost/app
```
TestMiddleware
```

### 通过中间件终止请求：
不调用 $next 函数时标识流程终止，这时，可以选择返回一个 Response 对象作为应答
```php
use Layton\Library\Http\Response;

class TestMiddleware extends BaseMiddleware
{
    public function handle(Response $response, $next)
    {
        return $response->html('验证不通过');
    }
}

$app->get('/app', function (Response $response) {
    return $response->html('验证通过');
})->middleWare(TestMiddleware::class);

```
http://localhost/app
```
验证不通过
```

### 中间件的顺序
执行顺序从整体来看是 由外向内，在单个 middleWare 方法中是从左到右
```php
$app->group('/app', function($route) {

    $route->get('/user', TestController::class . '>test')->middleWare(<3>, <4>);

})->middleWare(<1>, <2>);
```

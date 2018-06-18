## 中间件 (Middleware)

### 什么是中间件？
中间件是请求转发至控制器或闭包函数前调用的组件。

### 中间件的职责
1. 处理多个控制器之间重复的业务逻辑
2. 向后续的中间件或控制器传递数据
3. 过滤不符合要求的请求，终止流程 并返回应答消息

### 中间件的原理？
路由组件会将请求转发至中间件的 handle 方法，handle方法默认接收一个 $next 参数，以及路由匹配的参数（$next 参数在匹配参数前）  
App 会将 Container 注入到中间件的 $container 属性中  
调用 $next() 函数，将请求转发至下一个中间件或控制器  
如果没有调用 $next() 函数则流程终止，这时，中间件可以返回一个 Response 作为请求的应答  
中间件可以通过 Container 和依赖注入特性向后传递数据。

### 如何使用中间件？
_通过中间件传递参数：_
```php
use Layton\Library\Http\Request;
use Layton\Library\Http\Response;

class TestMiddleware extends BaseMiddleware
{
    public function handle(Request $request, $next, $id)
    {
        $request->withAttribute('pass', 'TestMiddleware');
        $next();
    }
}

$app->get('/test/:num', function (Request $request, Response $response, $id) {
    $pass = $request->getAttribute('pass');
    return $response->html($pass);
})->middleWare(TestMiddleware::class);

```

_通过中间件终止请求：_
```php
use Layton\Library\Http\Response;

class TestMiddleware extends BaseMiddleware
{
    public function handle(Response $response, $next, $id)
    {
        return $response->html('验证不通过');
    }
}

// 输出 ‘验证不通过’
$app->get('/test/:num', function (Response $response, $id) {
    return $response->html('验证通过');
})->middleWare(TestMiddleware::class);

```

### 中间件的顺序
执行顺序从整体来看是 由外向内，在单个 middleWare 方法中是从左到右
```php
$app->group('/api', function($route) {

    $route->get('/user/:num', TestController::class . '>test')->middleWare(<3>, <4>);

})->middleWare(<1>, <2>);
```

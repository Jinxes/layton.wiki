## 使用单例对象 (Singletons)

### 当我们想使用单例模式时，应该怎样做？
Layton 推荐使用嵌入在 App 中的容器来创建和维护单例对象

### 如何使用容器管理对象？
有三种方式可以将一个对象注册进容器中：
1. 使用[依赖注入](https://github.com/Jinxes/layton/wiki/Dependent-injection)。所有依赖注入的对象都由容器维护。
2. 使用 dependentService，dependentService 服务可以帮助开发者轻松的创建单例，并且可选择的注入参数，或直接获取实例：
```php
use Layton\Library\Http\Response;

class TestService
{
    public function test(Response $response, $text)
    {
        return $response->text($text);
    }
}

// 创建单例服务
$testServiceDependent = $container->dependentService->newClass(TestService::class);
// 获取 TestService 实例
$testService = $testServiceDependent->instance();
// 调用 test 方法，并注入参数，实现控制反转
$result = $testServiceDependent->injection('test', ['this is a test']);
```
   依赖注入和 dependentService 注册的对象，在容器中的索引值均为类的完整命名空间  
3. 显式载入容器
当我们需要注册一个不符合`可注入类`的对象时，需要显式的将实例载入容器  
```php
// 使用闭包注册，采用懒加载原则，在第一次调用时初始化实例
// 大部分情况下，我们应当使用此方法注册
$container->testService1 = function($c) {
    return new TestService1($c);
};
// 使用直接赋值的方式，将即时加载
$container->testService2 = new TestService2($container);
```

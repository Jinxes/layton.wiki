## 容器 (Container)

### 什么是容器？
容器是维护全局单例对象的优秀解决方案，托管在容器中的实例在单个请求生命周期中是唯一的  
它避免了对像的反复初始化，并且对于开发者而言，不需要自己维护对象的唯一性，减少代码量，提高代码的可维护性

### 如何使用容器？
添加容器对象有两种方式：
1. 直接赋值
```php
$app->container->test = 'test';
```
2. 注册闭包
```php
$this->container->testService = function($container) {
    return new TestService($container);
};
```
_当使用闭包时，只有在第一次取出 testService 时，对象才会初始化_

### 如何调用容器
容器对象会直接注入到控制器中的 $container 属性中
```php
class TestController
{
    // 输出 test
    public function test()
    {
        echo $this->container->test;
    }
}
```
当使用路由闭包时，使用 use 将 $app 注入到函数中即可取到 container
```php
$app->get('/test', function () use ($app) {
    echo $app->container->test;
});
```

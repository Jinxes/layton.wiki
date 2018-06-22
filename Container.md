## 容器 (Container)

### 什么是容器？
容器是维护全局单例对象的优秀解决方案，托管在容器中的实例在单个请求生命周期中是唯一的  
它避免了对像的反复初始化，并且对于开发者而言，不需要自己维护对象的唯一性，减少代码量，提高代码的可维护性

### 如何使用容器？
添加容器对象有两种方式：
1. 直接赋值
```php
$app->container->test = 'TEST';
```
2. 注册闭包
```php
$this->container->testService = function($container) {
    return new TestService($container);
};
```
_当使用闭包时，只有在第一次取出 testService 时，对象才会初始化_

### 如何调用容器
容器对象会直接注入到控制器中的 $container 属性中，您可以在类和闭包函数中以相同的方式获取 Container
```php
class TestController
{
    public function test()
    {
        echo $this->container->test;
    }
}
```
在闭包中使用 Container
```php
$app->get('/app', function() {
    echo $this->container->test;
});
```
http://localhost/app
```
TEST
```

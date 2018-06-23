# Layton Web Framework.

## Layton 是什么？
Layton 是一个基于 PHP 语言的网络框架  
Layton 提倡用最简单直接的方式进行开发，从零开始构建自己的应用程序  
Layton 提供一个极度自由的松耦合架构，最大限度的迎合使用者的思维方式和编程习惯。   

### Layton 提供了什么？
* 一套标准的 PSR-7 http 通信组件
* 一个高度自由的 URL 路由
* 一个 PSR-11 标准容器(PSR Container)
* 一个高效的依赖注入驱动
* 一个直观且易于维护的包装器接口

### 如何安装？
```php
composer require layton/layton dev-master
```

### 第一个应用程序
1. _极简风格_
```php
# index.php
require 'vendor/autoload.php';
use Layton\Library\Http\Response;

$app = new \Layton\App();

$app->get('/', function (Response $response) {
    return $response->html('Hello World!');
});


$app->start();

```
2. _装饰器风格_
```php
# index.php
require 'vendor/autoload.php';
use Layton\Library\Http\Response;

$app = new \Layton\App();

$app->route('/', ['GET'])
(function(Response $response) {
    return $response->html('Hello World!');
});

$app->start();
```
http://localhost

### 快速浏览
1. [App](https://github.com/Jinxes/layton/wiki/App)
2. [Container](https://github.com/Jinxes/layton/wiki/Container)
3. [Dependent injection](https://github.com/Jinxes/layton/wiki/Dependent-injection)
4. [Route](https://github.com/Jinxes/layton/wiki/Route)
5. [Config](https://github.com/Jinxes/layton/wiki/Config)
6. [Controller](https://github.com/Jinxes/layton/wiki/Controller)
7. [Decorator](https://github.com/Jinxes/layton/wiki/Decorator)
8. [Middleware](https://github.com/Jinxes/layton/wiki/Middleware)
9. [Singletons](https://github.com/Jinxes/layton/wiki/Singletons)
10. [Command line](https://github.com/Jinxes/layton/wiki/Command-line)
11. [There's more than one way to skin a cat](https://github.com/Jinxes/layton/wiki/There's-more-than-one-way-to-skin-a-cat)
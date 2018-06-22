# Layton Web Framework.

## Layton 是什么？
Layton 是一个基于 PHP 语言的网络框架  
Layton 提倡用最简单直接的方式进行开发，从零开始构建自己的应用程序  
Layton 提供一个极度自由的松耦合架构，最大限度的迎合使用者的思维方式和编程习惯。   
Layton 拥护 “There's More Than One Way To Do It” 的思想，选用最酷的解决方案完成任务

## Layton 提供了什么？
* 一套标准的 PSR-7 http 通信组件
* 一个高度自由的 URL 路由
* 一个 PSR-11 标准容器(PSR Container)
* 一个高效的依赖注入驱动
* 一个直观且易于维护的包装器接口

## 如何安装？
```php
composer require layton/layton dev-master
```

## 第一个应用程序
1. _极简风格_
```php
# index.php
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
use Layton\Library\Http\Response;

$app = new \Layton\App();

$app->route('/', ['GET'])
(function(Response $response) {
    return $response->html('Hello World!');
});

$app->start();
```
http://localhost

## App 是什么 ？
App 是 Layton 网络框架的数据构建者。

## App 的职责
App 负责连接组件、配置和路由之间的数据交换，并可选择的提供一个 Accept 数据，您应当在 App 中实现所有的业务逻辑。

## 如何创建一个应用？
```php
$app = new \Layton\App();
```

## Accept 是什么 ？
Accept 是 Layton 的应答器。

## Accept 的职责
Accept 负责在适当的时机取出 App 提供的数据，并负责将数据发送给请求者。

## 如何使用 Accept？
```php
(new \Layton\Accept($app))->send();
```

## App 与 Accept 组成一个完整的生命周期
_完整代码：_
```php
$app = new \Layton\App();

(new \Layton\Accept($app))->send();
```

## 应用程序 (App)
### App 是什么 ？
App 是 Layton 网络框架的数据构建者。  
App 负责连接组件、配置和路由之间的数据交换，生成 accept 数据，并负责将数据发送给请求者。您应当在 App 中实现所有的业务逻辑。

### 如何创建一个应用？
```php
$app = new \Layton\App();
```

### 一个完整的生命周期
_完整代码：_
```php
$app = new \Layton\App();

$app->start();
```

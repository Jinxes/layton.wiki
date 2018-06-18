## 配置 (Config)

### 如何添加配置选项？
App 的构造方法接收一个数组作为用户层配置项。
```php
$config = ['test' => true];
$app = new App($config);
```

### 如何读取配置项？
配置项从容器中的 config 读取，并且默认转换为 Layton\Library\Standard\ArrayBucket 类型
```php
$test = $container->config->get('test')
```

### 通过容器修改和添加配置
```php
$container->config->set('test', false);
```

### 删除一个配置项
```php
$container->config->remove('test');
```

容器的 config 项是可选的，在容器中添加 config 项是一种约定俗成的做法，但它只是一个普通的容器字段而已。
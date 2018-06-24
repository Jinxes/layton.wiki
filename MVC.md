## MVC 架构

### 目录结构
```
index.php
    src/
        Shop/
        Http/
            Controller/
            Moddel/
            View/
            Middleware/
        assets/
            images/
            stylesheets/
            javascripts/
        dependents.php
    config/
        routers.php
        config.php
    tests/
composer.json
```

### 设置 composer.json
```json
{
    "require": {
        "layton/layton": "dev-master"
    },
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    },
    "scripts": {
        "start": "php -S localhost:8000"
    },
    "config": {
        "process-timeout": 0
    }
}
```
### 安装组件
> composer install

### 入口文件
* index.php
```php
require 'vendor/autoload.php';

$app = new \Layton\App();

```
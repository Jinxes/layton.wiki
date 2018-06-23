## 命令行(Command line)

### 如何调用命令行脚本？
Layton\Console\Command 专为创建和调用 php 命令行提供支持，为了避免冲突，Layton 建议将命令行脚本与 CGI 脚本隔离。

### 在新文件(console.php)中初始化命令行入口
```php
# console.php
require('vendor/autoload.php');

$command = new \Layton\Console\Command();
```

### 注册一个命令行脚本
registor 方法的第一个参数是 CLI 命令，第二个参数接收一个回调或 "Controller>method" 格式的字符串，与 App 路由相似，命令行的回调函数同样支持依赖注入。  
```php
$command->registor('say', function($name) {
    echo $name;
});
```
```php
> php ./console.php say hello
```
> hello
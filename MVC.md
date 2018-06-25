## MVC 架构
我们用书店应用为例，从头构建一个传统 MVC 架构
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
```php
# /index.php
require __DIR__ . '/vendor/autoload.php';

$app = new \Layton\App();

require __DIR__ . '/config/router.php';

$app->start();

```

### 定义路由
```php
# /config/router.php
use App\Store\Http\Controller\BookController;

/** @var \Layton\App $app */
$app->get('/', BookController::class . '>index');
```

### 创建 Controller
```php
# /src/Shop/Http/Controller/BookController.php
<?php
namespace App\Store\Http\Controller;

use Layton\Library\Http\Response;
use Layton\Library\Http\Request;
use App\Store\Http\Model\Books;

class BookController
{
    const TEMPB_ASE = ROOT_DIR . '/src/Store/Http/View';

    public function index(Request $request, Response $response)
    {
        $model = new Books();
        $books = $model->all();
        return $response->template(static::TEMPB_ASE . '/book', [
            'books' => $books
        ]);
    }
}
```

### 渲染 View
```php
<!-- /src/Store/Http/View/book.php -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Book Store</title>
    <style>
    .book-table td, .book-table th {
        border-right: 1px dashed #333;
        padding: 0 2rem 0 2rem;
    }
    </style>
</head>
<body>
    <table class="book-table">
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Author</th>
        </tr>
        <?php foreach ($books as $book): ?>
        <tr>
            <td><?= $book['id'] ?></td>
            <td><?= $book['name'] ?></td>
            <td><?= $book['author'] ?></td>
        </tr>
        <?php endforeach; ?>
    </table>
</body>
</html>
```
http://localhost   
![view](https://user-images.githubusercontent.com/37512869/41859931-e7bf470c-78cf-11e8-9020-b3b0c3731ab7.png)
好麻烦...你们自己研究吧...
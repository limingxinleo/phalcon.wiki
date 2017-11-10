## Phalcon 路由

### 路由分组
- 在app/config/routes文件夹下新建路由文件 group.php
~~~php
<?php
use Phalcon\Mvc\Router\Group as RouterGroup;

// Create a group with a common module and controller
$blog = new RouterGroup();

// All the routes start with /blog
$blog->setPrefix('/test');

// Add a route to the group
$blog->add('/index', 'App\\Controllers\\Index::index');

$router->mount($blog);
~~~
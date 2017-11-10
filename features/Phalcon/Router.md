## Phalcon 路由

### 路由分组 默认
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

### 路由分组 新
1. 修改路由服务，使用Xin\Phalcon\Router\Mvc\Router
~~~php
<?php
namespace App\Core\Services\Mvc;

use App\Core\Services\ServiceProviderInterface;
use Phalcon\Config;
use Phalcon\DI\FactoryDefault;
use Phalcon\Mvc\Router as MvcRouter;
use Xin\Phalcon\Router\Mvc\Router as XMvcRouter;

class Router implements ServiceProviderInterface
{
    public function register(FactoryDefault $di, Config $config)
    {
        $di->setShared('router', function () use ($config) {
            // $router = new MvcRouter(false);
            $router = new XMvcRouter(false);
            $dir = $config->application->configDir . 'routes';
            foreach (glob($dir . '/*.php') as $item) {
                include_once $item;
            }
            return $router;
        });
    }

}
~~~

2. 在app/config/routes文件夹下新建路由文件 group.php
~~~php
<?php
use Phalcon\Mvc\Router\Group as RouterGroup;
$router->group(function(){
    
    // Create a group with a common module and controller
    $blog = new RouterGroup();
    
    // All the routes start with /blog
    $blog->setPrefix('/test');
    
    // Add a route to the group
    $blog->add('/index', 'App\\Controllers\\Index::index');
    
    return $blog;
});
~~~
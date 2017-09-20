## Swoole Server

### 编写脚本
~~~php
<?php

namespace App\Tasks\Test;

use App\Tasks\System\Socket;
use swoole_server;
use Swoole\Client;
use swoole_client;

class TestTask extends Socket
{
    protected function events()
    {
        return [
            'receive' => [$this, 'receive'],
        ];
    }

    public function receive(swoole_server $server, $fd, $reactor_id, $data)
    {
        echo $data . PHP_EOL;
        $server->send($fd, 'SERVER RECEIVED:' . $data);
    }

    public function tcpAction()
    {
        $client = new Client(SWOOLE_TCP, SWOOLE_SOCK_ASYNC);

        $client->on('receive', function (swoole_client $client, $data) {
            echo $data . PHP_EOL;
            $client->close();
        });
        $client->on('connect', function (swoole_client $client) {
            echo 'connect' . PHP_EOL;
            $client->send('hello world');
        });
        $client->on('error', function (swoole_client $client) {
            echo 'error' . PHP_EOL;
        });
        $client->on('close', function (swoole_client $client) {
            echo 'close' . PHP_EOL;
        });


        $client->connect('127.0.0.1', $this->port);
    }

}
~~~

### 测试
~~~
# 启动server
php run test:test

# 测试
php run test:test@tcp
~~~
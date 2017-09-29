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

### 使用Systemd管理
1. 新建socket.service
~~~
[Unit]
Description=Socket Server
After=network.target
After=syslog.target

[Service]
Type=forking
PIDFile=/opt/www/phalcon/socket.pid
ExecStart=/usr/local/bin/php /opt/www/phalcon/run server
ExecStop=/bin/kill $MAINPID
ExecReload=/bin/kill -USR1 $MAINPID
Restart=always

[Install]
WantedBy=multi-user.target graphical.target
~~~

2. 移动socket.service 到 /etc/systemd/system

3. 开机启动
~~~
systemctl enable socket.service
~~~

> 就会在/etc/systemd/system/multi-user.target.wants/目录下新建一个/usr/lib/systemd/system/socket.service 文件的链接。
## 安装方法
### 编译phalcon安装扩展
~~~
git clone --depth=1 git://github.com/phalcon/cphalcon.git
cd cphalcon/build
sudo ./install

vim etc/php.ini 
extension=phalcon.so
~~~

### Linux下Yum安装扩展
~~~
yum --enablerepo=remi install php70-php-phalcon3
~~~

### Mac下Homebrew安装扩展
~~~
brew install php70-phalcon
~~~

### 安装项目
* 利用composer安装
~~~
composer create-project limingxinleo/phalcon-project demo
~~~

* git clone 安装
~~~
git clone https://github.com/limingxinleo/simple-subcontrollers.phalcon.git
cd simple-subcontrollers.phalcon
composer install
mkdir .phalcon
cp .env.example .env
php run
~~~
## 目录结构
~~~
www  WEB部署目录（或者子目录）
├─app                   项目文件
│ ├─biz                 业务层
│ ├─common              公共模块
│ ├─config              配置文件
│ │ ├─routes            路由文件
│ │ ├─app.php           项目配置文件
│ │ ├─config.ini        phalcon-devtools用的配置文件
│ │ ├─config.php        系统配置文件
│ │ └─loader.php        自动加载文件
│ ├─controllers         控制器目录
│ ├─core                核心开发目录
│ ├─jobs                通用消息脚本目录
│ ├─models              模型目录
│ ├─tasks               任务目录
│ ├─utils               工具类库
│ └─views               视图目录
├─public                资源目录
│ ├─app                 项目资源目录
│ ├─lib                 第三方资源目录
│ ├─.htaccess           apache重写文件
│ └─index.php           入口文件
├─storage               项目写入仓库
│ ├─cache               项目缓存目录
│ │ ├─data              数据缓存目录
│ │ └─view              视图缓存目录
│ ├─log                 日志目录
│ ├─meta                模型元数据目录
│ └─migrations          数据库迁移目录
├─tests                 单元测试目录
├─vendor                第三方类库目录（Composer依赖库）
├─.env                  env支持配置文件
├─composer.json         composer定义文件
├─README.md             README文件
├─LICENSE               授权说明文件
└─run                   命令行入口文件
~~~
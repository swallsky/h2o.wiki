composer install
========================================
**H2O composer install** -- composer安装方法介绍

**cli install**
- 系统版本号，可根据具体的业务设置版本号，并不一定要跟具体业务版本号一致，该版本在系统升级和更新的时候非常重，必须填写，在migrate时，都是系统版本号来划分全量或者增量更新数据库信息
```
例如：'version' => '0.0.9', //系统版本号
```

**basePath**
- 程序存放的主目录，存放controller、model、view等程序位置
```
例如：'basePath' => dirname(__DIR__).DS.'unit' //主程序目录
```

**runenv**
- 环境设置，共可以设置三种环境，分别为[prod:生产环境、dev:开发环境、test:测试环境]
```
例如：'runner' => 'prod'
```

**boot**
- 引导程序前置模块，在所有应用程序之前执行，可以设计成用来记录日志信息等功能
```
例如：'boot' => '\app\unit\controllers\test.boot' //应用启动之前执行的
```

**db**
- 数据库信息设置,支持多库操作，默认为db库，数据库暂只支持utf8编码
```
例如：
'db' =>	[
    'db'  => [//默认库
        'host'      =>  'localhost', //主机地址
        'username'  =>	'dbuser', //用户名
        'password'  =>	'123', //密码
        'dbname'    =>	'detest' //数据库名
     ],
    'test'  => [//其他库操作
        'host'      =>  'localhost', //主机地址
        'username'  =>	'test', //用户名
        'password'  =>	'123', //密码
        'dbname'    =>	'test' //数据库名
     ],
 ] //数据库配置信息
```

**debug**
- Debug性能时，查看程序执行情况 例如运行时间、消耗内存等，该信息不会直接输出到页面上，Web应用可以在runtime/web/debugger可以查看到，Cli命令下查看runtime/console/debugger，参数为布尔类型，只支持true、false
```
例如：'debug' => true
```

**defaultLayout**
- Web应用专属，默认布局模块设置，主要用于相应布局相同的模块间，作为基础模块设置
```
例如：'defaultLayout' => 'layout.index' //默认布局
```

**request**
- Web应用专属，路由规则设置，可转义URL，优化URL等功能应用，三种模式，默认模式、URL局部优化模式、URL模块化模式
```
默认模式，省略参数设置，直接访问模块和方法，例如layout.index规则，属于最常用的模式
```
```
URL局部优化模式
例：./test.hello?id=12&t=1&sky=123 转换为 ./test/12/1/123
'request' => [
    'route'    =>  [
        'test'  =>  ['test.hello','id','t','sky']
    ]
]
```
```
URL模块化模式
例：
'request' => '\app\unit\controllers\request.rule'
```
应用程序初始化
========================================
**H2O app init** -- 应用程序初始化，即入口程序编写

**web application**
- Web应用程序初始化，Web入口程序编写实例
```
例如：
file：/web/index.php
<?php
$rootpath = dirname(dirname(__DIR__));
require($rootpath . '/vendor/ybluesky/h2o/h2o.php');
(new H2O\web\Application(include($rootpath.'/configs/crm.php')))->run();
?>
```

**command line application**
- 应用程序初始化，Web入口程序编写实例
```
例如(linux)：
file：/command
#!/usr/bin/env php
<?php
require(__DIR__ . '/vendor/ybluesky/h2o/h2o.php');
(new H2O\console\Application(include(__DIR__.'/configs/cmd.php')))->run();
?>
```
```
例如(windows)：
file：/command
#!/usr/bin/env php
<?php
require(__DIR__ . '/vendor/ybluesky/h2o/h2o.php');
(new H2O\console\Application(include(__DIR__.'/configs/cmd.php')))->run();
?>
file：/command.bat
@echo off
@setlocal
set H2O_PATH=%~dp0
if "%PHP_COMMAND%" == "" set PHP_COMMAND=php.exe
"%PHP_COMMAND%" "%H2O_PATH%command" %*
@endlocal
```

**configs code**
- 应用初始化时的配置参数
```
file:/configs/crm.php
<?php
/**
 * 系统公共配置信息
 */
return [
    'version'    =>   '0.0.9', //系统版本号
    'runner'     =>   'dev', //prod:生产环境，dev:开发环境，test:测试环境 默认情况下为prod
    'basePath'   =>   dirname(__DIR__).DS.'mdls'.DS.'arm', //程序主目录
    'defaultLayout' => 'layout.index',//默认布局
    'debug'      =>   true, //查看程序执行情况 例如运行时间、消耗内存等
    'db'         =>   [
            'db'   =>  [ //默认库
                 'host'	        =>	'localhost',
                 'username'	=>	'root',
                 'password'	=>	'123',
                 'dbname'	=>	'detest'
            ],
            'log'  =>  [ //Log数据库 也是默认库
                 'host'		=>	'localhost',
                 'username'	=>	'root',
                 'password'	=>	'123',
                 'dbname'	=>	'log'
            ]
    ] //数据库配置信息
];
```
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
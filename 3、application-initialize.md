应用程序初始化
========================================
**H2O app init** -- 应用程序初始化，即入口程序编写

**web application**
- Web应用程序初始化，Web入口程序编写实例
```
例如：
目录为：web/index.php
编序编码：
<?php
$rootpath = dirname(dirname(__DIR__));
require($rootpath . '/vendor/ybluesky/h2o/h2o.php');
(new H2O\web\Application(include($rootpath.'/configs/crm.php')))->run();
?>
```
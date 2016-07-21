composer install
========================================
**H2O composer install** -- composer安装方法介绍

**cli install**
- 通过命令行直接安装H2O包
```
composer require "ybluesky/h2o=0.6.*"
```

**composer.json**
- 通过composer.json安装
```
file:composer.json
{
    "name": "ybtsoft/testpro",
    "minimum-stability": "stable",
    "require": {
    	"php": ">=5.4.0",
    	"ybluesky/h2o": "0.6.*"
    },
    "autoload": {
    	"psr-4": {"app\\":"mdls"}
    }
}
在命令行下执行：composer install

```

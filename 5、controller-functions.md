控制器常用函数介绍
========================================
**H2O controller functions** -- 介绍控制器的常用函数

**simple web application**
- Web应用控制器简单应用,默认首页实例
```
例如：
file：/mdls/crm/controllers/site.php
<?php
namespace app\crm\controllers;
use H2O\web\Controller;
class Site extends Controller
{
    /**
     * 构造函数
     */
    public function __construct()
    {
        parent::__construct();
        $this->clearLayout(); // 清空布局
    }
    /**
     * 默认首页
     */
    public function actIndex()
    {
        return $this->render('index');
    }
}
?>
```

**simple command line application**
- 命令行控制器实例
```
例如：
file：/command/controllers/Hello.php
<?php
namespace app\command\controllers;
use H2O\console\Controller,H2O\helpers\Stdout;
class Hello extends Controller
{
	/**
	 * 命令行使用方法
	 */
	public function actHelp()
	{
		Stdout::title('Welcome to First example!');
		return Stdout::get();
	}
	/**
	 * 默认首页
	 * @return string
	 */
	public function actIndex()
	{
		return 'Hello world';
	}
}
?>
```

展示层简单实例
========================================
**H2O view** -- 介绍模板常用的实例

**simple layout html**
- 布局页面模板信息
```
例如：
file:mdld/views/layout/index.php
<!DOCTYPE HTML>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
</head>
<body>
<div>
	<p>第一行</p>
</div>
<?php $this->getContent(); ?>
</body>
</html>
```

**simple common html**
- 常用普通模板
```
例如：
controller file:mdld/controllers/site.php
...
  $this->assign('data',['t'=>'hello world']);
  return $this->render('index',['sp'=>'simple data']);
...
file:mdld/views/site/index.php
<!DOCTYPE HTML>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
</head>
<body>
<div>
	<p>第一行</p>
</div>
<?php echo $data['t']; ?>
<?php echo $sp; ?>
</body>
</html>
```

**include children modules**
- 模板包含常用模块实例
```
例如：
file:mdld/views/site/index.php
<!DOCTYPE HTML>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
</head>
<body>
<div>
	<p>包含模板信息</p>
</div>
<?php $this->loadModule('test.inc'); ?>
</body>
</html>
```
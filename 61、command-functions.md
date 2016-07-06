数据库操作常用函数
========================================
**H2O SQL command functions** -- 基于PDO的SQL命令行常用函数

**setSql**
- 设置SQL语句
```
例如：
$this->setSql('SELECT * FROM test');
```

**getSql**
- 获取当前操作SQL语句
```
例如：
$sql = $this->getSql();
echo $sql;
```

**insert**
- 写入数据到数据库
```
例如1：单条插入
$this->insert('sys_menu',['sm_id'=>1,'sm_title=>'test','sm_pid'=>0])->execute();
例如2：多条信息插入
$this->insert('sys_menu',
  [
     [1,'first menu',0],
     [2,'second menu',1]
  ],
  ['sm_id','sm_title,'sm_pid']
)->execute();
```

**update**
- 更改数据到数据库
```
例如：
$this->update('sys_menu',['sm_id'=>1,'sm_title=>'test','sm_pid'=>0],'id=1')->execute();
```


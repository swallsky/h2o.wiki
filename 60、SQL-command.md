数据库操作简单实例
========================================
**H2O SQL command** -- 基于PDO的SQL命令行操作简单实例

**simple command**
- command实例
```
例如：
file：/mdls/crm/models/Test.php
namespace  app\crm\models;
use H2O\db\Command;
class Test extends Command
{
    /**
     * 初始化
     */
    function __construct()
    {
        parent::__construct('db');
    }
    /**
     * 单行读取
     */
    public function getRow($id)
    {
        return $this->setSql('SELECT * FROM test WHERE id=?')->bindValues([$id])->fetch();
    }
    /**
     * 读取多行
     */
    public function getData()
    {
        return $this->setSql('SELECT * FROM test')->fetchAll();
    }
}
```

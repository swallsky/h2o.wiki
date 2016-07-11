基于phpexcel的导入模块
========================================
**H2O phpexcel** -- 基于phpexcel包的常用导入方法

**import**
- excel常规导入
```
例如：
    $file = '/d/s/test.xlsx';//excel地址
    $obj = new \H2O\office\Phpexcel();
    $obj->Import($file,0);
    $error = $obj->VerHeader([
        'A' =>  '姓名',
        'B' =>  '性别',
        'C' =>  '地址',
        'D' =>  '职业',
        'E' =>  '入职日期'
    ]);
    if(!empty($error)){
        //格式错误信息提示
        print_r($error);
        exit();
    }
    $data = $obj->GetSimpleData([
        'A' =>  ['name'],
        'B' =>  ['sex'],
        'C' =>  ['address'],
        'D' =>  ['job'],
        'E' =>  ['rdate','time','Y-m-d H:i:s'] //第一个参数为字段名 第二个为字段类型默认为string
    ]);
    //处理数据
```
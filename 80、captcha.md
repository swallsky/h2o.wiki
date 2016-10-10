常用验证码使用方法
========================================
**H2O captcha** -- 基于captcha包的常用验证方法

**captcha**
- 设置验证码图像信息
```
例如：
file: /mdls/crm/controllers/captcha.php
namespace app\crm\controllers;
use H2O\web\Controller;
class Code extends Controller
{
    /**
     * 默认首页
     *
     * @return string
     */
    public function actIndex()
    {
       $captcha = new \H2O\captcha\Captcha();//初始化
       //$captcha->setValue(mt_rand(1000,9999)); //设置文本内容
       $captcha->build(150, 40);//设置图像大小
       $code = $captcha->getImage();//返回图像代码信息
       $val = $captcha->getValue();//获取验证文本信息
       setcookie('code', $val);//缓存结果
       echo $code;//输出图像
    }
}
view file:/mdls/crm/views/captcha/index.php
<img src='captcha.index' />
```
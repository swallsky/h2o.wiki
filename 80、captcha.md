常用验证码使用方法
========================================
**H2O captcha** -- 基于captcha包的常用验证方法

**set captcha**
- 设置验证码图像信息
```
例如：
$captcha = new \H2O\captcha\Captcha();//初始化
$captcha->build(150, 40);//设置图像大小
$code = $captcha->getImage();//返回图像代码信息
$val = $captcha->getValue();//获取验证文本信息
setcookie('code', $val);//缓存结果
echo $code;//输出图像
```

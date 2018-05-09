很多网站都开始有邮箱验证码验证了。
例如网站评论有人回复了，你就能立马收到邮件。
这些功能是如何实现的呢？
其实就是用php实现的，当然这样的类很多，我这里给大家分享的是phpmail

首先该文件有一个封装类和一个配置

![](https://segmentfault.com/img/bVbadx5?w=165&h=100)

很简单，然后一个表单进行发邮件。

![](https://segmentfault.com/img/bVbadyn?w=485&h=234)

![](https://segmentfault.com/img/bVbadzn?w=286&h=85)

发件人是我的163邮箱
收件人是我的QQ邮箱

当我点击发送的时候，我就会在我的163邮箱的“已发送”列表看到一篇发送的邮件

![](https://segmentfault.com/img/bVbady6?w=1138&h=344)

然后登陆QQ邮箱就可以看到收件箱有一封刚刚发过来的邮件。
如果收件箱看不到，请到垃圾箱找找......我的是在垃圾箱找到的。

![](https://segmentfault.com/img/bVbadzi?w=863&h=395)
本系统向网页端和安卓端提供接口，基于json格式，接口调用方法如下图：
![接口示例](https://raw.githubusercontent.com/wiki/d4smart/Traveller/image/%E6%8E%A5%E5%8F%A3%E7%A4%BA%E4%BE%8B.png)

除了/user/register，/user/checkValid，/user/login之外，其他接口都需要用户登陆，否则会返回错误信息：
```
{
    "code": 10,
    "msg": "请先登录"
}
```
这时需要客户端给出相应的提示并跳转到登陆页面。

如果进行了没有权限的操作，如更改别人的攻略信息、普通用户进行管理员操作等，会返回错误信息：
```
{
    "code": 4,
    "msg": "没有权限"
}
```

其他接口说明见对应模块文档。
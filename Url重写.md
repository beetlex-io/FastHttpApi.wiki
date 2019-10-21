通过Url重写可以让访问的Url更元化和友好性，组件在`1.6.9`针对Url重写进行的优化调整，以支持完善的Url重写功能。
## 配置
可以通过`HttpApiServer.UrlRewrite.Add`方法来添加Url重写规则.
``` csharp
  server.UrlRewrite.Add("/cate/{0}.html", "/index.html");
```
以上重写是把`/cate/`下面的所有html重写到`index.html`.
## 配置文件
如果不想通过写代码来完成，可以配置目录下的`rewrite.json`文件(不存在则自行添加)
```
[
  {
    "Url": "/cate/{0}.html",
    "Rewrite": "/index.html"
  }
]
```
## 详细描述
组件对Url重写的依据是`BaseUrl`基础访问路径进行匹配，匹配方式不匹分大小写。通过`{name}`来描述一个Url的可变部分，`name`是一个变量名，这个变量可以在重写Url部分使用,一个Url可以有多个变量描述.
- 示例一
``` json
        {
            "Url": "/api/customers/{count}",
            "Rewrite": "/customers/{count}"
        }
```
- 示例二
``` json
        {
            "Url": "/api/{user}/{id}",
            "Rewrite": "/api/{user}?id={id}"
        }
```
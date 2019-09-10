使用`HTML`和`CSS`来做界面的确是比较方便，即做一些很好的效果也相对比较容易，特别现有的`HTML5`技术；但如果传统的`UI`技术来做就比较麻烦和工作量大了。对于`.NET`来说通过`webBrowser`再结合`HTML`和`CSS`就非常容易制作应用界面了，但前提是需要在应用中集成`HTTP`服务。组件提供`netstandard2.0`支持,可以轻松把组件的功能集成在`WinForm`或`WPF`桌面程序中。
## 引用组件


![](https://i.imgur.com/rDldBgv.jpg)

## 构建HTTP服务代码
``` csharp
        private BeetleX.FastHttpApi.HttpApiServer mHttpApiServer;
        private void Form1_Load(object sender, EventArgs e)
        {
            mHttpApiServer = new BeetleX.FastHttpApi.HttpApiServer();
            mHttpApiServer.Register(typeof(Form1).Assembly);
            mHttpApiServer.Open();
        }
```
## 配置
```
  "HttpConfig": {
    "Host": "",
    "Port": 12345,
    "SSL": false,
    "CertificateFile": "",
    "CertificatePassword": "",
    "MaxBodyLength": 20097152,
    "OutputStackTrace": true,
    "StaticResurceType": "xml;svg;woff;woff2;jpg;jpeg;gif;png;js;html;htm;css;txt;ico;zip;rar",
    "DefaultPage": "index.html;index.htm",
    "NotLoadFolder": "\\Files;\\Images;\\Data",
    "NoGzipFiles": "xml;svg;woff;woff2;jpg;jpeg;gif;png;js;html;htm;css;txt;ico;zip;rar",
    "CacheFiles": "",
    "BufferSize": 8192,
    "WebSocketMaxRPS": 2000,
    "WriteLog": true,
    "LogToConsole": true,
    "LogLevel": "Warring"
  }
```
配置内容可以根据实际情况的需要来设置，以上配置默认配置是在端口`12345`上开启`http`和`websocket`服务；运行程序后可以通过浏览器访问`http://localhost:12345`即可访问服务.
## 添加静态资源
可以根据需求来制订相关内容


![](https://i.imgur.com/GueCOtq.jpg)

静态文件属性设置成嵌入程序或编译复制的方式进行发布，程序可以在webBrowser设置服务地址即可打开网页，效果如下：


![](https://i.imgur.com/u7H9ygJ.jpg)

## 定义Webapi
如果使用内嵌的`http`给合`html``css``vue`做桌面应用开发，那必然也需要有数据交互的接口；接下来简单地定义一个接口让`javascript`访问
``` csharp
        [Controller]
        public class WebAction
        {
            public object GetStarted(string email)
            {
                return new TextResult($"{email} {DateTime.Now}");
            }
        }
```
只需要在项目中简单地添加一个控制器即可，以上`GetStarted`访问的访问路径是`/GetStarted`通过`ajax`在页面调用的脚本
``` csharp
        function GetStarted(email) {
            $.get('/GetStarted?email=' + email, function (result) {
                alert(result);
            });
        }
```


![](http://img3.tomap.me/images/09/1559913189442_image.png)

完整示例代码
https://github.com/IKende/FastHttpApi/tree/master/samples/WinWebSample
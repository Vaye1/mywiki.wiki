# postman使用文档

## 一、简介
postman是一款功能强大的网页调试和模拟发送HTTP请求的Chrome插件，支持几乎所有类型的HTTP请求，操作简单且方便。
## 二、安装
* 方式一、直接安装postman软件
下载地址：https://www.getpostman.com/downloads/
* 方式二、Chrome浏览器下载Postman插件
打开搜索chrome的网上应用店搜索postman,添加插件到chrome。
如果打不开chrome网上应用店可以下载一个.crx拓展名的离线Chrome插件。
![](http://www.showloading.com/190726_1.jpg)
### 三、功能介绍
![](http://www.showloading.com/190726_2.png)
* 1.History:顾名思义就是发送的历史记录
* 2.Collections:在Postman中，Collection类似文件夹，可以把同一个项目的请求放在一个Collection里方便管理和分享。
* 3.黑字就是接口的名称
* 4.选择HTTP方法的地方，常用的有GET、POST。
* 5.请求URL，两层大括号表示这是一个环境变量，可以在14的位置选择当前的environment，环境变量就会被替换成该environment里variable的值。
* 6.点击可以设置URL参数的key和value
* 7.点击发送请求
* 8.点击保存请求到Collection，如果要另存为的话，可以点击右边的下箭头
* 9.设置鉴权参数，可以用OAuth之类的。
* 10.自定义HTTP Header。
* 11.设置Request body，11的下面那里显示的就是body的内容
* 12.在发起请求之前执行的脚本。
* 13.在收到response之后执行的测试，测试的结果会显示在Response里的test Result的位置
* 13_1.13下面的一排选择:
   * form-data:它会将表单的数据处理为一条消息，以标签为单元，用分隔符分开。既可以上传键值对，也可以上传文件。
   * x-www-form-urlencoded会将表单内的数据转换为键值对,如：name=leyangjun&age =28&work＝meituan。
   * raw:可上传任意格式的文本，可以上传text、json、xml、html等各种文本类型
   * binary:只可上传二进制数据，通常用来上传文件，由于没有键值，所以一次只能上传一个文件。。
* 14.设置environment variables(环境变量)和global variables(全局变量)，点击右边的眼睛可以快速查看当前的变量。
![](http://www.showloading.com/190726_3.png)
* 1.请求返回信息
* 2.返回数据的格式，Pretty可以看到格式化后的JSON，Raw就是未经处理的数据，Preview可以预览HTML页面
* 3.status请求状态 Time请求返回时间
* 5.环境变量
* 6.全局变量
### 四、脚本处理常用命令
1.Pre-request Script 
```js
pm.request.body.raw //raw里的请求参数
pm.variables.get("variable_key");  //获取一个变量（优先获取环境变量，显而易见的嘛）
pm.globals.get("variable_key");  //获取全局变量
pm.globals.set("variable_key", "variable_value");  //设置全局变量
pm.globals.unset("variable_key"); //清除全局变量
pm.environment.get("variable_key");  //获取环境变量
pm.environment.set("variable_key", "variable_value");  //设置环境变量
postman.setEnvironmentVariable("variable_key", "variable_value");  //设置环境变量（全拼的postman是老版本的，如果使用上面设置环境变量方法报了pm报错，可以使用这个方法）
pm.environment.unset("variable_key");  //清除环境变量
pm.sendRequest("https://postman-echo.com/get", function (err, response) {
    console.log(response.json());
});  //发送一个请求
```
2.Test Script 
```js
pm.response
//获取当前请求返回的状态码如200,404,500等
pm.response.code
//当前请求成功返回OK
pm.response.reason()
//以数组的形式返回当前请求成功后的response的headers
pm.response.headers:
//获取执行此次请求的时间单位为ms
pm.response.responseTime
//以文本的方式获取响应里面的body的内容
pm.response.text()
//将body里面的内容解析为一个json对象
pm.response.json():Function → Object
```

```js
pm.cookies
//检查请求的url站点是否存在cookie
pm.cookies.has(cookieName:String):Function → Boolean
//获取存在的cookie的值
pm.cookies.get(cookieName:String):Function → String
//将请求的url站点中获取到的所有存在的cookie输出到一个对象中去
pm.cookies.toObject:Function → Object
//测试方法，第二个方法中填写测试内容
pm.test(testName:String, specFunction:Function)
```
PS.有些方法是不分预处理脚本和测试脚本的，我之所以分开是因为我觉得有些方法更适合预处理脚本，有些更适合测试脚本
### 五、脚本处理例子
![](http://www.showloading.com/190726_4.png)
![](http://www.showloading.com/190726_5.png)
![](http://www.showloading.com/190726_6.png)
#### 一、什么是cookie
+ cookie是由服务器端生成，发送给User-Agent（一般是浏览器），（服务器告诉浏览器设置一下cookie），浏览器会将cookie以key/value保存到某个目录下的文本文件内，下次请求同一网站时就发送该cookie给服务器（前提是浏览器设置为启用cookie）
+ cookie就是一个小型文件（浏览器对cookie的内存大小是有限制的————用来记录一些信息）
#### 二、保留用户信息的几种方式：
+ 1、标记了用户身份的http请求首部（不安全）
```
form: email（用户邮箱）
user-agent: 浏览器（用户使用的浏览器）
referer: 跳转链接
```
+ 2、ip地址（描述的是一台机器）（不稳定）
    - 用户每次登陆时服务器会给一个特定的动态ip，ip是随机给的，每次登录不同
    - ip地址不稳定，可能找到的是由防火墙伪造的ip
+ 3、用户登录（比较麻烦，每个网站都得注册，都是服务器完成的）比较常用
+ 4、胖url
    - 访问网站时在url加入生成的随机数，以作用户标识
    - 缺点：url长、对服务器有负载、链接不能共享（共享了把你的信息也一起共享了）、有效范围在窗口内（窗体关了就失效了）
+ 5、cookie（保存在本地的txt文件）
#### 三、cookie
+ 客户端第一次访问页面：
    - 服务器返回给客户端的响应头部会有set-cookie: 'id=12345'这样的唯一标识的字段（服务器生成）
    - 客户端接收后会在本地cookie文件中加入cookie（加入cookie: 'id=12345'）（浏览器里的cookie文件包含了该浏览器所有cookie，每个浏览器有对应的自己的cookie，形式不太一样）
    - 服务器会保存客户端在页面的改动
+ 客户端第二次访问同页面：
    - 客户端把cookie连同请求一起发送，服务器收到cookie会在服务器内找对应的cookie值的信息，然后返回相应的页面，即该用户之前有保留信息的页面
#### 四、存储方式不同：
+ Chrome:
```
#domain       path    expires    name    value
.baidu.com    /web    存储时间    age      18
.baidu.com    /web    存储时间    age      18
```
+ IE:一段一段存
```
.baidu.com
/web    
存储时间    
age      
18

.baidu.com
/web    
存储时间    
age      
18
```
#### 五、cookie有个数和大小的限制，大小一般是4k
#### 六、domain域名以及域名下的子域名等都可以获得该cookie值
+ 子域能获得主域的cookie
+ 主域不能获得子域的cookie
```
.baidu.com是主域，www.baidu.com是子域，wenku.baidu.com也是子域
.baidu.com不能获得www.baidu.com的cookie值
www.baidu.com能获得.baidu.com的cookie值
wenku.baidu.com能获得.baidu.com的cookie值
www.baidu.com不能获得wenku.baidu.com的cookie值
```
#### 七、path
+ document.cookie可以获得cookie的字符串形式
+ 要修改只能：document.cookie = 'age=18';
+ 谷歌认为cookie只在http请求有作用，因此没有http请求时修改cookie是无效的，ie等就可以直接修改
+ 谷歌要修改就得在服务器下打开，每次运行文件就是在http请求下运行的，就可以修改cookie了
+ 
```
http://www.baidu.com/web/index.html
path下写的就是/web
```
+ 设置路径：
    - document.cookie = '...;path=/web';
    - 设置路径只能往外层设置，而不能再往内层设，即http://www.baidu.com/web/aa/index.html
    - 可以设置为document.cookie = '...;path=/web';
    - 不可以设置为document.cookie = '...;path=/web/aa/vv';
+ 路径窄的可以获取到其上级路径的cookie（同domain规则）
    - 如www.baidu.com/web/aa/index.html可以获取www.baidu.com/web/的cookie
#### 八、Expires/Max-Age 保质期
+ 默认值Session：意思是当前cookie的有效范围是当前窗口
```
document.cookie = 'age=18;max-age=1000';
document.cookie = 'name=amiee';    //写一句document.cookie设置一条cookie
```
+ 
    - Expires的值是日期格式（到日期为止），max-age的值格式是秒（1000：从现在开始1000s内有效）
    - 
    ```
    getDate() setDate(date.getDate() + 3)
    document.cookie = 'name=amiee;expires=' + oDate;
    ```
#### 九、document.cookie = 'age=18;max-age=1000;name=amiee;expires=' + oDate;
+ 这样子写只有age=18这一个cookie项，在;后的东西都是对;前的键值对的描述信息
+ document.cookie = 'name=ami;ee;expires=' + oDate;   ee也是对name=ami;的描述信息
+ 但因为只显示domain、path、max-age等信息，所以ee不会显示出来
#### 十、对已存在的同路径同domain的cookie，更改值会在原cookie基础上修改，而不是新增一条cookie
#### 十一、增、删、改、查
+ 增：document.cookie = '...';
+ 改：document.cookie = '...';
+ 删：修改max-age或expires document.cookie = '...max-age=-1';
+ 查：通过对document.cookie字符串的split('; ')获取字符串数组后再split('=')，根据具体需求获取需要的cookie值（因为cookie无法直接获取path，有同name的根据具体的获取方法去判断获取哪一个）
+ 封装方法：
```
var manageCookie = {
    setCookie: function (name, value, time) {
       document.cookie = name + '=' + value + ';max-age=' + time;
       return this;   //实现链式调用
    },
    removeCookie: function (name) {
       return this.setCookie(name, '', -1);
    },
    getCookie: function (name, callback) {
       var allCookieArr = document.cookie.split('; ');
       for(var i = 0; i < allCookieArr.length; i++) {
           var itemCookieArr = allCookieArr[i].split('=');
           if(itemCookieArr[0] == name) {
                callback(itemCookieArr[1]);
                return this;
           }
           callback(undefined);   //找不到时是undefined
           return this;
       }
}

manageCookie
   .setCookie('color', 'orange', 10000)
   .setCookie('teacher', 'aimee', 10000)
   .removeCookie('teacher')
   .getCookie('age', function (data) {
       console.log(data);
   });
```
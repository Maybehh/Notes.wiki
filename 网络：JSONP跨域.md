#### 一、解决跨域问题的几种方法：
+ 1、Flash（不怎么用了，写属性、domain等来实现跨域）
+ 2、服务器代理中转（浏览器同源策略）
    - 服务器之间不需要同源，服务器和浏览器之间需要同源
+ 3、jsonp
+ 4、document.domain(针对基础域名相同的情况）
    - bj.58.com   在该页面的脚本下写document.domain = '58.com'
    - tj.58.com   在该页面的脚本下写document.domain = '58.com'
    - 该页面（该页面的基础域名不一定是58.com）则可以访问基础域名是58.com的网址
#### 二、jsonp原理
+ 1、Web页面上用<script>引入js文件时则不受是否跨域的影响（不仅如此，我们还发现凡是拥有"src"这个属性的标签都拥有跨域的能力，比如<script>、<img>、<iframe>）
+ 2、于是我们把数据放到服务器上，并且数据为json形式（因为js可以轻松处理json数据）
+ 3、因为我们无法监控通过<script>的src属性是否把数据获取完成，所以我们需要做一个处理
+ 4、实现定义好处理跨域获取数据的函数，如function doJSON(data){}
+ 5、用src获取数据的时候添加一个参数cb='doJSON'（服务端会根据参数cb的值返回对应的内容）此内容为以cb对应的值doJSON为函数真实要传递的数据为函数的参数的一串字符 如doJSON（'数据')
```
<script>
   var oScript = document.createElement('script');
   oScript.src = './index.txt?cb=aa';   //异步加载，加载完成后在body添加了一个<script>aa(data);</script>
                                          data是后台根据需要处理后返回的数据，最后执行aa(data);语句
                                          .src是异步加载的，而<script src="">是会阻塞的，只有加载完才能继续 
                                          往下解析
   document.body.appendChild(oScript);

   function aa(data) {
      console.log(data);
   }
</script>
```
#### 三、接口
+ 百度接口：
    - 关键字联想：https://sp0.baidu.com/5a1Fazu8AA54nxGko9WTAnF6hhy/su?wd=value&cb=callback
    - 跳转：https://www.baidu.com/s?wd=value
+ 接口网址：https://www.bejson.com/knownjson/webinterface/
#### 1、ajax的优点
+ 通过异步模式，提升了用户体验
+ 优化了浏览器和服务端之间的传输，减少了不必要的数据往返，减少了带宽占用
+ ajax引擎在客户端运行，承担了一部分本来由服务器承担的工作，从而减少了大用户量下的服务器负载
#### 2、ajax的缺点
+ 不支持浏览器back按钮
+ 安全问题  ajax暴露了与服务器交互的细节
+ 对搜索引擎的支持比较弱
#### 3、转换数据也可用eval 不推荐
+ eval("(" + xhr.responseText + ")"); 会把内容转换成js可识别的形式
#### 四、跨域
+ 同源：域名、协议、端口都相同
+ 1、跨域资源共享CORS
+ 2、jsonp
+ 3、document.domain
+ 4、window.name
+ 5、src和href都可以跨域访问
+ 6、封装
```
function getJSONP (url, callback) {
   if(!url) {
      return;
   }
   //生成随机函数名
   var a = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j'],
       r1 = Math.floor(Math.random()*10),
       r2 = Math.floor(Math.random()*10),
       r3 = Math.floor(Math.random()*10),
       name = 'getJSONP' + a[r1] + a[r2] + a[r3],
       cbname = 'getJSONP.' + name;
   //判断url是否有?号
   if(url.indexOf('?') === -1) {
       url += '?jsonp=' + cbname;
   } else {
       url += '&jsonp=' + cbname;
   }
 
   //动态创建script标签
   var script = document.createElement('script');

   //定义被脚本执行的回调函数
   getJSONP[name] = function (data) {
      try {
          callback && callback(data);
      } catch (e) {
           
      } finally {
          //最后销毁函数
          delete getJSONP[name];
          script.parentNode.removeChild(script);
      }
   }

   script.src = url;
   document.getElementsByTagName('head')[0].appendChild(script);
}

getJSONP('http://class.imooc.com/api/jsonp', function (data) {
   console.log(data);
});
```
#### 一、iframe阻塞页面加载
触发window的onload事件是非常重要的。onload事件触发使浏览器的“忙”指示器停止，告诉用户当前网页已经加载完毕。当onload事件加载延迟后，它给用户的感觉就是这个网页非常慢。
window的onload事件需要在所有iframe加载完毕后（包含里面的元素）才会触发。通过JS动态设置iframe的SRC可以避免这种阻塞情况
#### 二、oIframe.contentWindow.age：若主页面和iframe中的页面是同源的，则可以通过.contentWindow获取iframe中的window，进而获取iframe中的变量age
#### 三、获取iframe中的window（获取窗口与iframe中的页面与主页面同不同源无关，只是获取窗口而已，获取窗口后，要想获得页面中的变量，目的页面和主页面就必须同源）
+ 获取子窗口：
    - 1、document.getElementsByTagName('iframe')[0].contentWindow
    - 2、document.getElementsById('id').conntentWindow
    - 简易写法：`window.frames['iframe的name']`
+ IE专用：
    - 3、document.iframes[name].contentWindow
    - 4、document.iframes[i].contentWindow  //i代表主页面中第几个iframe
#### 四、父子页面窗口的关系
+ window.self 就是当前window自己
+ window.parent 父级窗口对象
+ window.top 顶级窗口对象
#### 五、判断iframe加载完成
+ 非IE：iframe(dom元素).onload = function () {}
+ IE: 使用onreadystatechange或者设定计时器
```
iframe.onreadystatechange = function () {
   if(iframe.readyState == 'complete' || iframe.readyState == 'loaded') {}
}
```
#### 六、window.location.hash实现iframe跨域
+ iframe中：
```
var lastHash = window.location.hash;
setInterval(function () {
    if(lastHash != window.location.hash) {
         console.log(location.hash.slice(1));
         lastHash = window.location.hash;
    }   
}, 10);
```
+ 主页面中：
```
var oSrc = oIframe.src;
document.onclick = function () {
    oIframe.src = oSrc + "#" + oldAge;
    oldAge++;
}
```
+ location.hash： 拼接在src后的#....
例： `<iframe src="./ds.html#55" frameborder="0" name="ds"></iframe>   #55就是location.hash的值`
+ 缺点：src太长
#### 七、window.name实现iframe跨域
+ 同一窗口下，在该窗口任意一个的页面（同源或不同源）的脚本中设置window.name，则window.name可以被该窗口下的任意页面获取
    - 打开百度，设置window.name，则在该窗口下重新搜索淘宝，也可以在淘宝的页面下获取该window.name
+ 父子页面之间必须保持同源才可以获取window.name
+ 例：主页面获取iframe中不同源页面的变量
```
主页面：
var flag = true;
oIframe.onload = function () {
   if(flag) {
       oIframe.src = './xl.html';   // xl.html是与主页面同源的页面
       flag = false;
   }else {
       console.log(oIframe.contentWindow.name);
   }
}

iframe页面：
var age = 55;
window.name = age;
```
+ 原理：原本iframe中与主页面不同源的页面的变量，设置在window.name中，主页面通过contentWindow获取iframe的窗口，但此时页面是不同源的，是无法获取其中的变量的(window.name也不能获取的，window.xx都不能)。因此在iframe中不同源的页面加载完毕后，把页面换成与主页面同源的页面，此时主页面通过contentWindow获取iframe中的窗口，又因为页面同源，因此可以获取其中的变量。虽然此时的页面不是目的页面了，但目的变量通过window.name保存在当前窗口里了，此时通过window.name即可获取目的变量
+ 缺点：页面变化了，需要通过特定手段改变
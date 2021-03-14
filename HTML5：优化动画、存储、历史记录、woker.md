#### 一、requestAnimationFrame
##### 1、
js做动画：计时器不准，js的执行机制问题;  
丢帧问题：屏幕刷新(16ms)才会有位置的改变，当时间间隙太小，会有丢中间帧的问题
##### 2、css3 animation/transition: 兼容问题、时间计算问题
##### 3、requestAnimationFrame
###### 3.1、页面刷新前执行一次
###### 3.2、1000ms 60fps -> 16ms
###### 3.3、cancelAnimationFrame
###### 3.4、用法和 setTimeout类似
###### 3.5、兼容性
requestAnimationFrame(f)
cancelAnimationFrame(id)  
兼容：
```
window.requestAnimationFrame = (function(){
	return window.requestAnimationFrame ||
		window.webkitRequestAnimationFrame ||
		window.mozRequestAnimationFrame ||
		function(callback){
			window.setTimeout(callback, 1000 / 60);
		};
})();

window.cancelAnimationFrame = (function(){
	return window.cancelAnimationFrame ||
		window.webkitCancelAnimationFrame ||
		window.mozCancelAnimationFrame ||
		function(id){
			window.clearTimeout(id);
		};
})();
```
#### 二、客户端存储
##### 1、存储：
localStrorage.name = 'aimee'; //字符串  
localStrorage['age'] = 25; //存储的时候会转换成字符串  
数组会自动转换成字符串
对象写入的是'[object Object]'字符串
函数存入的是'function () {...}'字符串
localStorage.info = JSON.stringify({name:'aimee', company: 'duyi'}); //对象等其他数据(存储的数据类型仅能是字符串)
##### 2、获取：
localStrorage.name  
JSON.parse(localStorage.info)
##### 3、存储的有效期
localStorage->永久的，除非手动删除  
sessionStorage->临时，窗口关闭就没有了  
刷新页面并不能使sessionStorage失效  
相同url不同标签页不能共享sessionStorage
##### 4、作用域
localStorage->文档源限制（同源）  
sessionStorage->文档源限制+窗口（同一窗口下的同源）
##### 5、API
###### 5.1. setItem(name,val) 设置属性值
###### 5.2. getItem(name) 获得属性值
###### 5.3. removeItem(name) 移除属性
###### 5.4. clear() 清除属性
##### 6、获取cookie值
不建议出现分号，逗号，空格的奇怪的符号  
encodeURIComponent() //中文的转码  
decodeURIComponent() //中文的解码
##### 7、容量
localStorage 2~5Mb  
sessionStorage 存储容量不一，部分浏览器不设限  
超出容量时抛出QuotaExceededError异常
##### 8、优化
性能和存储容量大小无关，与读取次数有关  
**1.** 减少读取item次数  
**2.** 单个item中尽可能多的存储数据  
#### 三、管理历史记录
通过修改hash和hashchange事件来实现历史纪录管理 //这两种方法是不刷新页面的，只是地址栏换了
##### 1、pushState  //调用后地址栏会变，不刷新页面
history.pushState(state, title, url); 添加一条历史记录
##### 2、replaceState  //调用后地址栏会变，不刷新页面
history.replaceState(state, title, url); 替换当前的历史记录  
参数：  
state：一个与指定网址相关的状态对象，popstate事件触发时，该对象会传入回调函数中。如果不需要这个对象，此处可以填null。   
title：新页面的标题，但是所有浏览器目前都忽略这个值，因此这里可以填null  
url：新的网址，必须与当前页面处在同一个域。浏览器的地址栏将显示这个网址。
##### 3、popstate 事件  //调用后地址栏会变，不刷新页面
历史记录发生改变时触发（前进或后退等）  
调用history.pushState()或者history.replaceState()不会触发popstate事件
##### 4、hashchange事件  //hash值变调用，不刷新页面
+ 当页面的hash值改变的时候触发，常用于构建单页面应用(SPA)  
+ 必须是同一个页面内，如baidu.com/index.html变成baidu.com/index.html#123会触发，而baidu.com/index.html#123变到wangyi.com就不会触发
+ pushState和replaceState指定url同一页面内改变hash值不会触发
##### 5、借助popstate以及管理历史记录实现ajax回退到上次访问的位置（不仅仅是回退到上次访问的页面，还具体到位置）  [示例](https://www.codetd.com/article/6966306)
#### 四、woker
##### 1、var worker = new Worker('worker.js');  
worker文件必须和主文件满足同源策略
##### 2、worker和主线程之间的通信
###### 2.1、postMessage(n)方法
###### 2.2、message事件
##### 3、结束一个worker
close() 在worker作用域中调用(在worker.js中)  
terminate() 在worker对象上调用(在主进程的worker对象上 worker.terminate) （使用这个，主进程主动地断，避免有主进程向woker传数据，但woker却自己关了，主进程却不知道）
##### 4、其他特性
###### 4.1、importScripts('./math1.js','./math2.js')  
worker只是window的子集，只能实现部分功能，不能获取到window, document，所以这里不要引juery zepto。可以引入一些计算类的库。
###### 4.2、作用域 globalWorkerScope
+ 可以继续生成worker对象 (暂时还不支持)（在woker对象中再调用woker对象） 
+ 获取不到window，因此以下的也获取不到
    - navigator  
    - XMLHttpRequest  
    - setTimeout/serInterval
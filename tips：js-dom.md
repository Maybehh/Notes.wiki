#### 一、HTML DOM 文档对象 见 JavaScript HTML DOM 29
+ <html>标签属于document节点的子元素节点，document表示整个文档
+ document有整个页面那么大，html只有宽度是网页宽，高度是靠内容撑起来的
+ document.forms 见 JavaScript HTML DOM 77
#### 二、DOM不能操作css，谁都不能操控css(只能改变css行间样式，setAttribute也是设置在行间的）
#### 三、querySelector 和 querySelectorAll 见 JavaScript HTML DOM 70
#### 四、事件 见 JavaScript HTML DOM 95
+ <div onclick = "console.log(1)"></div>在行间不能写function () {console.log(1)}这个格式，格式不通过，只能直接写函数内容（function () {console.log(1)}()也不行）
+ <div onclick = "func()"></div>  func在js中定义，必须加()，不加()没有绑定上
+ <span id='hhhh' onclick="'console.log(1)'">ddd</span>  不可以在函数内容加上""，无效，onclick=""，必须得有""，并且中间再加引号都是无效的
+ addEventListener 见 JavaScript HTML DOM 125
     - 见 JavaScript HTML DOM 144
+ 事件对象e传递以及向调用函数传参 见 JavaScript HTML DOM 157-200
+ addEventListener this指向是dom元素本身
+ attachEvent this指向是window，使this指向元素使用call绑定 见 JavaScript HTML DOM 222
+ 跨浏览器解决方法 见 JavaScript HTML DOM 230
+ 二者的绑定次数问题
+ 冒泡捕获：见 JavaScript HTML DOM 258
+ 事件委托：见 JavaScript HTML DOM 298
+ 默认事件：见 JavaScript HTML DOM 317
#### 五、节点 见 JavaScript HTML DOM 352
+ 节点属性： 见 JavaScript HTML DOM 395
    - typeof div  结果object  (div是获取的一个html元素)
#### 六、dom继承树 见 JavaScript HTML DOM 443
[链接地址](https://blog.csdn.net/weixin_42472040/article/details/89052884)
+ node.cloneNode() false浅克隆，true深克隆
#### 七、HTMLCollection NodeList 见 JavaScript HTML DOM 528
#### 八、相关案例 见 JavaScript HTML DOM 577
#### 九、key、mouse等事件见 JavaScript HTML DOM 723
+ mouse四个区别见JavaScript HTML DOM 776
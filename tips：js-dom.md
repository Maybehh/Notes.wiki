#### 一、HTML DOM 文档对象 见 JavaScript HTML DOM 29
+ <html>标签属于document节点的子元素节点，document表示整个文档
+ document有整个页面那么大，html只有宽度是网页宽，高度是靠内容撑起来的
+ document.forms 见 JavaScript HTML DOM 77
#### 二、DOM不能操作css，谁都不能操控css(只能改变css行间样式，setAttribute也是设置在行间的）
#### 三、querySelector 和 querySelectorAll 见 JavaScript HTML DOM 70
#### 四、事件 见 JavaScript HTML DOM 95
+ <div onclick = "console.log(1)"></div>在行间不能写function () {console.log(1)}这个格式，格式不通过，只能直接写函数内容（function () {console.log(1)}()也不行）
+ <div onclick = "func()"></div>  func在js中定义，必须加()，不加()没有绑定上
+ addEventListener 见 JavaScript HTML DOM 125
     - 见 JavaScript HTML DOM 144
+ 事件对象e传递以及向调用函数传参 见 JavaScript HTML DOM 157-200
#### 一、三种标准模式的写法：
+ 1、`<!DOCTYPE html>`
+ 2、`<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">`
+ 3、`<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml-strict.dtd">`
+ document.compatMode可以查看是怪异模式还是标准模式（CSS1Compat是标准，BackCompat是怪异等）
+ 除了这三条都会被当成怪异模式解析（根据具体浏览器解析，也可能不会怪异）
+ 怪异模式下：盒模型的width判定不同、span可以设置宽高、margin居中可能无效等
#### 二、js操控的是dom元素，页面里的是html元素
+ 更改dom元素可以映射到html元素（dom中更改的属性是html原有的属性就可以直接加在html元素上，但如果dom加的属性是自行定义的，如ds等，是不能加在html元素上的，只能通过setAttribute，同样，dom想获取html的属性，不能通过.，得用getAttribute）
+ 这类不是原本定义好的属性叫作特性
+ . 和 setAttribute、getAttribute都是获取和写在行内样式的
+ 非行内的只能通过计算属性或其他特定的方法获取
#### 三、淘宝图片不是一点一点显示图片的，而是会显示整张，是因为图片资源加载完成才显示
+ img.src是不会一直等加载完再执行后续代码的，而是异步的
+ 图片预加载：（等图片加载完再显示，而不是一边加载一边显示）
```
var oImg = new Image();
oImg.src = "...";
oImg.onload = function () {
    document.body.appendChild(oImg);
}
```
+ 图片懒加载：（等滑到了需要才去请求才会加载图片）
    - 淘宝是图片预加载和图片懒加载：等滑到了再预加载
#### 四、Math.random()([0, 1))
+ 生成0-4：Math.random() * 5;  [0, 5)
+ 再根据生成的数字作为数组索引，然后拼接，可以做到随机数组元素拼接
+ 生成2-4：Math.random() * 3 + 2; [2, 5)  * 差值加1 + 最小值
+ 根据生成值的大小判断得奖，如num < 0.0001 是一等奖
#### 五、文档碎片
+ 生成一个li插入页面一次，页面就需要渲染一次，可以用一个div在dom中接收，然后只插入div在页面中，这样就一次，就不会耗性能。但在页面中多加了一层，破坏了结构，因此改用文档碎片
```
var oUI = document.getElementByTagName("ul")[0];
var ofrag = document.createDocumentFragment();
for(var i = 0; i < 10000; i++) {
    var oLi = document.createElement("li");
    oLi.innerHTML = i;
    ofrag.appendChild(oLi);
}
oUl.appendChild(ofrag);
文档碎片的作用和div差不多，都用来接收li，但是不会添加一层div
```
+ 也可以使用拼接字符串的方式：
```
var oUI = document.getElementByTagName("ul")[0];
var str = "";
for(var i = 0; i < 10000; i++) {
    str += "<li>" + i + "</li>";
}
oUl.innerHTML = str;
```
#### 六、cdn缓存服务器
#### 七、断点调试
+ 在代码处打debugger或者在控制台点击行数位置，就打了断点了
+ 执行的时候会停在debugger位置，这个时候可以按Paused in debugger下一步执行，一步一步执行，看运行情况
#### 八、typeof (new Array)._proto_.constructor(); 结果是"object"，即先执行new Array，然后new Array._proto_.constructor()，最后才是typeof
+ new Array创建了一个数组对象， new Array.__proto__是Array.prototype对象，new Array._proto_.constructor是Array函数，new Array._proto_.constructor()执行Array函数，最后return一个数组对象，因此typeof的值是"object"
+ 直接Array()或new Array，也会返回一个数组对象，同样Object() Number()等也有同样的结果
+ 写new App这种格式也会执行，new就相当于要去执行函数了
+ 函数中，只要new执行的，就会在函数内自动var this = {}，然后默认return this（this关键字无法直接赋值，this = []是错的）
+ 自己写的函数中，不是new执行的，直接执行的，函数中的this指向window，然后默认return undefined
+ this关键字是不能直接赋值的，只能改变指向，因此this = []在哪都是错误的，报语法错误 
#### 九、封装ByClassName方法
+ ByID和ByTagName兼容性好，而ByClassName不好，因此自己封装一个以兼容
```
Array.prototype.slice = function (a, b) {    //数组方法
    var newArr = [];
    if(arguments.length > 1) {
      for(var i = a; i < b; i++) {
         newArr.push(this[i]);
      } 
    } else {
      for(var i = a; i < this.length; i++) {
         newArr.push(this[i]);
      }
    }
    return newArr;
}

Document.prototype.getByClassName = function (className) {
    var allDomArr = Array.prototype.slice.call(document.getElementsByTagName("*"), 0);    //因为document.getElementsByTagName("*")得到的是类数组，想用slice数组方法得先转换成数组
    var filterArr = [];
    function dealClass(dom) {
        var reg = /\s+/g;    //  \s是空白字符
        var arrClassName = dom.className.replace(reg, " ").trim();
        return arrClassName;
    }
    allDomArr.forEach(function (ele, index) {
        var itemClassArr = dealClass(ele).split(" ");  //用数组不用indexOf是因为有可能demo itemdemo这种情况，itemdemo也会找到，但itemdemo不是所要的，还得去处理
        for(var i = 0; i < itemClassArr.length; i++) {
             if(itemClassArr[i] == className) {
                  filterArr.push(ele);
                  break;    //找到类名后就不再查找同一个元素的其他后续类名了
             }
        }
    });
    return filterArr;
}
```
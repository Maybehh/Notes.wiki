#### 一、链式以及实现
```
function jQuery(selector) {
  return new jQuery.prototype.init(selector);   //返回独立作用域的实例
}

jQuery.prototype = {
  init: function (selector) {
       var dom = document.getElementById(selector);
       this[0] = dom;
       this.length = 1;
       return this;
  },
  css: function () {
       console.log("css");
       return this;    //以实现链式
  },
  html: function () {
       console.log("html");
  }
}

一个函数的prototype指向Object
调用new jQuery.prototype.init(selector)后返回的this对象的_proto_指向init.prototype，但init.prototype指向Object，又因为css()方法在jQuery.prototype上，因此需要jQuery.prototype.init.prototype = jQuery.prototype;
jQuery('demo').css();才有效

链式调用：jQuery('demo').css().html();
```
#### 二、避免类库碰撞，因此通过立即执行函数封闭自己的作用域  命名空间：var tool = {} 使用时要tool.啥的比较麻烦
```
(function() {
   window.jquery = window.$ = jQuery;
   function jQuery() {}
})
jquery('div').css().html();
```
#### 三、结构化
```
(function(global, factory) {
   factory(global);
})(this, function(window) {}); //即factory的作用域是可以自行传参决定的
```
#### 四、选中模块
+ 
```
$('<li>', {html: 123, dg: ds});  对象里的参数：若是方法存在就执行，没有就被当成属性加在li上
$($()) 参数可以是jquery对象
```
+ context就是执行期上下文  $('li', 'ul'/dom/$()); 'ul'/dom/$()这部分就是执行期上下文，默认传window
+ ?:是忽略此子表达式（?:写在该子表达式里的前面）的意思 [正则表达式](https://blog.csdn.net/csm0912/article/details/81206848?utm_source=app&app_version=4.5.2)
+ id的情况不能传context
+ rootjQuery = jQuery(document);
+ 
```
obj1 = {0: 1, 1: 2, length: 2};
arr = [3, 4, 5]; 
$.merge(obj1, arr);   //有索引值的都能够合并，把arr合并到obj1并返回obj1
结果是：
Object
0: 1
1: 2
2: 3
3: 4
4: 5
length: 5
__proto__: Object

$.merge(arr, obj1)   结果是：
[3, 4, 5, 1, 2]
```
+ $().ready(function() {})  //ready()在dom文档加载完执行，在jQuery是用setTimeout写的，因此有可能会比window.onload慢
+ 
```
去查看具体用法
jQuery.parseHTML('<li></li><script></script>', document, true);
生成[li, script]数组
jQuery.parseHTML('<li></li><script></script>', document, false);
生成[li]数组
```
+ return jQuery.makeArray(selector, this);  //把selector变成数组后（类数组变成新数组的下一号索引，数组变成新数组的数组元素长度的下几号索引元素），merge拼接在this后，返回最后的拼接后的数组
    - `console.log($.makeArray({0: 1, hh: 'hh', 2: 2, 4: 3, length: 5}, [4, 5, 6]))`结果是[4, 5, 6, 1, undefined, 2, undefined, 3]
    - `console.log($.makeArray({0: 1, hh: 'hh', 2: 2, 4: 3, length: 6}, [4, 5, 6]))`结果是
      ```
       [4, 5, 6, {…}]
        0: 4
        1: 5
        2: 6
        3: {0: 1, 2: 2, 4: 3, hh: "hh", length: 6}
        length: 4
        __proto__: Array(0)
      因为length不对，因此这不算是一个类数组，就是一个对象，因此该对象作为一个数组元素被放到数组中
      ```
    - `console.log($.makeArray([1, 2, 3], [4, 5, 6]))` 结果是[4, 5, 6, 1, 2, 3]
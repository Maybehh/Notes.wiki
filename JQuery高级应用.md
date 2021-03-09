#### 一、实例方法（定义在原型上的）
+ 实例方法：$('div').html()等 选取了一个具体的jquery对象
+ 工具方法：$.type();等$.的方法
#### 二、工具方法（定义在jQuery函数上的方法）
+ function jQuery() {}   //函数也是一个对象，因此可以jQuery.type()
+ $.type()/jQuery.type()
    - .type()判断数据类型是挺准的   
        * .type(arr)结果是"array"    
        * .type(obj)结果是"obj"
#### 三、trim()去除字符串两边的空格（中间是去不了的）
`$.trim(str);`
#### 四、$.proxy()改变this指向，返回的是函数
```
function show(a, b) {
   console.log(this);
   console.log(a + ' ' + b);
}
var obj = {
   name: 'aimee'
}
$.proxy(show, obj)();   //执行返回的函数
$.proxy(show, obj)(1, 2);   //传参
$.proxy(show, obj, 1, 2)();  //传参
$.proxy(show, obj, 1)(2);   //传参
```
+ 柯里化
```
var fn = $.proxy(show, obj, 2014);
fn(201401010101); 

var obj = {
   init: function() {
      this.bindEvent();
   },
   bindEvent: function () {
      $('div').click($.proxy(this.cb, this, 1, 2));    //这样子写点击时就可以传参了
   },
   cb: function (a, b) {
      console.log(a + ' ' + b);
   }
}
obj.init();
```
#### 五、$.noConflict()防止冲突，把$转让出去（$已失去作用）
```
var wquery = $.noConflict();
wquery('div').css();
在很多js库使用$作为一个函数或变量名，如果我们需要同时使用jQuery和其他JavaScript库，我们可以使用$.noConflict()
把$控制权交给其他库
```
#### 六、$.parseJSON()
+ 接受一个JSON字符串，返回解析后的对象   $.parseJSON(str);
#### 七、$.makeArray() 把类数组转换成数组
+ 如果有数字属性和非数字属性：数字属性对应数组元素，前面的是undefined，length是 最大数字属性的数字+1
+ 如果是非类数组的对象：整个非类数组对象会变成数组[0]
#### 八、$.extend()是在函数上的，是工具方法  $.fn.extend()是在原型上的，是实例方法
+ 扩展作用：
```
$.extend({    //把aa变成工具方法
   aa: function () {
      console.log(888);
   }
})
$.aa();

$.extend({
   leftTrim: function (str) {
      var reg = /^\s+/g;
      return str.replace(reg, '');
   }
})
```
+ 合并
```
var obj1 = {
   person1: {
      name: 'dg',
      age: 55
  },
  number: 1
}

var obj2 = {
   person2: {
      name: 'cg',
      age: 3
  },
  number: 2
}

$.extend(obj1, obj2);  //把obj2合并到obj1中，浅拷贝，obj1只拿到了指向person2的指针
结果是obj1 = {
        person1: {
          name: 'dg',
          age: 55
        },
        person2: {
          name: 'cg',
          age: 3
        },
        number: 2    //number在obj1中原本有就会覆盖
     }
$.extend(true, obj1, obj2);  //深拷贝
$.fn.extend()同样可以浅拷贝以及深拷贝

var obj = {
   aa: function () {}
}
$.extend(obj);
$.fn.extend(obj);
即把aa属性添加到$函数对象或$.fn原型上，则可以$.aa()或者$.fn.aa()(如$('div').aa())
```
#### 九、$.Callbacks() 创建回调函数队列
```
function fn1() {}
function fn2() {}
function fn3() {}
var cb = $.Callbacks();
cb.add(fn1, fn2, fn3);
cb.fire(); //按添加顺序把回调函数队列中的函数全部依次执行一次

var cb = $.Callbacks('once');
则无论调用多少次cb.fire();都只能执行一次

var cb = $.Callbacks('unique');
同一函数在队列中只有一个

var cb = $.Callbacks('memory');
cb.add(fn1);
cb.add(fn2);
cb.fire();
cb.add(fn3);
结果fn1, fn2, fn3都会执行
fire()过后，后续add()的都会被fire()一次

function fn2() {。。。。。return false;}
var cb = $.Callbacks('stopOnFalse');
cb.add(fn1);
cb.add(fn2);
cb.add(fn3);
cb.fire();
只执行fn1,    fn2的return false前的语句    在fn2执行完后因为return false了，会断在return false那里停止执行

参数可混合：$.Callbacks('memory stopOnFalse');
```
#### 十、$.Deferred()返回的是延迟对象 相当于有状态的Callbacks();
```
var dtd = $.Deferred();
返回的状态成功或失败就不再往下执行了，进行中就会继续往下执行
function aa() {
   dtd.resolve();    //成功状态 会相应执行dtd.done()中的函数
   //dtd.reject();   //失败状态  会相应执行dtd.fail()中的函数
   //dtd.notify();   //进行中状态   会相应执行dtd.progress()中的函数
}
aa();

dtd
.done(function () {
   console.log('ok');
})
.fail(function () {
   console.log('error');
})
.progress(function () {
   console.log('doing');
})
```
+ 模拟网络请求：
```
function aa() {
   var dtd = $.Deferred();
   setInterval(function () {dtd.notify()}, 500);
   setInterval(function () {dtd.reject()}, 1000);
   setInterval(function () {dtd.resolve()}, 2000);
   return dtd.promise();    //加上promise()后dtd是只读的，不能通过cb.resolve();等外界修改
}
var cb = aa();
cb.resolve();  //外界干扰网络请求，加上dtd.promise()就无效了

cb
.done(function () {
   console.log('ok');
})
.fail(function () {
   console.log('error');
})
.progress(function () {
   console.log('doing');
})
```
#### 十一、$.when()返回的是延迟对象 参数也是延迟对象 
当参数延迟对象全部触发done的时候最后会触发$.when()返回延迟对象的done函数
```
function aa() {
  var dtd = $.Deferred();
  dtd.resolve();
  return dtd.promise();
}
function bb() {
  var dtd = $.Deferred();
  dtd.resolve();
  return dtd.promise();
}
var cb1 = aa();
var cb2 = bb();

$.when(cb1, cb2)
.done(function () {
   console.log('ok');
})
.fail(function () {
   console.log('error');
})
.progress(function () {
   console.log('doing');
})
当cb1和cb2均为resolve()才会触发done执行
出现reject()触发fail
出现notify()不触发
```
#### 十二、轻级js库：zepto.js
touch.js：click事件有300ms延时、touch事件支持多点触摸、手势操作
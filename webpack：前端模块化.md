### 一、模块化简介
+ 具有相同属性和行为的事物的集合。在前端中，将一些属性比较类似和行为比较类似的内容放在同一个js文件里面，把这个js文件称为模块，为了每个js文件只关注与自身有关的事情，让每个js文件各行其职。
+ 模块要有几个特点： 独立、完整、依赖关系
+ 在最开始的阶段，Js并没有这些模块机制，各种Js到处飞，也就是你们现在的野生代码，得不到有效妥善的管理。后来前端圈开始制定规范，最耳熟能详的是CommonJs和AMD。
+ 在最开始的阶段，Js并没有这些模块机制，各种Js到处飞，也就是你们现在的野生代码，得不到有效妥善的管理。后来前端圈开始制定规范，最开始是commonjs，nodejs就是基于commonjs规范的产物。但是由于commonjs同步加载更适合服务端，所以迫切需要最客户端的规范，即又出现了很多客户端规范，耳熟能详的AMD。
### 二、模块化的实现
#### 1、函数
#### 2、对象写法
#### 3、匿名函数、返回对象
```
   var obj = (function () {
       var len = 3;
       function add(a, b) {
          return a + b;
       }
       return {
          add: add;
       }
   })();
```
#### 4、依赖传入实参
```
(function (a, b) {
   b(a);
})(window, function (window) {
   window.jQuery = jQuery;
   function jQuery() {}
})
```
以上缺点依赖关系不好处理，需要按顺序加载，会阻塞页面
### 三、CommonJs
#### 1、根CommonJs规范，每一个文件就是一个模块，其内部定义的变量是属于这个模块的，不会对外暴露，也就是说不会污染全局变量。
+ 该规范最初是用在服务器端的node的，前端的webpack也是对CommonJS原生支持的。
#### 2、CommonJS的核心思想就是通过 require 方法来同步加载所要依赖的其他模块，然后通过 exports 或者 module.exports 来导出需要暴露的接口
```
//index.js
var module = require('module.js');
module.aa('hello');

//module.js
module.exports = {
    aa: function (str) {
        console.log(str);
    }
}
```
#### 3、浏览器不兼容CommonJs，原因是浏览器缺少module、exports、require、global四个环境变量。如要使用需要工具转换
+ CommonJS采用同步加载不同模块文件，适用于服务器端的。因为模块文件都存放在服务器的各个硬盘上，读取加载时间快，适合服务器端，不适应浏览器。
### 四、AMD
+ CommonJs为服务器端而生，采用的同步加载方式。因此不适用浏览器。因为浏览器需要到服务器加载文件，请求时间远大于本机读取的时间，倘若文件较多，网络迟缓就会导致页面瘫痪，所以浏览器更希望能够时间异步加载的方式。
+ AMD规范则是异步加载模块，允许指定回调函数。等模块异步加载完成后即可调用回调函数。
+ AMD得意的产出就是require.js
#### 1、AMD的核心思想就是通过define来定义一个模块，然后使用require来加载一个模块。
```
<script src="./js/require.js" data-main="./js/main.js"></script>
//main.js
require(['jquery', 'math'], function ($, math) {
   //...
})

//math.js
define(function () {
  //...
})

//math.js
define(['myLib'], function (myLib) {
   console.log(myLib.a);
   function add(x, y) {
       return x + y;
   }
   return {
       add: add;
   }
})

//myLib.js
define(function () {
    return {
       a: 123;
    }
})
```
### 五、CMD
+ CMD异步加载，跟AMD的主要区别在于，AMD依赖前置，提前加载依赖。而CMD就近加载，按需加载。
+ 产物seaJs，跟requireJs使用有些相似。
#### 1、CMD的核心思想就是通过define来定义一个模块，然后使用require来加载一个模块。
```
<script src="./js/sea.js"></script>
<script>
    //index.html
    seajs.use('main.js');
</script>

//main.js
define(function (require, exports, module) {
   var module1 = require('module1.js");
   console.log(module1);
})

//module1.js
define(function (require, exports, module) {
    var arr = [1,2,3];
    exports.module1 = arr;
})
```
### 六、ES6
+ ES6自带模块化，可以使用 import 关键字引入模块，通过 export 关键字导出模块，功能较之于前几个方案更为强大，也是我们所推崇的，但是由于ES6目前无法在浏览器中执行，所以，我们只能通过babel将不被支持的import编译为当前受到广泛支持的 require。
#### 1、使用 import 关键字引入模块，通过 export 关键字导出模块
```
import tool from '../js/tool.js';
export class show{ //导出
    constructor() {
        this.age = 18;
    }
    showName() {
        return this.age;
    }
}
```
### 七、[链接](https://blog.csdn.net/weixin_34175509/article/details/92857869?utm_source=app&app_version=4.5.4)
### 八、es6的导出是动态引用，而commonjs是静态引用
+ es6的导出是动态引用，即导出是变量指针，若在模块文件内部修改变量的指向，则外部引用会改变（包括原始值和引用值）
    - es6导出的是这个变量指针，模块文件里该变量指向改变了，则引用文件里的也会改
+ commonjs导出的是module.exports那一刻的变量指向的地址，后续模块文件内部的相关变量怎么指都不会改变导出那一刻该变量的指向
```
//index.js
const a = 123;
module.exports = {a: a}   //导出的a属性的指向就是这一刻123的地址，导出后，后续如果index文件里a = 456;等改变指向，在引用文件里得到的a的指向地址仍然是123
//导出值是引用值时就会修改，修改内部值时，因为得到的或修改的是同一个对象地址，因此引用文件里的也会改
//引用文件
var index = require('./index');
```
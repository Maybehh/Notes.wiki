#### 柯里化是一种将使用多个参数的一个函数转换成一系列使用一个参数的函数的技术
+ 主要优点是简化代码
```
function add(a, b, c, d) {
    return a + b + c + d;
}

function FixedParmasCurry (fn) {     //fn是函数
    var _arg = [].slice.call(arguments, 1);
    return function() {
         var newArg = _arg.concat([].slice.call(arguments, 0));    //把参数拼接完整
         return fn.apply(this, newArg);      //因为是数组，所以用apply才能调用fn函数
    }
}
var newAdd = FixedParmasCurry(add, 1, 2);
newAdd(3, 4);  //newAdd要补全剩余的所有参数

function Curry(fn, length) {
    var length = length || fn.length;   //fn.length返回的是fn函数所需的参数个数
    return function () {
        if(arguments.length < length) {
             var combined = [fn].concat([].slice.call(arguments, 0));
             return Curry(FixedParmasCurry.apply(this, combined), length - arguments.length);
        } else {
             return fn.apply(this, arguments);
        }
    }
}
```
+ 实际应用：
```
function ajax (methid, url, data) {}
ajax('POST', 'www.test.com', 'name = kevin');
ajax('POST', 'www.test1.com', 'name = kevin');
ajax('POST', 'www.test2.com', 'name = kevin');
可以简化：
var ajaxCurry = Curry(ajax);
var post = ajaxCurry('POST');
则调用的时候：
ajaxCurry('www.test.com', 'name = kevin');
ajaxCurry('www.test1.com', 'name = kevin');
ajaxCurry('www.test2.com', 'name = kevin');
就可以避免重复传参POST
```
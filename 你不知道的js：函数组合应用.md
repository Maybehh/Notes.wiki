#### 一、基本思想：
```
function compose(f, g) {
    return function(x) {
       return f(g(x));   //根据参数自右向左执行，称为左倾
    }
}

function toUpperCase(str) {
    return str.toUpperCase();
}

function add(str) {
    return str + '!';
}

var f = compose(add, toUpperCase);
```
#### 二、完善的写法：
```
function compose() {
   var args = Array.prototype.slice.call(arguments);
   var len = args.length - 1;
   return function(x) {
      var result = args[len](x);
      while(len--) {
         result = args[len](result);
      }
      return result;
   }
}
```
#### 三、使用reduceRight(参数自右向左，左倾)
```
function compose() {
   var args = Array.prototype.slice.call(arguments);
   return function(x) {
      return args.reduceRight(function(res, cb) {
               return cb(res);
             }, x);
   }
}

使用reduce，参数自左向右执行（通道）
function compose() {
   var args = Array.prototype.slice.call(arguments);
   return function(x) {
      return args.reduce(function(res, cb) {
               return cb(res);
             }, x);
   }
}
传参的时候顺序得反过来
```
#### 四、es6写法
const compose = (...args) => x => args.reduceRight((res, cb) => cb(res), x);
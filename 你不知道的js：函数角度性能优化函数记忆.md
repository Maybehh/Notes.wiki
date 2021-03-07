#### 一、
```
console.time('first');
console.log(f(5));
console.timeEnd('first');

可以计算出运行f(5)所用的时间
结果是：
f(5)的结果
first: 执行f(5)所用的时间
```
#### 二、通过闭包实现，节省开销
```
function factorial(n) {
   if(n == 0 || n == 1) {
       return 1;
   }
   return n * factorial(n - 1);
}

function memorize(fn) {
   var cache = {};    //缓冲区记录已算过的内容
   return function() {
      var key = arguments.length + Array.prototype.join.call(arguments);   //保证键值的唯一性
      if(cache[key]) {
          return cache[key];
      }else {
          cache[key] = fn.apply(this, arguments);
          return cache[key];
      }
   }
}

var newF = memorize(factorial);
newF(5);
```
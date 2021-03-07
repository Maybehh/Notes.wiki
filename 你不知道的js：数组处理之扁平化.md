#### 多维数组变成一维数组:
+ 1、基本实现思想：
```
function flatten(arr) {
    var arr = arr || [], 
        resArr = [],
        len = arr.length;
    for(var i = 0; i < len; i++) {
        if(isArray(arr[i])) {
            resArr = resArr.concat(flatten(arr[i]));
        }else {
            resArr.push(arr[i]);
        }
    }
    return resArr;
}

function isArray(obj) {
    return Object.prototype.toString.call(obj) == '[object Array]';
}
```
+ 2、写在原型上的优化方案：
```
Array.prototype.flatten = function () {
    var resArr = [];
    this.forEach(function(item) {
      Object.prototype.toString.call(obj) == '[object Array]' ? 
         resArr = resArr.concat(flatten(arr[i])) : resArr.push(arr[i]);
    }
    return resArr;
}
arr.flatten();
```
+ 3、采用reduce：
```
function flatten1(arr) {
   var arr = arr || [];
   return arr.reduce(function(prev, next) {
      return Object.prototype.toString.call(next) == '[object Array]' ? 
         prev.concat(flatten1(next)) : prev.concat(next);
   }, []);
}
```
+ 4、ES6写法：
```
const flatten2 = arr=[] => arr.reduce((prev, next) => Object.prototype.toString.call(next) == '[object Array]' ? prev.concat(flatten1(next)) : prev.concat(next), []);
```
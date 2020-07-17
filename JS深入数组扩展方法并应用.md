一、forEach 循环遍历数组
不改变原数组
用法：arr.forEach(function(ele, index, array) { });  //array表示循环遍历哪一个数组
源码：Array.prototype.myForEach = function (func) {
           for(var i = 0; i < this.length; i++) {
               func(this[i], i);
           }
     }
forEach的function(ele,index){}中写break、return都对源码中的for循环无效，因为在function(ele,index){}中写break、return只是在源码中的func函数内，无法对for循环起作用
写break只是对函数内的循环break，如果函数内没有循环可供break就会报错，同理函数内的return，只会不执行函数内return后的代码

二、filter 筛选
返回true（或者返回其他可隐式转化成true）的元素组成新数组
用法：var newArr = personArr.filter(function(ele, index) {
        if(ele.sex == "f") {
           return true;
        } else {
           return false;
        }
     }
源码：Array.prototype.myFilter = function (func) {
         var arr = [];
         for(var i = 0; i < this.length; i++) {
             if(func(this[i], i)) {
                 arr.push(this[i]);  //浅克隆
             }
         }
         return arr;
     }

三、map 筛选(默认下是浅拷贝的)
返回的是return的内容组成的新数组
用法：var newArr = personArr.map(function(ele, index) {
           if(ele.sex == "f") {
               ele.bF = true;
           } else {
               ele.gF = true;
           }
           return ele;
     }
如果引用值：改变newArr中元素，则personArr也会变，即是同一地址
如果原始值：改变newArr中元素，则personArr不会变，即不是同一地址

浅拷贝源码：Array.prototype.myMap = function (func) {
              var arr = [];
              for(var i = 0; i < this.length; i++) {
                 arr.push(func(this[i], i));
              }
              return arr;
           }

深克隆：
function deepClone(target, option) {
     if（option != null) {
        for(var prop in option) {
            var src = target[prop];
            var copy = option[prop];
            if(copy && typeof copy == "object") {
                 if(Object.prototype.toString.call(copy) == "[object Array]") {
                     src = [];
                 } else {
                     src = {};
                 }
                 target[prop] = deepClone(src, copy);
            } else {
                 target[prop] = copy;
            }
        }
     }
     return target;
}

深拷贝源码：Array.prototype.myMap = function (func) {
              var arr = [];
              for(var i = 0; i < this.length; i++) {
                 if(this[i] && typeof this[i] == "object") {
                    var newObj = {};
                    if(Object.prototype.toString.call(this[i]) == "[object Array]") {
                        newObj = [];
                    }
                    deepClone(newObj, this[i]);
                    arr.push(func(newObj, i));
                 } else {
                    arr.push(func(this[i], i));
                 }
              }
              return arr;
           }

四、reduce 返回循环的最后一次return的结果
var arr = [1, 2, 3, 4, 5];
arr.reduce(function (preValue, ele, index, array) { //preValue是上一次返回的值，一开始可传参确定，如果一开始没有就会是数组第一个值，相应地会return 2, 即从第2开 
                                                      始执行，会少执行一次
     console.log(preValue);
     return ele;
}, 10);   //传参会打印 10 1 2 3 4    没有传参会打印1 2 3 4

可做累加器，计算和, 效率极高，因此不用for循环
var value = arr.reduce(function (preValue, ele, index, array) {
     return preValue + ele;
});

源码：Array.prototype.myReduce = function(func, init) {
          var previous = init, k = 0;
          if(init === undefined) {
              previous = this[0];
              k = 1;
          }
          for(k; k < this.length; k++) {
             previous = func(previous, this[k], k);
          }
          return previous;
     }

五、reduceRight 从右向左的reduce
源码：Array.prototype.myReduceRight = function(func, init) {
          var previous = init, k = this.length - 1;
          if(init === undefined) {
              previous = this[k];
              k = this.length - 2;
          }
          for(k; k >= 0; k--) {
             previous = func(previous, this[k], k);
          }
          return previous;
     }


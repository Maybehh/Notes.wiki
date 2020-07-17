一、forEach 循环遍历数组
不改变原数组
用法：arr.forEach(function(ele, index) { });
源码：Array.prototype.myForEach = function (func) {
           for(var i = 0; i < this.length; i++) {
               func(this[i], i);
           }
     }
forEach的function(ele,index){}中写break、return都对源码中的for循环无效，因为在function(ele,index){}中写break、return只是在源码中的func函数内，无法对for循环起作用
写break只是对函数内的循环break，如果函数内没有循环可供break就会报错，同理函数内的return，只会不执行函数内return后的代码

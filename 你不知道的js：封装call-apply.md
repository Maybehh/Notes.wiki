```
Function.prototype.apply = function (ctx, arr) {
     var ctx = ctx || window;
     ctx.fn = this;   //this指向要调用的方法，即在ctx加上该方法属性
     if(!arr) {
         var result = ctx.fn();
     } else {
         var args = [];
         for(var i = 0; i < arr.length; i++) { 
              args.push('arguments[' + i + ']');
         }
         var result = eval('ctx.fn(' + args.join(',') + ')');
     }
     delete ctx.fn;
     return result;    //函数执行没有需要返回内容的话会返回undefined
}
```
```   
Function.prototype.call = function() {
     var ctx = arguments[0] || window;    //null的话指向的是window
     ctx.fn = this;
     var args = [];
     for(var i = 1; i < arguments.length; i++) {
          args.push('arguments[' + i + ']');
     }
     var result = eval('ctx.fn(' + args.join(',') + ')');
     delete ctx.fn;
     return result;
}
```
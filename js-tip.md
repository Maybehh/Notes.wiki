1、data[i++] *= 2; 和 data[i++] = data[i++] * 2; 不等价 （见js权威指南第83页）
2、无语义参数eval函数的执行期上下文是eval的调用函数的上下文（是调用函数的上下文而不是调用函数的执行期上下文）（见js权威指南第84页）
3、href到undefiend等（空串''和包在字符串里的除外）会转成false的值，就会无效果（a默认行为是会触发的，但因为是false，所以不跳转）
   href在html中使用，其值得用字符串包起来
   <a href="javascript: void (0)">hhhhh</a> 会return undefined（但不是代码直接写return undefined;）
   <a href="javascript: return undefined">hhhhh</a> 效果同上，但全局下直接写return undefiend 会报错
   <a href="undefined">hhhhh</a> 这个是字符串undefined，转成布尔值是true，会在url栏有所体现（在地址把相关的改为undefined）后跳转，false同理
   <a href="">hhhhh</a> 跳转到同一界面
   
   
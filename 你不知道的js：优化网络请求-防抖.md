#### 函数防抖就是在函数需要频繁触发情况时，只有足够空闲的时间，才执行一次。好像公交司机会等人都上车后才出站一样。
+ 场景：实时搜索(等最后一个字符输完后判定一段时间内有无输入再根据输入去请求刷新相应的显示页面)、拖拽
```
var timer = null;
function ajax() {
   console.log(e, this.value);
}

oInp.oninput = function () {
   var _self = this, _arg = arguments;
   clearTimeout(timer);
   timer = setTimeout(function () {
      ajax.apply(_self, _arg);
   }, 1000);
};
```
+ 封装：
```
function debounce(handler, delay) {
   var timer = null;
   return function () {
      var _self = this, _arg = arguments;
      clearTimeout(timer);
      timer = setTimeout(function () {
        ajax.apply(_self, _arg);
      }, delay);
   }
}

oInp.oninput = debounce(ajax, 2000);
```
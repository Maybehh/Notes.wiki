#### 针对于优化频繁使用的函数
#### 写一个test函数，这个函数返回首次调用时的new Date().getTime()时间，注意是首次（第一次调用test获取，后续就不用获取了，即把时间保存起来，并且不要进行冗余的判断，不要全局污染）
```
var test = function () {
    var t = new Date().getTime();
    test = function () {
       return t;
    }
    return test();
}
```
#### 实际应用：
```
function addEvent (dom, type, handler) {
    if(dom.addEventListener) {
        dom.addEventListener(type, handler, false);
        addEvent = function (dom, type, handler) {
           dom.addEventListener(type, handler, false);
        }
    }else {
        dom.attachEvent('on' + type, handler);
        addEvent = function (dom, type, handler) {
           dom.attachEvent('on' + type, handler);
        }
    }
}

addEvent(demo, 'click', function() {
   alert(0);
});
addEvent(demo, 'click', function() {
   alert(1);
});
addEvent(demo, 'click', function() {
   alert(2);
});
```
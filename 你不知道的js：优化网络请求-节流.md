#### 在前端开发中有一部分的用户行为会频繁地触发事件执行，而对于dom操作、资源加载等耗费性能的处理，很可能导致界面卡顿，甚至浏览器的崩溃。函数节流(throttle)和函数防抖(debounce)就是为了解决类似需求应运而生的
+ 节流：函数节流就是预定一个函数只有在大于等于执行周期时才执行，周期内调用不执行。好像水滴攒到一定重量才会落下一样
    - 场景：窗口调整、页面滚动、抢购疯狂点击
+ 恶意点击：
```
for(var i = 0; i < 1000; i++) {
   oBtn.click();
}
```
+ 节流：
```
function throttle (handler, wait) {
   var lastTime = 0;
   return function(e) {
      //arguments[0] = event
      var nowTime = new Date().getTime();
      if(nowTime - lastTime > wait) {
          handler.apply(this, arguments);
          lastTime = nowTime;
      }
}

function buy(e) {
   oDiv.innerText = parseInt(oDiv.innerText) + 1;
}
//要保证this指向和事件对象的正确
oBtn.onclick = throttle(buy, 1000);    //绑定事件后，系统会传入事件对象e，要保证事件对象e传到要执行的函数buy
```
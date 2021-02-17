### 一、封装tap单击事件
```
var startTime, startX, startY;
div.addEventListener('touchstart', function (e) {
   if(e.targetTouches.length > 1) {   //不止一根手指
        return;
   }
   startTime = Date.now();
   startX = targetTouches[0].clientX;
   startY = targetTouches[0].clientY;
});

div.addEventListener('touchend', function (e) {
   if(e.changeTouches.length > 1) {   //不止一根手指
        return;
   }
   if(Date.now() - startTime > 150) {  //判断是否长按
        return;
   }

   var endX = changeTouches[0].clientX;
   var endY = changeTouches[0].clientY;

   if(Math.abs(endX - startX) < 6 && Math.abs(endY - startY) < 6) {
       console.log('这是移动端的单击事件——tap事件');
   }
});
```
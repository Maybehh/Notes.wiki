#### 一、多物体多值链式运动框架
```
var oDivArray = document.getElementsByTagName("div");
var timer = null;
var targetObj = {     //目的样式
    width: 400px,
    height: 400px,
    opacity: 50,   //opacity：<0都是0，>1都是1
    left: 300px,
    top: 200px
}
oDivArray[0].onclick = function () {
    startMove(this, targetObj, function () {
        startMove(oDivArray[1], targetObj);
    });
}
```
+ 多物体多值链式运动框架
```
function getStyle (obj, attr) {     //封装获取属性的函数
    if(obj.currentStyle) {
        return obj.currentStyle[attr];
    }else {
        return window.getComputedStyle(obj, false)[attr];
    }
}

function startMove(obj, json, callback) {
    clearInterval(obj.timer);     //一开始是undefined
    var iSpeed, iCur;
    obj.timer = setInterval(function () {     //这个时候给obj加上了timer属性
        var bStop = true;
        for(var attr in json) {
           if(attr == "opacity") {
               iCur = parseFloat(getStyle(obj, attr)) * 100;   //获取的当前状态的计算属性的opacity是小数或0或1
           }else {
               iCur = parseInt(getStyle(obj, attr));
           }
           iSpeed = (json[attr] - iCur) / 7;     //缓冲效果
           iSpeed = iSpeed > 0 ? Math.ceil(iSpeed) : Math.floor(iSpeed);
           if(attr == "opacity") {
               obj.style.opacity = (iCur + iSpeed) / 100;
           } else {
               obj.style[attr] = iCur + iSpeed + "px";
           }
           if(iCur != json[attr]) {
               bStop = false;
           }
        }
        if(bStop) {
           clearInterval(obj.timer);
           typeof callback == "function" ? callback() : "";
        }
    }, 30);
}
```
#### 二、选项卡块根据具体选项滑动缓冲
```
<ul> 
  <li class = "nav"></li>
  <li class = "nav"></li>
  <li class = "nav"></li>
  <li class = "bg"></li>
<ul>
.nav{
  float: left;
  ....
}

var oLiArray = Array.prototype.slice.call(document.getElementsByClassName("nav"), 0);    //选项
var oBg = document.getElementsByClassName("bg")[0];    //选中的色块
oLiArray.forEach(function (ele, index) {
    ele.onmouseenter = function () {
        var newLeft = this.offsetLeft;
        startMove(oBg, newLeft);
    }
});

function startMove (obj, target) {
    clearInterval(obj.timer);
    var iSpeed = 40, a, u = 0.8;
    obj.timer = setInterval(function () {
       a = (target - obj.offsetLeft) / 8;
       iSpeed = iSpeed + a;
       iSpeed = iSpeed * 0.8; 
       if(Math.abs(iSpeed) < 1 && Math.abs(target - obj.offsetLeft) < 1) {
            clearInterval(obj.timer);
            obj.style.left = target + "px";   //可能会有偏差，因此直接设为目的位置
       } else {
            obj.style.left = obj.offsetLeft + iSpeed + "px";
       }
    }, 30);
}
```           
#### 三、重力场
```
var oDiv = document.getElementsByTagName("div")[0];
var lastX = oDiv.offsetLeft;
var lastY = oDiv.offsetTop;

oDiv.onmousedown = function (e) {
   var event = e || window.event;
   var disX = e.clientX - this.offsetLeft;
   var disY = e.clientY - this.offsetTop;
   var that = this;
   var iSpeedX = 0;
   var iSpeedY = 0;
   document.onmousemove = function (e) {
      var newLeft = e.clientX - disX;
      var newTop = e.clientY - disY;
      
      iSpeedX = newLeft - lastLX;
      iSpeedY = newTop - lastY;

      lastX = newLeft;   //根据该点上一点的距离确定速度
      lastY = newTop;
      
      that.style.left = newLeft + "px";
      that.style.top = newTop + "px";
   }
   document.onmouseup = function () {
      document.onmousemove = null;
      document.onmouseup = null;
      startMove(that, iSpeedX, iSpeedY);
   }
}

function startMove(obj, iSpeedX, iSpeedY) {
   clearInterval(obj.timer);   //避免在运动过程中又点击导致定时器出错
   var g = 6;   //加速度
   obj.timer = setInterval(function () {
      iSpeedY += g;      //其中会经过一次从负到正，这个时候的位置不一定在边界，就可以实现从上升变成下降，再加上后续的磨损速度(*0.8)，所以可以模拟出重力场
      var newLeft = obj.offsetLeft + iSpeedX;
      var newTop = obj.offsetTop + iSpeedY;
      if(newTop >= document.documentElement.clientHeight - obj.offsetHeight) {
          iSpeedY *= -1;
          iSpeedX *= 0.8;
          iSpeedY *= 0.8;
          newTop = document.documentElement.clientHeight - obj.offsetHeight;     //防止陷入屏幕边界下（出现滚动条）
      }
      if(newTop <= 0) {
          iSpeedY *= -1;
          iSpeedX *= 0.8;
          iSpeedY *= 0.8;
          newTop = 0;     //防止陷入屏幕边界上（不出现滚动条）
      }
      if(newLeft >= document.documentElement.clientWidth - obj.offsetWidth) {
          iSpeedX *= -1;
          iSpeedX *= 0.8;
          iSpeedY *= 0.8;
          newLeft = document.documentElement.clientWidth - obj.offsetWidth;     //防止陷入屏幕边界右（出现滚动条）
      }
      if(newLeft <= 0) {
          iSpeedX *= -1;
          iSpeedX *= 0.8;
          iSpeedY *= 0.8;
          newLeft = 0;     //防止陷入屏幕边界左（不出现滚动条）
      }

      if(Math.abs(iSpeedX) < 1) {
         iSpeedX = 0;     //速度太小直接置0
      }
      if(Math.abs(iSpeedY) < 1 {
         iSpeedY = 0;
      }
      if(iSpeedX == 0 && iSpeedY == 0 && newTop == document.documentElement.clientHeight - obj.offsetHeight) {
        clearInterval(obj.timer);
      }
      
      obj.style.left = newLeft + "px";
      obj.style.top = newTop + "px";
   }, 30);
}
```
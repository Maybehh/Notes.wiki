var oDivArray = document.getElementsByTagName("div");
var timer = null;
var targetObj = {     //目的样式
    width: 400px,
    height: 400px,
    opacity: 50,
    left: 300px,
    top: 200px
}
oDivArray[0].onclick = function () {
    startMove(this, targetObj, function () {
        startMove(oDivArray[1], targetObj);
    });
}

多物体多值链式运动框架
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
               iCur = parseFloat(getStyle(obj, attr)) * 100;    //为了出现0.的数据，而不是一直+1或者-1，这样就一直在0或1切换了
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

           
              
    
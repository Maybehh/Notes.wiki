```
function bindEvent(ele, wrap) {
    var X,
        Y,
        boxL,
        boxT,
        disL,
        disT,
        drag = false;

    ele.onmousedown = function (e) {
        drag = true;
        var event = e || window.event;
        X = event.clientX;
        Y = event.clientY;
        boxL = ele.offsetLeft;
        boxT = ele.offsetTop;
        disL = X - boxL;
        disT = Y - boxT;
    }
    
    wrap.onmousemove = function (e) {
        var event = e || window.event;
        if(drag) {
            ele.style.left = event.clientX - disL + 'px';
            ele.style.top = event.clientY - disT + 'px';
        }
    }
    
    ele.onmouseup = function (e) {
        drag = false;
    }
}
```
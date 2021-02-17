### 一、touch事件
+ touchstart
+ touchmove
+ touchend
+ touchcancel  //触摸意外中断时触发
### 二、事件源手指对象
+ touches：是指当前屏幕上的所有手指对象
+ targetTouches：当前元素上的手指对象
+ changedTouches：当前屏幕上变换的手指对象——从无到有，从有到无
### 三、手指对象的触摸值
+ screenX/screenY是手指的触摸点相对于屏幕左上角的坐标距离
+ clientX/clientY是相对于当前视口-移动端屏幕
+ pageX/pageY是相对于当前的页面内容
+ e.targetTouches[0].clientX
### 四、拖拽
+ 用transform: translate(...)让物体移动   
+ 绑定在document上
+ e.target判断移动的是哪个物体且设置它的transform: translate(...)
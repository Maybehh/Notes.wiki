#### 一、animate()
```
$('#demo').animate({left: 300, height: 300, width: 300}, 1000, 'swing'/'linear', function () {});   
//从当前状态变到{left: 300, height: 300, width: 300}，用时1s,  
//'swing'是运动速率，先慢后快最后慢， linear是直线（只有这两种）  
//引入jquery.easing.js后有不同速率的其他参数  
//function是回调函数，在动画结束后执行
$('#demo').animate({left: 300px}, 1000, 'swing', function () {
   $(this).animate({top: 300px}, 1000, 'swing');
})

链式执行是会一步一步执行，会等当前的执行完成（如动画会等动画完成，delay会等待相应的时间）再继续执行后续的链式
```
#### 二、stop() 不传参数默认两个都是false， 未传的参数默认是false
+ 例：
```
$('#demo').animate({left: '300px'}, 1000, 'swing').animate({top: '300px'}, 1000, 'swing');
$(document).click(function () {
   //第一个参数：是否停止后续所有运动， false：不停止，继续运动   true：停止后续运动
   //第二个参数：是否立即到达当前目标点， false：不到达 true：到达
   $('#demo').stop(false, false);   // 后续animate不停止，当前animate不到达终点，结果就是点击的时候，从点击时刻的位置往下运动300px
   $('#demo').stop(false, true);    // 后续animate不停止，当前animate到达终点，结果就是点击的时候，物块马上去往当前animate的终点，然后往下运动300px
   $('#demo').stop(true, true);     // 后续animate停止，当前animate到达终点，结果就是点击的时候，物块马上去往当前animate的终点，然后停止
   $('#demo').stop(true, false);    // 后续animate停止，当前animate不到达终点，结果就是点击的时候，物块停在点击时刻运动的位置
})
finish()停止当前运动并且达到最后运动的目标点，即直接到达所有animate后的最终点，然后停止
```
#### 三、delay()
+ $('#demo').animate({left: 300px}, 1000, 'swing').delay(3000).animate({top: 300px}, 1000, 'swing');
    - delay()只会影响后续链接的一个动作，再后续的并不会产生影响
#### 四、slideDown()滑动往下显示元素   slideUp()滑动往上隐藏元素  （效果类似于下拉表单的出现和收起）改变height
#### 五、slideToggle()切换
当前是隐藏的就会滑动往下显示元素
当前是显示的就会滑动往上隐藏元素
```
$(document).click(function () {
   $('#demo').slideToggle();
})
```
#### 六、fadeIn()和fadeOut() 淡入和淡出，参数可以传变化时间 改变opacity
#### 七、fadeToggle()
#### 八、show(1000) show('slow') show('fast') 从左上角出现和消失
+ slow大概600ms
#### 九、hide()
#### 十、toggle()：在show()和hide()之间切换
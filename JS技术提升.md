#### 一、返回当前元素相对于文档的距离
```
function getElementPosition(ele) {
   if(ele.offsetParent.nodeName == 'BODY') {
      return {
         l: ele.offsetLeft,
         t: ele.offsetTop
      }
   }else {
      return {
         l: ele.offsetLeft + getElementPosition(ele.offsetParent);
         t: ele.offsetTop + getElementPosition(ele.offsetParent);
      }
   }
}
```
#### 二、css写的顺序
+ 重排是位置，重绘是在固定位置绘制（先重排后重绘，网页渲染是先排好位置后再在每个位置进行渲染）
1. 文档流
2. 盒子属性
3. 排版
4. 装饰属性
+ [重排重绘](https://blog.csdn.net/dong281500748/article/details/113879052?utm_source=app&app_version=4.5.2)
#### 三、document获取的元素一般变量名为oXX
#### 四、button可以通过在html中的元素的id直接在js中进行事件绑定
+ 如<button id="Btn"> 在js中可以Btn.onclick = function() {} 但是不建议这么写，还是建议用获取的方式
#### 五、同一个按钮点击次数不同会有不同效果可以加锁进行标识
```
if(flag) {
   ...
   flag = false;
} else {
   ..
   flag = true;
}
```
+ 具体知识见bootstrap中文网 看v3
+ 不同设备、浏览器兼容问题见官方文档
### 一、col-xx
+ col-xx-offset-是改变margin-left
+ col-xx-push-是改变left    脱离文档流了（用的是position: relative;）
+ col-xx-pull-是改变right  脱离文档流了（用的是position: relative;）
+ 实现原理：
```
利用min-width  //bootstrap都是使用min-width
1、min-width的向上兼容问题：
@media screen and (min-width: 768px) {}
因为没有设置@media screen and (min-width: 992px) {}
则当宽度为1000px时，因为满足条件，所以会应用@media screen and (min-width: 768px) {}的样式，这就导致了比768px宽的样式全部应用@media screen and (min-width: 768px) {}样式
2、min-width的向下覆盖问题：
同正常的css一样，会逐步往下看，如果满足条件，就会覆盖前面的样式
@media screen and (min-width: 768px) {
    color: #fff;
}
@media screen and (min-width: 992px) {
    color: #000;
}
//假设宽度是1000px，则会先@media screen and (min-width: 768px) 设置为#fff，然后@media screen and (min-width: 992px) 设置为#000

在对应@media（使用min-width）里设置对应的col-xx-xx
.col-xx-xx { width: 100%; } //col-xx-xx类名样式内容就是这样
由于向上兼容问题，如果仅仅设置col-xs-xx，则不管宽度比xs大多少，都是按照col-xs-xx规则进行划分
```
+ 嵌套列
    - 如果在外层没有再包含一个container，那么嵌套列的宽度就是参照当前所在栅格
    - 如果有再嵌套一个container，那么嵌套列的宽度就是参照在bootstrap.css里设置的规则去分析
### 二、margin: 0 auto;  只有块级元素可用，脱离文档流也不可用
### 三、
+ 模块是功能（如轮播图等功能模块）
+ 组件是部件（导航栏等）
### 四、流式布局就是普通的正常排列的文档流
### 五、两类容器
1. container 
+ `>1200: 1170px`
+ 992~1200: 970px
+ 768~992: 750px
+ <768: 100%
2. container-fluid
+ 对于所有的尺寸都是100%
### 六、hidden-xx
+ 控制元素在特定尺寸的显示与否
+ 源码是
```
@media (min-width: 768px) and (max-width: 991px) {  //设置在[768, 991]区间内，因此不会有向上兼容问题
    .hidden-sm {
        display: none !important;
    }
} 
```
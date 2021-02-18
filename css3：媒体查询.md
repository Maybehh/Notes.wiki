### 一、媒体查询的引用方法有很多种：link标签 @import css3的@media
#### 1、link标签 
` <link rel="stylesheet" media="screen and (max-width: 800px)" href="index.css"/>`
+ 如果满足media="screen and (max-width: 800px)"才会使用，但css是已经加载回来了
#### 2、
+ 媒体类型(media type)：all(全部)、screen(屏幕)、print(页面打印或打印预览模式)
+ 媒体特性(media features): width(渲染区宽度)、device-width(设备宽度)...
+ media query是css3对media type的增强版，其实可以将media query看成media type(判断条件) + css(符合条件的样式规则)
```
<style>
   @media (max-width: 600px) {
       .facet_sider {
           display: none;
       }
   }
</style>
```
#### 3、常用区间
+ 超小屏幕（移动设备） <768px
+ 小屏设备 768~992px
+ 中等屏幕 992~1200px
+ 宽屏屏幕 >1200px
### 二、
#### 1、`@media screen and (max-width: 800px) and (min-width: 600px) {...}`
#### 2、`@media screen and (max-width: 800px), print and (min-width: 6in) {...}`
+ ,是或的意思  样式会应用到宽度超过800px的屏幕 或 使用至少6英寸宽的纸张的打印设备
#### 3、@media not screen and (monochrome)
要指定否定条件，可以在媒体声明中添加关键字not, 不能在单个条件前使用not，该关键字必须位于声明的开头，而且它会否定整个声明。所以上面的样式会应用于除单色屏幕外的所有设备
#### 4、媒体查询规范还提供了关键字only，它用于向早期浏览器隐藏媒体查询。类似于not，该关键字必须位于声明的开头。
+ 早期浏览器应该将以下语句  
`media="screen and (min-width: 401px) and (max-width: 600px)"`  
解释为media="screen"： 换句话说，它应该将样式规则应用于所有屏幕设备，即使它不知道媒体查询的含义。  
即不能识别and (min-width: 401px) and (max-width: 600px)
+ 无法识别媒体查询的浏览器要求获得逗号分割的媒体类型列表，规范要求，它们应该在第一个不是连字符的非数字字母字符之前截断每个值。所以，早期浏览器应该将上面的示例解释为：media="only"  因为没有only这样的媒体类型，所以样式表被忽略。
+ 早期浏览器不能识别媒体查询后的css属性，因此不能做到限制，因此加上only兼容早期浏览器使该样式无效
### 三、device-width/height: 是设备的宽度（如电脑手机的宽度 不是浏览器的宽度）
+ width/height：使用documentElement.clientWidth/Height即viewport的值
+ min-device-width/max-device-width
+ min-width/max-width 指当前可视区域的宽度
+ 在浏览器窗口缩放时，因为设备宽度没变，因此样式不会变
### 四、响应式布局
+ 在css中写入 @meida来实现不同尺寸的不同样式
+ 使用rem、em、百分比
+ rem: 是对根标签（html等）的font-size
+ em: 是对父元素的font-size
+ @media 写在后面的条件、包含的 同样会执行或覆盖前面的，因此要注意顺序，内部也要注意写覆盖
+ max-width: 从大到小写
+ min-width: 从小到大写
+ 网站写footer时，一般图片位置要写文字说明，然后再通过text-indent: -1000px; 进行缩进隐藏文字，便于知道每个位置应该放什么图标，便于维护
### 五、amazeui框架
### 六、framework框架
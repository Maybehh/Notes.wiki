#### 一、document 对象也是 window 对象属性：window.document.getElementById("header"); 见js bom 1-8
#### 二、确定浏览器窗口的尺寸（可视化大小）见js bom 19
+ 封装兼容性方法，返回浏览器视口尺寸 见js bom 35
#### 三、window.location 见js bom 95
#### 四、弹出框 见JS bom 147
#### 五、setTimeout() 和 setInterval() 都属于 HTML DOM Window 对象的方法
#### 六、cookie 见 JS bom 192-237
+ [链接地址](https://www.jb51.net/article/86598.htm)
#### 七、width之类的属性
+ window.innerHeight/Width 见 JS bom 19
+ screen.availWidth/Height等 见 JS bom 79
+ window.pageXOffset/pageYOffset 见 JS bom 239（这里面写的可能是错的）  mdn解释具体指向的距离
+ element.getBoundingClientRect()等  见 JS bom 260
+ 给行内元素设置border-box无效
+ 多行文本的跨行且有padding-left，则行内元素的width是从行内文本的第一个字符开始到第一行的padding-right前面（也就是内容区，每一行都有padding-top/bottom，但只有第一个字符前和最后一个字符后才有padding-left/right），其它行的因为没有padding-left所以内容会显示在padding里，但实际并不是存在于padding中，而是因为浏览器为了显示一个元素的各个区域，只好这么显示而已，height是包含文本的上下边界（有设置上line-height也会包裹，但是第一行上顶部和最后一行下底部是没有多包裹的，是紧贴文字的）
+ 多行文本的整个行内元素的盒子就是在上一条内容区的情况下，往外加上padding和border
+ 行内元素设置line-height，宽高仍然是由内容撑开，是紧贴文字的上下边界的，因此在单行的情况下，宽高不变，文字在每一行中会垂直居中，但是在多行的情况下，元素的高度就被撑的很大，由文本的第一行紧贴文字的上边到文本的最后一行紧贴文字的下边（第一行文字上顶部和最后一行文字下底部的line-height是没有被height包裹的）
+ element.offsetLeft等 见 JS bom 264
#### 八、查询计算样式 见 JS bom 332-361 374-375
#### 九、domTree 见JS bom 383-395
#### 十、方块运动 见JS bom 363
#### 十一、模拟position:fixed 见JS bom 377
#### 一、css中有一条规则，要求关闭text-decoration，而使用边框来建立链接的下划线。（对图片来说，即图片的下划线是由边框设置上的而不是text-decoration）  
因此，在<a>中取消图片链接（图片链接的效果是有边框）的链接样式是用border: none;
#### 二、post和get见Head First HTML AND CSS 第2版的679页
#### 三、属性百分数的根据
+ text-indent：根据父元素的宽度
+ font-size：根据父元素的font-size
+ vertical-align: 根据本元素的line-height
+ 其他属性的都是根据自己的font-size属性的值来百分比
+ 上下外边距是根据父元素的width而不是height（见css权威指南221页）
#### 四、继承一般都是继承计算值
+ line-height: 1; 继承的就是1而不是计算值，继承的元素（即当前元素）的line-height是根据自己的font-size缩放的（1就是一样大小缩放）
#### 五、css中只在值包含空格时使用引号来包围值
#### 六、不带margin叫盒子，带外边距的叫盒子模型，求盒子宽高是不带外边距的
#### 七、凡是带有inline都有文字特性
#### 八、选择器权重  css knowledge 74
#### 九、background-position css knowledge 101
#### 十、text-indent css knowledge 157
#### 十一、text-align css knowledge 165
#### 十二、white-space css knowledge 187
#### 十三、line-height css knowledge 198
#### 十四、行框、行内框等
#### 十五、谷歌body的margin是8px，font-size是14px，ie这两项和谷歌一样
#### 十六、rem、px、em各大浏览器（但可能有版本问题）现在都认识
#### 十七、font属性的少用的值见css knowledge 282
#### 十八、链接伪类:link等见css knowledge 304
#### 十九、怪异模式下的width见css knowledge 438
#### 二十、内外边距%都是相对于父元素的width，top、bottom是父元素height，left、right是父元素width
#### 二十一、clip属性见css knowledge 638
#### 二十二、vertical-align见css knowledge 644
#### 二十三、行内元素
+ 设置宽高无效，宽高仍是由内容撑开的，通过js获取的仍然是实际的宽高而不是设定的宽高
+ padding可以设置，也会有效果
    - 上下padding：顶不开元素，上下padding变化时行内元素内容区的垂直位置保持不变，仅仅是增加了上下padding，上下padding超出部分会和其他元素重叠，且不会覆盖其他元素，而是被其他元素覆盖
    - 左右padding：顶得开元素，左右padding变化时行内元素内容区水平位置会变
+ margin
    - 上下margin设置无效，不会出现上下margin
    - 左右margin设置有效，顶得开元素，左右margin变化时行内元素内容区水平位置会变
#### 二十四、块级元素
+ 满足 子块级元素的外边距+边框+内边距+内容区=父元素的内容区 这一公式
+ 默认情况下不设padding和margin和border，值都是auto，在这种情况下auto就是0，内容区宽度占满父元素内容区
+ 设置宽高有效，但此时因为需要满足公式，在这种情况下，边框和内边距仍然是0，外边距会占满父元素内容区的剩余空间
+ 设置了宽高和padding，但此时因为需要满足公式，在这种情况下，边框仍然是0，外边距会占满父元素内容区的剩余空间
+ 设置了宽高和padding和border，但此时因为需要满足公式，在这种情况下，外边距会占满父元素内容区的剩余空间
+ 设置了宽高和padding和border和margin，但此时因为需要满足公式，在这种情况下，右外边距会占满父元素内容区的剩余空间
+ 设置了padding，但此时因为需要满足公式，在这种情况下，外边距边框为0，宽度会占满父元素内容区的剩余空间
+ 当宽度没有设置，就会让宽度去填充父元素的内容区的剩余空间，宽度设定了，就会让外边距去填充父元素内容区的剩余空间
#### 二十五、块级内联元素
+ 宽高默认由内容撑开
+ 可设置宽高、padding、margin、border，会正常生效
#### 二十六、绝对定位、固定定位、浮动脱离文档流，相对定位没有脱离文档流，因为它原本在文档流的位置仍然存在，不会被其他元素补充
#### 二十七、绝对定位的元素的位置相对于最近的已定位(除static外的所有，fixed、absolute、relative、sticky等)祖先元素，如果元素没有已定位的祖先元素，那么它的位置相对于最初的包含块
+ 根据用户代理的不同，最初的包含块可能是画布或 HTML 元素
+ 谷歌中最初的包含块是画布（不是html，即浏览器的地址栏下面）
+ 定位设置的距离（top等）是绝对定位元素的最外界（margin）与参照的定位元素的最外界（border）之间的距离
#### 二十八、设置定位后的元素变化
+ absolute：行内块级
+ fixed：行内块级
+ relative：保持原来的类型不变
+ sticky：关于sticky见w3c，保持原来的类型不变
#### 二十九、浮动
+ 设置为浮动后为块级内联元素
+ 浮动的边界是浮动元素的最外界(margin)碰到包裹浮动元素的父元素的最里界（content）
+ 定位元素会始终覆盖在浮动元素上
+ 左右都清除浮动的元素的上边框会紧靠浮动元素的外边距
+ 两个都float: left;的紧靠的浮动元素：靠右的浮动元素的左外边距碰到靠左的浮动元素的右外边距就停
#### 三十、不管是absolute还是relative，默认覆盖顺序是按照在文档中书写的顺序，后写覆盖先写的
```
    <div style="position: relative; background-color: red;">
        <div id="div1">div1</div>
        <div id="div2">div2</div>
        <div id="div3">div3</div>
    </div>
    #div1 {
        position: absolute;
        background-color: rgb(100, 151, 134);
        top:0;
        width: 100px;
        height: 100px;
    }
    #div2 {
        position: relative;
        background-color: blueviolet;
        width: 50px;
        height: 50px;
        top: 0;
    }
    #div3 {
        position: absolute;
        background-color: coral;
        top: 0;
        width: 25px;
        height: 25px;
    }
    //结果是3覆盖2覆盖1
```
+ 当父元素设置为opacity: 0或者display: none或visibility: hidden时，所有子元素都不可见，包括已定位的子元素
#### 三十一、z-index
+ 每个元素层叠顺序由所属的层叠上下文和元素本身的层叠级别决定（每个元素仅属于一个层叠上下文）
+ 同一层叠上下文
    - 层叠级别大的显示在上面，级别小的显示在下面
    - 层叠级别相同的两个元素，依据它们在HTML文档流中的顺序，写在后面的会覆盖写在前面的
+ 不同层叠上下文
    - 元素的显示顺序依据祖先的层叠顺序来决定，与自身的层叠级别无关
+ 是否生成新的堆叠上下文
    - auto的情况下，除非是根元素，否则不会生成新的堆叠上下文（即没设置z-index默认情况下）
    - 数值（包括0）：生成一个新的堆叠上下文
+ 可能的值
    - auto	默认。堆叠顺序与父元素相等。
    - number	设置元素的堆叠顺序。
    - inherit	规定应该从父元素继承 z-index 属性的值。
        - 看从父元素继承过来的z-index，父元素没设置或不是定位元素，继承过来的是auto（ie 6 7 中是0），设置了具体的数值（包括0），继承过来的就是具体的数值
+ 设置为-1可以变到非定位元素的后面
+ z-index值相同按照在文档中的书写顺序进行位置覆盖
+ 可以变到父元素的后面，设置-1等负数就可以（当元素的层叠上下文不是父元素时，这时父元素就像在当前层叠上下文中的非定位元素）
+ ie 6 7定位元素未设置z-index是0，其他浏览器默认是auto
+ 可以认为未定位元素的层级的是0
+ 同一层级中，定位元素永远覆盖未定位元素
+ 当定位元素没有设置z-index时，默认为auto，此时的堆叠顺序覆盖在未定位元素上，不参与z-index的比较（可以把未设置z-index定位元素看成与未定位元素同一层级，但是会覆盖在未定位元素上），默认值是0参与比较
    - 如当未设置z-index定位元素div2覆盖在未定位元素div3上时，有设置z-index定位元素div1，当z-index是1时，顺序是div1覆盖div2覆盖div3，当z-index是-1时，顺序是div2覆盖div3覆盖div1，当z-index是0时，相当于与未定位元素在同一层级，未定位元素被定位元素覆盖，定位元素之间的顺序按照文档中的书写顺序覆盖，顺序是div2覆盖div1覆盖div3
    ```
    <div style="position: relative; background-color: red;">
        <div id="div1">div1</div>
        <div id="div2">div2</div>
        <div id="div3">div3</div>
    </div>
    ```
+ 其他规则见css knowledge 658
+ 层叠上下文在最底层
+ 其他具体内容见csdn收藏 彻底搞懂CSS层叠上下文、层叠等级、层叠顺序。。。（IT新时代），里面有具体的各种类型元素的层叠顺序图以及css3对层叠顺序的影响
#### 三十二、ID 属性不允许有以空格分隔的词列表
+ id属性只能有一个属性值，中间有空格会被认为是该属性值的一部分，而不是分隔词列表
+ 写了不会报错
```
<style>
        div {
            width: 100px;
            height: 100px;
        }
        #container1 {
            background-color: olivedrab;
        }
        #container2 {
            background-color: orangered;
        }
        #container1#container2 {
            background-color: palegreen;
        }
        //样式全部设置不上
</style>
<body>
<div id="container1 container2"></div>   //这样子写相当于这个div的id是“container1 container2”这一个字符串
<script>
    console.log(document.getElementById('container1'))  //null
    console.log(document.getElementById('container2'))  //null
    console.log(document.getElementById('container1 container2'))  //获取到div了
</script>
</body>
```
#### 三十三、伪类见css knowledge 801
#### 三十四、max-height等见css knowledge 921
#### 三十五、ie的opacity写法：filter: alpha(opacity=100)
#### 三十六、行内元素可以使用line-height
+ 一个span元素的内容较多，放到多行显示，则line-height就是span的行高，在这里会体现成每一行的行高
+ line-height和padding等互不干扰
#### 三十七、vertical-align仅适用于行内元素或者行内块级元素
#### 三十八、line-height和vertical-align的关系和相关案例
+ [链接地址](https://www.zhangxinxu.com/wordpress/?p=4925)
#### 三十九、css计数器
+ [链接地址](https://blog.csdn.net/weixin_45761317/article/details/103865207?utm_source=app&app_version=4.5)
#### 四十、contain boxes、content boxes、inline boxes、line boxes
#### 四十一、当宽高限定后，如果有溢出的文字，只会在高度上溢出，宽度的限定范围内是不会有任何溢出的
#### 四十二、overflow: hidden; 是对溢出border的内容裁剪
#### 四十三、padding只可以加样式（包括背景图片）不能加内容（内容是加在内容区的）
#### 四十四、网速不好时会舍弃css和js，优先加载html,好的企业会做到只有html时也能把功能完善（如没有图片就用文字代替等手法）
+ 当淘宝网的淘宝logo不能加载图片的样式（没有css时），就会显示出在html中的文字，还是可以点击的（见css knowledge 1205）
#### 四十五、居中
+ 定位：top....
+ translate
+ text-align
+ vertical-align
+ margin
+ display: inline-block、inline、block、table-cell
+ 见css knowledge 1240
#### 四十六、文本对齐 见css knowledge 1293
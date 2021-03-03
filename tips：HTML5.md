#### 一、html5新增的元素都是块级元素
#### 二、自定义元素
```
<script>document.createElement("myHero")</script>
//这一句仅适用于IE(IE需要，其他的直接写<myHero>）

//给自定义元素设置样
<style>
  myHero {
    display: block;
    background-color: #ddd;
    padding: 50px;
    font-size: 30px;
  } 
</style> 

<myHero>My First Hero</myHero>
```
上述方案可用于所有新的 HTML5 元素，但是：
注意：Internet Explorer 8 以及更早的版本，不允许对未知元素添加样式
幸运的是，Sjoerd Visscher 创造了 "HTML5 Enabling JavaScript", "the shiv"：
```
<!--[if lt IE 9]>
  <script src="http://html5shiv.googlecode.com/svn/trunk/html5.js"></script>
<![endif]-->
```
以上代码是一段注释，但是 IE9 的早期版本会读取它（并理解它）

+ 完整的 Shiv 解决方案
    ```
    <!DOCTYPE html>
    <html>
    <head>
        <title>Styling HTML5</title>
        <!--[if lt IE 9]>
        <script src="http://html5shiv.googlecode.com/svn/trunk/html5.js"></script>
        <![endif]-->
    </head>
    <body>
    <h1>My First Article</h1>
    <article>
    London is the capital city of England. 
    It is the most populous city in the United Kingdom, 
    with a metropolitan area of over 13 million inhabitants.
    </article>
    </body>
    </html>
    引用 shiv 代码的链接必须位于 <head> 元素中，因为 Internet Explorer 需要在读取之前认识所有新元素
    ```
#### 三、请始终定义图像尺寸，这样做会减少闪烁，因为浏览器会在图像加载之前为图像预留空间
#### 四、注释
+ 短注释应该在单行中书写，并在 <!-- 之后增加一个空格，在 <!-- 之前增加一个空格：
`<!-- This is a comment -->`
+ 长注释，跨越多行，应该通过 <!-- 和 --> 在独立的行中书写：
    ```
    <!-- 
      This is a long comment example. This is a long comment example. This is a long comment example.
      This is a long comment example. This is a long comment example. This is a long comment example.
    -->
    ```
+ 长注释更易观察，如果它们被缩进两个空格的话
#### 五、html编码：&;这种格式
+ 标签的<>可以用`&lt;&gt;`代替
#### 六、排序
+ 英文排序超过Z就用AA
+ start属性写第几个就可以了，都写阿拉伯，从117开始就写start="117"（不管是英文还是罗马还是阿拉伯数字格式）
#### 七、辅助应用程序（helper application）是可由浏览器启动的程序。辅助应用程序也称为插件
+ 辅助程序是使用 <object> 标签来加载的
+ 具体见HTML knowledge2 媒体
#### 八、embed
+ `<embed>` 标签定义外部（非 HTML）内容的容器。（这是一个 HTML5 标签，在 HTML4 中是非法的，但是所有浏览器中都有效）
`<embed height="100" width="100" src="song.mp3" />`
#### 九、object
+ `<object>`标签也可以定义外部（非 HTML）内容的容器
`<object height="100" width="100" data="song.mp3"></object>`
+ 如果未显示 object 元素，就会执行位于 <object> 和 </object> 之间的代码。通过这种方式，我们能够嵌套多个 object 元素（每个对应一个浏览器）
+ 不要对图像使用 <object> 标签，请使用 <img> 标签代替
+ archive 属性的值是一个用引号括起来的 URL 列表，其中每个 URL 都指向一个在显示或执行对象之前浏览器需要加载的档案文件
#### 十、audio的preload属性规定是否在页面加载后载入音频,如果设置了 autoplay 属性，则忽略该属性
`<audio preload="load" />`
+ auto  当页面加载后载入整个音频
+ meta  当页面加载后只载入元数据
+ none  当页面加载后不载入音频
+ 应用场景是当网页有很多视频或音频，设置preload可以控制在页面解析到后，是否加载视频（是否下载视频信息）视频或音频位置会有一个按钮，按下根据指定值会有具体的表现：
    - auto：解析后就立即加载视频资源，用户按下播放按钮就立即可以直接播放（当然视频信息得加载回来了，可以播放到已加载的视频内容），而不是等点击后再去加载视频
    - meta：解析后只加载元信息，点击播放后需要加载主体视频信息
    - none：解析后不加载任何信息，等点击后再去加载
+ 平时直接引用没有设置preload属性的都是解析后就去下载资源，autoplay也是解析后就直接加载资源
#### 十一、`<source>`的media属性
+ 可能的运算符：
    - and 规定 AND 运算符
    - not 规定 NOT 运算符
    - ,	规定 OR 运算符
+ orientation规定目标显示器/纸张的方向，可能的值："portrait" 或 "landscape"。  
  例子：`media="all and (orientation: landscape)"`
+ aspect-ratio规定目标显示区域的宽度/高度比
+ device-aspect-ratio	规定目标显示器/纸张的 device-width/device-height 比率
+ color-index规定目标显示器可以处理的颜色数
+ monochrome规定单色帧缓冲中的 bits/pixel（位/像素）
+ resolution	规定目标显示器/纸张的像素密度 (dpi 或 dpcm)
+ scan	规定电视显示器的扫描方式。可能的值："progressive" 和 "interlace"
+ grid 规定输出设备是网格还是位图。可能的值："1" 为网格，否则为 "0"  
  例子格式：`media="handheld and (grid:0)"`
+ 任何浏览器都不支持 <source> 标签的 media 属性
#### 十二、最好的 HTML音频 解决方法
```
<audio controls="controls" height="100" width="100">
    <source src="song.mp3" type="audio/mp3" />
    <source src="song.ogg" type="audio/ogg" />
    <embed height="100" width="100" src="song.mp3" />
</audio
```
上面的例子使用了两个不同的音频格式。HTML5 <audio> 元素会尝试以 mp3 或 ogg 来播放音频。如果失败，代码将回退尝试 <embed> 元素
#### 十三、雅虎——最简单的播放
```
<a href="song.mp3">Play Sound</a>
<script type="text/javascript" src="http://mediaplayer.yahoo.com/js"></script>
```
雅虎媒体播放器为您的用户提供的是一个小型的播放按钮，而不是完整的播放器。不过，当您点击该按钮，会弹出完整的播放器。  
请注意，这个播放器始终停靠在窗框底部。只需点击它，就可将其滑出
#### 十四、使用 getCurrentPosition() 方法来获得用户的位置
若成功，则 getCurrentPosition() 方法返回对象。始终会返回 latitude、longitude 以及 accuracy 属性。如果可用，则会返回其他下面的属性
+ coords.latitude	十进制数的纬度
+ coords.longitude	十进制数的经度
+ coords.accuracy	位置精度
+ coords.altitude	海拔，海平面以上以米计
+ coords.altitudeAccuracy	位置的海拔精度
+ coords.heading	方向，从正北开始以度计
+ coords.speed	速度，以米/每秒计
+ timestamp	响应的日期/时间
+ 具体见HTML knowledge2 媒体 213行
+ 其他相关东西见HTML knowledge2 媒体 213-243
#### 十五、拖放见HTML knowledge2 媒体 245
#### 十六、存储见HTML knowledge2 媒体 281
#### 十七、web worker见HTML knowledge2 媒体 378 w3c
+ `typeof worker`  结果是function
+ 变量不一定要undefined才能new Worker
```
var w = 123;
w = new Worker()
是成功的
```
+ 可以把同一个变量重新定义一个worker，两个worker都会生效
+ 取消worker的唯一路径是terminate()，设置为w=undefined仍然存在且继续运行
+ 在new Worker指定的js中全部报错，xxx is not defined
```
console.log(document)
console.log(window)
console.log(parent)
```
#### 十八、data-*自定义属性具体见HTML knowledge2 媒体 436
#### 十九、sessionStorage 方法针对一个 session 进行数据存储。当用户关闭浏览器窗口后，数据会被删除（刷新不会删除数据）
#### 二十、output见HTML knowledge 494
#### 二十一、datalist见HTML knowledge 515
#### 二十二、rect()
+ rect()是在当前路径下的，不会开启新路径
+ rect(x, y, dx, dy)结束后，回到(x, y)位置，即矩形的起始位置
+ rect()前若已有点位置（上一条线的终点或上一个rect()矩形起点），则点位置和该矩形起点(x, y)之间是没有连线的
#### 二十三、beginPath()
+ beginPath()只是开启新路径，清空路径列表而已，并不会给定起点（更不会把上一路径列表的最后一个点作为起点）
+ moveTo移动到一个点(与上一个点之间没有连线，作为第一个点时与画布原点是不会有连线的)
+ lineTo(x, y)在该路径下不存在上一个点的情况下（即一上来就lineTo），相当于moveTo移动到指定点(x, y)（与画布原点是不会有连线的)
#### 二十四、strokeRect()和fillRect()
+ x, y, dx, dy
+ 这两个方法同样不会开启新路径
+ 这两个方法只是移笔到x，y，画一个矩形，画完后回到画之前的点位置（上一条线或rect()的终点，而不是该矩形的起点x, y），如果没有上一个点位置，则画完矩形后当前路径下还是没有点位置，如果接着使用lineTo就相当于moveTo
+ 不会有线把上一条线或rect()的终点和x, y连接
+ 画完后，下个子路径的起点是上一条线或rect()的终点
#### 二十五、closePath()
+ 不会开启新的路径
+ 在当前点连接到路径起点，只要stroke()就会画出来
#### 二十六、渐变
+ 设置渐变后，相当于画布上的背景色就是根据渐变来的了，只是路径还没有选择使用
+ 
   ```
   var g = ctx.createLinearGradient(10, 10, 50, 50)
   g.addColorStop(0, 'red')
   g.addColorStop(1, 'blue')
   ```
    - 画布上(10, 10)到(50, 50)之间的颜色是红色到蓝色的渐变，(10, 10)之前的颜色是红色，(50, 50)之后的颜色是蓝色
+ 当后续路径设置了绘制颜色为该渐变时，根据路径位置渲染所在位置的画布的颜色
+ shadowColor的值仅可以是字符串，因此不能使用渐变
+ stroke或fill想要使用渐变，就必须设置strokeStyle和fillStyle，不设置或设置成其他的就会按照默认或所设置的去渲染
#### 二十七、shadowOffset不管坐标系的变化，只认元素
+ 当坐标系通过scale反转后，shadowOffset还是不变，正数就是在元素的右下，负数就是在元素的左上，注意这里的位置是不管元素的左右手是怎么变化的，见下面的案例
+ 如：
    ```
    canvas {
        border: 1px solid red;
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        margin: auto;
    }
            
    <canvas height="200" width="200" id="canvas"></canvas>
    
    var ctx = canvas.getContext('2d');
    var g = ctx.createLinearGradient(0, 0, 100, 100)
    g.addColorStop(0, 'red')
    g.addColorStop(0.5, 'blue')
    ctx.translate(100, 100)
    // ctx.scale(-1, 1)
    ctx.shadowOffsetX = 10;
    ctx.shadowColor = 'red'
    ctx.fillStyle = g
    ctx.fillRect(0, 0, 50, 50)
    ```
    - ctx.scale(-1, 1)是注释的情况下，画布情况是这样的：
    画布在页面中的位置不变，画布的坐标系原点变成（100，100），即画布中心点，从(0,0)画一个50*50的矩形，画布中（0，0）位置是红色，（100，100）位置是蓝色，（0，0）到（100，100）之间是渐变，（100，100）之后全是蓝色，此时shadow在（10，0）（110，0）（10，100）（110，100）区域内
    - ctx.scale(-1, 1)生效，画布的情况是这样的：
    画布在页面中的位置不变，画布的坐标系原点变成（100，100），即画布中心点，但此时画布的x轴正方向水平指向左边，y轴正方向仍然向下，画布中（0，0）位置是红色，（100，100）位置是蓝色，（0，0）到（100，100）之间是渐变，（100，100）之后全是蓝色，此时shadow在（90，0）（-10，0）（90，100）（-10，100）区域内
+ 可以理解成先画完元素后，最后再画shadow，此时shadow不管坐标系的正负向位置，值负的指向左上，正的指向右下
#### 二十八、填充规则
+ [链接地址](https://www.cnblogs.com/ssen/p/9767957.html)
+ 见canvas knowledge 515
#### 二十九、文字fillText()见canvas knowledge 234
#### 三十、获取页面内的图片可以使用document.images集合
#### 三十一、base64编码的图片缺点
+ 图像没法缓存
+ url有可能过长
#### 三十二、mozImageSmoothingEnabled 见 canvas knowledge 300
#### 三十三、scale原理见 canvas knowledge 322
#### 三十四、transform见 canvas knowledge 329
#### 三十五、clip见 canvas knowledge 380
#### 三十六、requestAnimationFrame见canvas knowledge 396
#### 三十七、save()的是画布的状态，不包括画布上所已绘制上去的路径
+ 当restore()时，当前画布的状态变成之前save()的，然后以这个状态继续进行绘制，其他的画布上已有的图案等之类的是不会有变化的
+ 当栈中没有内容时，restore()写了不会报错，只是保持当前画布状态
#### 三十八、textContent与innerText
+ textContent只是简单地把所有的文本拼接在一行后返回(获取html文档里写的内容的文本)
+ innerText返回的文本考虑样式以及在html中的格式特性(获取html中最终的显示效果)
    - `<div id="ggg">nih<p>sdskndks</p><span display="none">....</span></div>`  
    返回的内容是
    ```
    nih
    sdskndks
    //因为p是块级元素，因此其中的文本要独占一行，因为...被设置了display:none，因此不显示，无法获取到
    
    而textContent返回的是nihsdskndks...
    ```
+ 当对元素的innerText和textContent设置时，都是清空元素原有的子节点，最终结果元素内只剩下设置的文本节点
#### 三十九、ImageData对象见canvas knowledge 429
#### 四十、toDataURL见canvas knowledge 479
#### 四十一、命中检测见canvas knowledge 510    mdn
#### 四十二、canvas中大部分的值都是不带单位的，不是具体的像素值，他们都是参照画布的比例大小所设定的
canvas knowledge 最后一行
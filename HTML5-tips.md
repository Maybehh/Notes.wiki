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
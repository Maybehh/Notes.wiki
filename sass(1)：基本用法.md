### 一、CSS预处理工具
+ 对前置文件编译解析成css
+ less
+ sass
+ stylus
### 二、.sass和.scss
+ .sass
    - 没有{}
+ .scss
    - 有{}
### 三、sass
+ 嵌套规则
+ 变量规则
+ 条件逻辑
### 四、安装
+ 使用Ruby安装sass
### 五、使用
#### 1、变量
+ $开头
+ !default
```
1、
$color: #000 !default;
$color: #fff;

2、
$color: #fff;
$color: #000 !default;

以上两种情况下的$color的值均为#fff
即有!default的情况下，再次进行赋值，不管与!default前后位置，都会覆盖!default
```
+ 可用字符串
    - less中也可用字符串
    - less中无法拼接字符串
    - less中可以不加引号
```
$str: 'hello.jpg';
$strNoQuote: abc;    //不加引号也可以
.div1 {
   background-image: url('./img/' + $str);
}
.div1 {
   background-image: url('./img/' + $strNoQuote);
}
```
+ 插值变量#{}
```
div1 {
   background-image: url('./img/#{$strNoQuote}');
}

$class: '.div';   //有.#等其他符号得加引号
$styleKey: 'width';
//作属性名和css选择器必须加#{}
//属性值可加可不加#{}
#{$class} {
    #{$styleKey}: $width
}

$styleKey: 'idth';
#{$class} {
    w#{$styleKey}: $width  //同样得加#{}
}
```
### 六、变量作用域
+ sass内变量没有提升
#### 1、可在内部定义变量
```
.div {
    $styleKey: 100px;
    width: $styleKey;
}
```
#### 2、内部定义的变量只有在当前选择器内可以被访问到
```
.div {  //即使外部有全局$styleKey，这里还是会引用内部定义的
    $styleKey: 100px;
    width: $styleKey;
}

.div2 {
    width: $styleKey;   //访问不到
}
```
#### 3、
```
$px: 100px;   //全局
$px: $px / 2;  //全局
.div {
    $px: $px / 2;   //声明一个局部$px，其值是全局$px / 2
    width: $px;   //用局部$px
}

p {
    width: $px;
}
结果是
.div {
  width: 25px;
}

p {
  width: 50px;
}
```
#### 4、@import
+ 在scss中@import可不加后缀，会默认引入scss后缀的文件
+ 以下四种情况的@import到scss中不会以scss的语法解析后编译，而是保留其原有的css语法（其他情况不是sass或scss文件的话尝试找到文件名.sass或.scss的文件后import）
    - @import 'foo.css';   //css文件
    - @import 'http://foo.com/bar';   //文件名以http://开头
    - @import 'foo' screen;   //媒体查询
    - @import url(foo);   //url()
    - 即以上四种情况还是会在编译生成的css文件中@import，而不像less或scss文件会被解析后变成样式写在该scss文件中后再一起编译
+ sass会把import变成css样式内容后再转换成css，因此生成的css文件中就不会有@import，就不会去请求less或scss文件等，提高响应速度（这种情况仅仅是对导入scss文件或less文件来说，如果导入的是css文件，则在生成的css文件中还是会有@import url(....css)）
+ 部分文件partials
    - 以_开头的sass文件不会被单独编译生成css文件
    - @import的时候可以去掉后缀和_引入
    ```
    引入_base.scss
    @import 'base';  //假设有base.scss文件的话，就引入base.scss文件而不引入_base.scss
    ```
    - 注意import位置，假设有相同的变量，则后写的覆盖先写的
    ```
    @import 'base';   //base.scss中有$color: #000;
    $color: #fff;
    这个时候$color: #fff;

    $color: #fff;
    @import 'base';   //base.scss中有$color: #000;
    这个时候$color: #000;
    ```
    - 设置为!default
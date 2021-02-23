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
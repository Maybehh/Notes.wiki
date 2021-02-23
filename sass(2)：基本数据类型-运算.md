### 一、数组类型
```
$list: (200px, 300px, 2, '#fff');

.div {
    width: nth($list, 1);  //数组下标是从1开始的，最后是$list数组中的第一个值200px
}

.div {
    zoom: index($list, '#fff');  //返回'#fff'在$list中的索引，结果是4
}
```
### 二、map类型
```
$map: (top: 1px, left: 2px, bottom: 3px, right: 4px);

.div {
    top: map-get($map, top);
}

.div {
    @each $key, $value in $map {
        #{$key}: $value
    }
}
结果是
.div {
  top: 1px;
  left: 2px;
  bottom: 3px;
  right: 4px;
}
```
### 三、运算
+ 加减乘除：
```
$num1: 100px;
$num2: 200px;
$width: $num1 + $num2;

.div {
   width: $width;   //300px
}

.div {
    $num: 100;
    font: 10px + 8;
    font: 10px - 8px;
    font: 10px - 8;
    font: 10px / 8px;
    font: 10px / 8;
    font: (10px / 8px);
    font: (10px / 8);
    font: 10px * 8;
    font: (10px * 8);
    font: $width / 2;
    font: $width / $num1;
    font: $width / $num;
    margin-left: (5px + 8px / 2);
}
结果是
.div {
  font: 18px;
  font: 2px;
  font: 2px;
  font: 10px / 8px;
  font: 10px / 8;
  font: 1.25;
  font: 1.25px;
  font: 80px;
  font: 80px;
  font: 150px;
  font: 3;
  font: 3px;
  margin-left: 9px;
}
```
+ 颜色运算
```
$color1: #010203;
$color2: #f20304;
$color3: #a69e61;

div {
    color: $color1 + $color2;
}

p {
    color: $color2 + $color3;
}

h1 {
    color: mix($color1, $color2);
}

h2 {
    color: red($color2)  //获取红色的值
}

h3 {
    color: green($color2)
}

h4 {
    color: rgb(red($color1), green($color2), blue($color3))
}
结果是
div {
  color: #f30507;
}

p {
  color: #ffa165;
}

h1 {
  color: #7a0304;
}

h2 {
  color: 242;
}

h3 {
  color: 3;
}

h4 {
  color: #010361;
}
```
### 四、mixin
```
@mixin helloMixin {
    display: inline;

    font: {
        size: 20px;
        weight: 500;
    };

    color: red;
    @include helloMixin2(green, 10px)
}

@mixin helloMixin2($color, $padding) {
    padding: $padding;
    color: $color;
}

.div {
    @include helloMixin;
}
结果是
.div {
  display: inline;
  font-size: 20px;
  font-weight: 500;
  color: red;
  padding: 10px;
  color: green;
}
```
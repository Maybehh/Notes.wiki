### 一、number函数
#### 1、percentage($number)：转换成百分比
#### 2、round($number)：四舍五入为最接近的整数
#### 3、ceil($number)：向上舍入为最近的整数
#### 4、floor($number)：向下舍入为最近的整数
#### 5、abs($number)：绝对值
#### 6、min($number...)：最小值
#### 7、max($number...)：最大值
#### 8、random()：随机数
+ 不传参默认是从(0, 1]抽取随机小数
+ random(num)是从(0, num]的随机整数，num必须是整数
#### 9、实例
```
$numberPercent: 7;
$numberRound: 25.9;
$abs: -3;
$number1: 6;
$number2: -6;

.div {
    zoom: percentage($numberPercent);
    zoom: round($numberRound);
    zoom: ceil($numberRound);
    zoom: floor($numberRound);
    zoom: abs($abs);
    zoom: min($number1, $number2);
    zoom: max($number1, $number2);
    zoom: random();
    zoom: random(10);
    zoom: random(100);
}
结果是
.div {
  zoom: 700%;
  zoom: 26;
  zoom: 26;
  zoom: 25;
  zoom: 3;
  zoom: -6;
  zoom: 6;
  zoom: 0.45969;
  zoom: 1;
  zoom: 66;
}
```
### 二、数组函数
+ 当数组中只有2个元素时，元素之间可能没有，而是空格
#### 1、length($number)：获取数组长度
#### 2、nth($list, $n)：获取指定下标的元素，下标从1开始
#### 3、set-nth($list, $n, $value)：替换指定下标的元素
#### 4、join($list1, $list2, [$separator])：拼接数组
+ 只能拼接一个
+ 参数可以只是元素，不一定非是数组
#### 5、append($list, $val, [$separator])：从数组尾部添加元素
+ 当被添加的元素是数组时，会一个一个添加到数组中，而不是把整个数组添加到数组中
#### 6、index($list, $value)：返回指定元素在数组中的位置
#### 7、@debug
+ 就好像console.log()
```
@debug set-nth($list, 1, 'x');
```
#### 8、示例
```
$list: (1, 'p', 3, 4, 5);

.div {
    zoom: length($list);
    zoom: nth($list, 2);
    zoom: set-nth($list, 1, 'x');
    zoom: join($list, '999');
    zoom: join($list, (6, 7, 8));
    zoom: append($list, ('999', 6, 7));
    zoom: index($list, 'p');
}
结果是
.div {
  zoom: 5;
  zoom: "p";
  zoom: "x", "p", 3, 4, 5;
  zoom: 1, "p", 3, 4, 5, "999";
  zoom: 1, "p", 3, 4, 5, 6, 7, 8;
  zoom: 1, "p", 3, 4, 5, "999", 6, 7;
  zoom: 2;
}
```
### 三、字符串函数
#### 1、unquote($string) 去除引号
#### 2、quote($string) 添加引号
#### 3、str-length($string) 获取字符串长度
#### 4、str-insert($string, $insert, $index) 在指定位置插入字符
#### 5、str-index($string, $substring) 返回指定字符在字符串的位置
#### 6、to-upper-case($string) 转换成大写
#### 7、to-lower-case($string) 转换成小写
#### 8、示例
```
$string: 'hello';
$stringNo: hello;
$stringUpper: 'Hello';

.div {
    background-image: unquote($string);
    background-image: quote($stringNo);
    background-image: str-length($string);
    background-image: str-insert($string, 'p', 2);
    background-image: str-index($string, 'l');
    background-image: str-index($string, 'k');   //找不到为空
    background-image: to-upper-case($string);
    background-image: to-lower-case($stringUpper);
}
结果是
.div {
  background-image: hello;
  background-image: "hello";
  background-image: 5;
  background-image: "hpello";
  background-image: 3;
  background-image: "HELLO";
  background-image: "hello";
}
```
### 四、map函数
#### 1、map-get($map, $key) 根据给定的key值，返回map中相关的值
#### 2、map-merge($map1, $map2) 将两个map合并成一个新的map
#### 3、map-remove($map, $key) 从map中删除一个key，返回一个新map
#### 4、map-keys($map) 返回map中所有的key
#### 5、map-values($map) 返回map中所有的value
#### 6、map-has-key($map, $key) 根据指定的key值判断map是否有对应的value值，如果有返回true，否则返回false
#### 7、keywords($args) 返回一个函数的参数，这个参数可以动态地设置key和value
#### 8、示例
```
$map: (top: 1px, left: 2px, bottom: 3px, right: 4px);
.div {
    width: map-get($map, top);
    @debug map-remove($map, bottom);
    width: map-keys($map);
    width: map-values($map);
    width: map-has-key($map, bottom);
}

@mixin foo($args...) {
    @debug keywords($args);  //(arg1: "width", arg2: "height")
    @debug $args;    //width, height
    @each $key, $index in $args {   //$args是一个数组，@each只能获得值，而不能获取索引
        // #{$key}: $index   // $index是空的，$key是值
        #{$key}: nth($args, 1);   
    }
}

div {
    @include foo($arg1: 'width', $arg2: 'height');
}
结果是
.div {
  width: 1px;
  width: top, left, bottom, right;
  width: 1px, 2px, 3px, 4px;
  width: true;
}

div {
  width: "width";
  height: "width";
}
```
### 五、自定义函数
```
@function px2rem ($px) {
    $rem: 37.5px;
    @return ($px / $rem) + rem;
}

$px: 100px;

.div {
    width: px2rem($px);
}
结果是
.div {
  width: 2.66667rem;
}
```
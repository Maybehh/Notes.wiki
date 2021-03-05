#### 一、data[i++] *= 2; 和 data[i++] = data[i++] * 2; 不等价 （见js权威指南第83页）
#### 二、无语义参数eval函数的执行期上下文是eval的调用函数的上下文（是调用函数的上下文而不是调用函数的执行期上下文）（见js权威指南第84页）
#### 三、href到undefiend等（空串''和包在字符串里的除外）会转成false的值，就会无效果（a默认行为是会触发的，但因为是false，所以不跳转）
+ href在html中使用，其值得用字符串包起来
```
   <a href="javascript: void (0)">hhhhh</a> 会return undefined（但不是代码直接写return undefined;）
   <a href="javascript: return undefined">hhhhh</a> 效果同上，但全局下直接写return undefiend 会报错
   <a href="undefined">hhhhh</a> 这个是字符串undefined，转成布尔值是true，会在url栏有所体现（在地址把相关的改为undefined）后跳转，false同理
   <a href="">hhhhh</a> 跳转到同一界面
```
#### 四、setTimeout或setInterval第一个参数不能直接写函数内容，必须拿一个函数包裹，不然定时器失效，所写函数直接执行一次
`setTimeout(console.log(123), 3000)` 马上打印123，不会再打印了  
`setTimeout(function () {console.log(123)}, 3000)` 3秒后打印  
其他情况同下面的setInterval
#### 五、setInterval第一次执行是规定时间后
`setInterval(console.log(123), 3000)` 马上打印123，不会打印了  
`setInterval(function () {console.log(123)}, 3000)` 第一次在3秒后打印，然后每隔3秒打印一次  
`setInterval('console.log(123)', 3000)` 第一次在3秒后打印，然后每隔3秒打印一次  
`setInterval('function hh() {console.log(123)}', 3000)` 不会打印任何东西  
`setInterval('function () {console.log(123)}', 3000)` 报错，function后需要一个函数名
+ ""的意思就是执行里面的内容（onclick=""的引号意思也是一样），触发条件就可以执行，计时器是时间到，onclick是点击
#### 六、数据类型见js knowledge 41
#### 七、JavaScript 中不能使用连字符。它是为减法预留的（下划线或驼峰）
#### 八、见js knowledge 117
#### 九、取幂运算符** 见js knowledge 131
#### 十、科学计数法 见js knowledge 143
#### 十一、typeof 见js knowledge 153
#### 十二、==  === 见js knowledge 245
+ 引用值之间比较：不管 == 还是 === 比的都是地址，因此两个不同的对象 ==/=== 都不等
#### 十三、lastIndexOf()第2个参数问题 见js knowledge 261
#### 十四、indexOf()与search() 见js knowledge 264
#### 十五、slice() substring() substr() 见js knowledge 268
#### 十六、replace() 见js knowledge 282
#### 十七、concat() 见js knowledge 291
#### 十八、所有字符串方法都会返回新字符串。它们不会修改原始字符串
#### 十九、对字符串的属性访问 见js knowledge 304
#### 二十、split() 见js knowledge 310
#### 二十一、运算
+ 见js knowledge 321-334
#### 二十二、NaN 见js knowledge 336
#### 二十三、infinity 见js knowledge 346
#### 二十四、undefined null
+ undefined == null //true
+ undefined === null  //false 不同类型  undefined类型和object类型
#### 二十五、数字的toString 见js knowledge 352
+ 数字参数：toString(16)  转换成16进制再返回字符串
+ 不带参数：toString() 变成字符串
+ undefined和null可以用String()方法，但是不能用toString(),会报错
#### 二十六、toExponential toFixed toPrecision valueOf 见js knowledge 374
#### 二十七、Number() parseInt() parseFloat()见js knowledge 385
#### 二十八、除以0
+ 0 / 0      NaN
+ -2 / 0     -infinity
+ 2 / 0      infinity
#### 二十九、很多编程元素支持命名索引的数组。具有命名索引的数组被称为关联数组（或散列）
+ JavaScript 不支持命名索引的数组。在 JavaScript 中，数组只能使用数字索引
+ 见js knowledge 455
#### 三十、识别数组 见js knowledge 471
#### 三十一、数组方法 见js knowledge 482
#### 三十二、delete 见js knowledge 510
#### 三十三、类数组 见js knowledge 708
#### 三十四、Date 见js knowledge 755
+ 构造函数是Date(); 执行Date()会返回那一串时间字符串，new Date()返回结果是对象
+ Date.now() 返回自零日期（1970 年 1 月 1 日 00:00:00:00）以来的毫秒数
+ getDate() 方法以数字（1-31）返回日期的日，其他都是从0开始
#### 三十五、Math 见js knowledge 870
+ Math.random() 返回介于 0（包括） 与 1（不包括） 之间的随机数
+ atan2(y,x)	返回从 x 轴到点 (x,y) 的角度
+ exp(x) 返回 e^x
+ log(x) 返回 x 的自然对数（底为e）
+ 始终返回介于 min（包括）和 max（不包括）之间的随机数:Math.floor(Math.random() * (max - min) ) + min;
+ 始终返回介于 min 和 max（都包括）之间的随机数:Math.floor(Math.random() * (max - min + 1) ) + min;
#### 三十六、布尔值
+ 不具有“真实”值的即为 False： 0,-0,""(空值),undefined,null,false,NaN
+ === 值相等并且类型相等
#### 三十七、转换规则 见js knowledge 925
#### 三十八、switch 见js knowledge 933
#### 三十九、js标签 见js knowledge 968
#### 四十、js数据类型 见js knowledge 984
+ 未定义变量的数据类型是 undefined
+ 尚未赋值的已定义变量的数据类型也是 undefined
+ undefined的数据类型是undefined
+ typeof()返回的是6种值全是string类型的，typeof(typeof())得到的结果是string
#### 四十一、正则 见js knowledge 1063
+ 有g就不会有相关信息
+ 无g都只匹配一个，都会有相关信息
+ \d 数字
+ \b 单词边界
+ \s [\t\v\r\n\f ]
+ \w [0-9A-z_]
+ . [^\r\n] 除了行结束符和换行符外都可以匹配
+ [^ab] 除了ab 
+ [(^\d)0]，0和非数字可以
#### 四十二、正则变换
+ 
```
var str = "100000000000"; -> 100.000.000.000
var reg = /(?=(\B)(\d{3})+$)/g;   
str.replace(reg, ".");(空替换成.)
```
+ 
```
字符串去重：str = "aaaaaaaaaaaaabbbbbbbbbbbbbbbbbccccccccccccc" -> "abc"
reg = /(\w)\1*/g; str.replace(reg, "$1");
```
+ 
```
the-first-name->theFirstName:
reg = /-(\w)/g;
str.replace(reg, function($, $1) {   function可能会执行多次（全局的话）
     return $1.toUpperCase();
});
```
+ [链接地址](https://blog.csdn.net/weixin_34144450/article/details/87941336?utm_source=app&app_version=4.5.2)
#### 四十三、严格模式
+ 在 JavaScript 中，对象和函数也是变量，如果您为尚未声明的变量赋值，此变量会自动成为全局变量，但在严格模式中不会自动创建全局变量
+ es3.0和es5.0产生冲突的地方，如果有声明严格模式就用es5.0的，否则使用es3.0的
+ "use strict"; 定义 JavaScript 代码应该以“严格模式”执行，它不算一条语句，而是一段文字表达式
+ this问题见js knowledge 1474-1481
+ 严格模式下全局的this指向window，函数里的this没有绑定指向就指向undefined
+ 在 HTML 事件处理程序中，this 指的是接收此事件的 HTML 元素:  
`<button onclick="this.style.display='none'">点击来删除我！</button>`
#### 四十四、提升
+ 用 let 或 const 声明的变量和常量不会被提升
+ JavaScript 只提升声明（var x;)，而非初始化（var x = 7;)(使用一个值前必须得有初始化，即赋值）
+ 严格模式中的 JavaScript 不允许在未被声明的情况下使用变量
+ 
```
// 这里是提升
// 如果没有声明var a，给a直接赋值，a也会变成全局变量
// 如果直接没声明a也没有给a赋值，直接console.log(a)，那就是报错，a未定义
a = 2;
console.log(a)
var a = 1;
console.log(a)
结果是
2
1
```
#### 四十五、with 见js knowledge 1458
#### 四十六、let等见js knowledge 1546
+ 通过 let const 关键词定义的全局变量不属于 window 对象
+ 关键字 const 有一定的误导性。它没有定义常量值。它定义了对值的常量引用。因此，我们不能更改常量原始值，但我们可以更改常量对象的属性和数组的元素
#### 四十七、在一行的结尾自动关闭语句是默认的 JavaScript 行为。JavaScript 会在行末关闭 return 语句，因为它本身就是一条完整的语句。所以，绝不要对 return 语句进行换行（一行中完整语句会自动加分号，var不是完整语句，JavaScript 将通过读取下一行来完成这条语句，因此可以换行）
#### 四十八、各种特殊值的比较以及存在与否的判断
+ 见js knowledge 1752
+ 空的 JavaScript 对象的值可以为 null(也可以是undefined)
+ 不存在的对象的判断方式：typeof obj == 'undefined'
+ 比较字符串，先比第一个字符的ASCII，再比第二个（两个字符的第二个，即第一个和第一个比，第二个和第二个比，ASCII值大的大，60>59，无法转换成数字的字符串逐字符比较的时候中包含的字符数字也是看ASCII）
+ undefined == undefined  true
+ Infinity == Infinity  true
+ Infinity == Infinity + 1  true
+ NaN == NaN  false(NaN不等于任何，包括自己）
+ 
```
console.log(undefined == null)
console.log(undefined === null)
console.log('' == null)
console.log(Infinity == Infinity + 2)
console.log(Infinity === Infinity + 2)
console.log(Infinity < Infinity + 2)
console.log(-Infinity == -Infinity - 1)
console.log(-Infinity > -Infinity - 1)
结果是
true
false
false
true
true
false
true
false
```
#### 四十九、优化页面加载见js knowledge 1790
#### 五十、Number对象方法见js knowledge 1822
+ isFinite()
+ isInteger()
+ isSafeInteger()  安全整数
+ isNaN()
#### 五十一、特殊计算
+ var a = 1; a = a-- + --a; 则a = 0;  执行顺序如下：
    - a--：--在后，a--表达式的值是1，a的值变成0
    - --a：--在前，a的值是0，--a表达式的值变成-1
    - +：变成1 + -1 = 0
#### 五十二、`var i = 0; while(1){document.write(i);i++;}`结果是什么都不打印，一直在加载页面那里转圈，浏览器会先算一下要输出什么，然后再进行渲染，结果一直算不出来，就一直在加载
#### 五十三、js天生是浮点型的，var i = 1/3输出是0.33333333
#### 五十四、判断质数：从2开始到根号下自己（包括2和根号下自己），能被整除的次数只有一次（即自己）
#### 五十五、可以同一个switch中的case写不同类型
#### 五十六、隐式转换 见js knowledge 1920-1963
+ " "转化成布尔值是true, ""转化成布尔值是false
#### 五十七、arguments.callee 和 func.caller 1999
#### 五十八、预编译 见js knowledge 2052
#### 五十九、type方法自定义 见js knowledge 2059
#### 六十、数组去重方法 见js knowledge 2079-2094
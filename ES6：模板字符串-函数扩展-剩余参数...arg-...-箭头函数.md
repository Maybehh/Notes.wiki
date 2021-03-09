### 一、模板字符串
#### 1、
```
   'life \n is \n shit'  编译器不可换行写，可实现换行（实际显示是换行的）

   'life\  在编译器写可以换行
    is\ 
    shit'  但实际显示是在一行  'life   is    shit'  空了格

   `life 
    is 
    shit`  编译器和实际显示都是换行
```
#### 2、
```
var newStr = `name: ${name} age: ${age} height: ${height}`
```
${}会把{}中的内容、变量等执行变成字符串
#### 3、可嵌套
```
   var resStr = `${arr.map(function (item, index) {
         return `${item}: ${index}`
   })}`
```
#### 4、函数调用
```
   function show (str) {console.log(str)}
   show`hello world!`;
   结果是：["hello world!", raw: Array(1)]

   function show() {
        console.log(arguments)
   }
   show`hello ${name} , welcome to ${where}`
   相当于show(['hello ', ' , welcome to ', ''], name, where);
   结果是类数组中0: ['hello ', ' , welcome to ', '']  内部有的字符串，记得变量作结的话最后有一个空串
                1: name  自添的变量
                2: where  自添的变量

应用：过滤HTML字符串（防止恶意攻击）
var name = '<script>alter("aaa")</script>'
safeHTML`<p>${name}Welcome to duyi!!</p>`

function safeHTML(data) {   //data是['<p>', 'Welcome to duyi!!</p>']
    var str = data[0];
    for(let i = 1; i < arguments.length; i++) {
        var arg = String(arguments[i]);
        str += arg.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
        str += data[i];
    }
    return str;
}//将< > &等替换使之不能成为可解析的代码，执行不了
```
### 二、函数扩展
#### 1、函数的默认参数
```
function Person (name, age = 18) {}  
//先看传给age的参数，如果不是undefined的话age=传入的参数，如果是undefined就是age=18(传null的话age=null，传false的话age=false)
```
#### 2、如果参数等写的形式有es6语法的，那么全部就得按es6解析，如上，就是let name, let age = 18 而不是var name, var age = 18;
#### 3、
```
   function fn({x, y=5}) {  //参数是一个对象
      console.log(x, y);
   }
   fn({})
   fn({x: 1})
   fn({x: 1, y: 2})
   fn()
   结果是 
   undefined 5
   1 5
   1 2
   报错 //相当于传了一个undefined，但又没有默认值，不构成解构赋值，因此报错
```
#### 4、
```
   function f1({x=0, y=0} = {}) {console.log(x, y);}
   function f2({x, y} = {x: 0, y: 0}) {console.log(x, y);}
   f1() 
   f2()
   f1({x: 1, y: 2}) 
   f2({x: 1, y: 2}) 
   f1({x: 1}) 
   f2({x: 1})
   结果是 
   0 0  //传undefined，取默认值{}进行解构，因此是 0 0
   0 0  //传undefined，取默认值{x: 0, y: 0}进行解构，因此是 0 0
   1 2  //{x=0, y=0} = {x: 1, y: 2}进行解构
   1 2  //{x, y} = {x: 1, y: 2}进行解构
   1 0  //{x=0, y=0} = {x: 1}进行解构
   1 undefined   //{x, y} = {x: 1}进行解构
```
#### 5、
```
   function fn(x, x, y=5) {} //因为let x, let x重复声明报错
   function fn(x, y=x) {} //let x, let y = x; 
   function fn(x=x) {} //let x = x, 第二个x看其他域是否有  是先拿第二个x的值再let的
   function fn(y=x) {} //let y = x, x未声明报错（如果可以拿到其他域的x就不会报错）
   function fn(x=5) {let x = 10;} //let x=5, 重复声明报错
```
### 三、... 
+ 就是把数组的[]去掉，把对象的{}去掉
+ 注意arguments数组是实参数组，换成其他名字就不是
```
function foo (a, b, c, d, e) {}

foo.call(null, [1, 2, 3, 4, 5]);  //a=[1, 2, 3, 4, 5], b,c,d,e都是undefined

foo.apply(null, [1, 2, 3, 4, 5]); //apply传入数组，但是作为参数时会被解析成单个参数，最后传入的参数是1, 2, 3, 4, 5五个参数，a=1, b=2, c=3, d=4, e=5  

var arr = [1, 2, 3, 4, 5];
foo(...arr);  //a=1, b=2, c=3, d=4, e=5 
```
### 四、剩余参数...arg
+ arguments如果写在形参的位置，则会被覆盖，就不再是默认给的参数数组了，只是一个普通的变量而已了，此时函数内再写arguments也只是自己定义的变量而已
```
function foo (a, b, ...param) {  //param可以是任意变量名
    console.log(a, b, param);  //结果是1 2 [3, 4, 5]
    console.log(...arguments); //结果是1 2 3 4 5
}
foo(1, 2, 3, 4, 5);
```
### 五、箭头函数
#### 1、var f = num => num;   //箭头后的是行为，单写变量就是return
 相当于var f = function (num) {
             return num;
      }
#### 2、var f = num => ({name: 123});   //单写对象就是return，不过要加()
 相当于var f = function (num) {
             return {name: 123};
      }
#### 3、var f = num => console.log(num);
 相当于var f = function (num) {
           console.log(num);
      }
#### 4、var f = num => {num++;  console.log(num);}  //多语句要用{}扩起来
 相当于var f = function (num) {
           num++;
           console.log(num);
      }
#### 5、var f = (num1, num2) => {num1++;  console.log(num2);} //多参数要用()，单参数也可用()
#### 6、var f = () => num; //无参用()
#### 7、this指向父级作用域 对象中的方法与对象是同一个作用域，对象与该对象中的对象也是同一个作用域 函数中的所有都在该函数作用域内（其实对象没有作用域这一说）
+ 箭头函数中的this取决于函数的定义，而不是调用
```
function foo () {
   setTimeout( () => {   //这个函数是在foo函数里定义的，因此函数内的this指向foo函数的this，又因为foo函数是被{num: 1}调用的（这里的foo函数不是箭头函数，因此是正常的this指向），因此foo函数的this是{num: 1}
       console.log(this.num);  //结果是1
   }, 100);
}
foo.call({num: 1});
```
+ nodejs中没有window，他有自己的全局环境（可以去全局下console.log(this)看看）
+ 箭头函数不可以new  //直接报错
#### 8、有arguments，但不是表示实参数组了（测试的结果是报错，arguments is undefined）
#### 9、可以用rest参数来获取实参数组  
`let fb = (...arg) => {}`
#### 10、可嵌套
### 五、字符串方法
#### 1、padStart padEnd
``` 
//maxLength是填充后的字符串的总长度，fillString是要填充的字符串，padStart是在开头填充，padEnd是在结尾填充
//长度设置不够，就会从fillString中从开头截掉一部分
//拼接后长度不够，短了，就会重复fillString
String.prototype.padStart(maxLength, fillString='')
String.prototype.padEnd(maxLength, fillString='')
```
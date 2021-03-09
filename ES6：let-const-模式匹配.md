### 一、let
+ 不存在变量提升
+ 暂时性死区
    - 即在块级作用域内也不存在变量提升
+ 不允许重复声明
+ 解决闭包问题
```
for(let i = 0; i < 10; i++) {  //i是局部变量
    arr[i] = function () {
         console.log(i);
    }
}
arr[2]();

for(var i = 0; i < 10; i++) {  //i是全局变量
    (function (j) {
         arr[j] = function () {
              console.log(j);
         }
    })(i);
}
```
+ 每一层都是单独的作用域，子可以用父的
```
let i{
    let i {
        let i {}
    }
}
```
### 二、const（规则同let，但有其他补充的点）
+ 声明的变量不允许重新赋值
+ 声明的变量必须初始化
+ `const a = 5;` a是指向的是5的地址，原始值是不可以改变的，而引用值就可以改变
### 三、模式匹配
1. `let [a, b] = [2];`  a对应2，b对应undefined
2. `let [a, b = 2] = [3];`  a对应3，b先看对应是undefined，再去取默认值2(先取对应看是否===undefined, undefined的话就赋默认值，不然就是对应的值)，结果是a=3,b=2
3. 
```
let [x = y, y = 1] = [] 相当于
let x = y
let y = 1
x对应undefined，取y，因为y尚未定义，因此报错
```
4. `let {bar, foo} = {foo: 234, bar: 123}`
写单个相当于let{bar: bar, foo: foo}，bar: 和foo: 是标识，没有值，是靠标识来找对应的值的  
因此bar: bar中的第二个bar是123，foo: foo中的第二个foo是234   而第一个bar和第一个foo(即标识是无值的）  
对象是无序对应的，只要标识可以对应就可以，而数组是必须一一对应按顺序来的
5. `let {x, y = 3} = {x: 1, y: undefined}`
对应规则同数组，y对应undefined，因此取默认值3
6. `let [a, b, c, d] = 'love';`
因为字符串是类数组，有str[0]之类的获取特定位字符，因此a = 'l', b = 'o', c = 'v', d = 'e';  
`let {length: len} = '123';`  
因为字符串有长度等属性，所以{length: len}可以对应'123'的{length: 3}，len = 3;
### 四、模式匹配的使用场景
1. swap
```
let a = 1, b = 2;
[a, b] = [b, a];
```
2. 函数返回值的解构
```
function methods() {
   return {
       add: function () {},
       sum: function () {}
   }
}

let {add, sum} = methods();
```
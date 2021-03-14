### 一、数组扩展
1. 
```
arr.push(1, 2, 3, 4, 5) 压入1, 2, 3, 4, 5  5个元素

var arr1 = [1, 2, 3, 4, 5];
var arr2 = [6, 7, 8, 9, 10];

Array.prototype.push.apply(arr, arr1);
arr.concat(arr1);
arr.push(...arr1);
var newArr = [...arr1, ...arr2];  //可以实现数组拼接

var [x, ...y] = [1, 2, 3, 4, 5];
结果：x = 1, y = [2, 3, 4, 5];

var strArr = [...'xiaoming'];  实际上是会[...String('xiaoming')] 包装类变成类数组对象，...会把类数组变成数组
结果是['x', 'i', 'a', 'o', 'm', 'i', 'n', 'g']
```
2. Array.from()
#### (1)把类数组变成数组
`var arr = Array.from('string');  //'string'会隐式转换成类数组`
#### (2)回调函数
```
var arr = Array.from(obj, function (item, index) {
    return item + index;
})
var arr1 = Array.from(obj).map((item, index) => item + index);
```
#### (3)应用
1. 
```
var divs = document.getElementsByTagName('div');
var divTexts = Array.from(divs, item => item.innerText);
```
2. 
```
function typeof() {
   return Array.from(arguments, item => typeof item);
}
typeof('1', false, NaN, null, []);
```
#### (4)传数组的话结果也是数组，但原数组和新数组不是同一个数组，是不同的
3. Array.of()
#### (1)创建数组
```
var arr = Array.of(1, 2, 3, 4, 5);
var arr1 = new Array(1, 2, 3, 4, 5);
不同点是new Array(6)是会创建长度为6的空数组，而Array.of(6) 的结果是[6]
```
#### (2)应用
```
function arrayOf() {
   return Array.from(arguments);
   //return Array.prototype.slice.call(arguments);
}
arrayOf(1, 2, 3, 4, 5);
```
4. 数组实例方法：copyWithin()
#### (1)Array.prototype.copyWithin(target, start=0, end=this.length);
```
var arr = [1, 2, 3, 4, 5];
arr.copyWithin(0, 3)  结果是[4, 5, 3, 4, 5] 取第3位到最后一位（4，5）从第0位（1）开始替换
arr.copyWithin(0, 3, 4) 结果是[4, 2, 3, 4, 5] 取第三位到第四位之前的那一位，即第三位即看光标，支持负数，最后一位是-1
```
5. 数组实例的方法fill()
```
var arr = new Array(5);
arr.fill(7);  [7, 7, 7, 7, 7]
arr.fill(7, 3, 4);  [empty, empty, empty, 7, empty]
```
6. 数组实例方法keys() values() entries()
#### (1)keys()（属性名）
```
var arr = [1, 2, 3, 4, 5]
var a = arr.keys();
结果是Array.iterator()迭代器对象 里面是空的
需要用for..of..去遍历获取值
for(item of arr.keys()) {
    console.log(item);
}
结果是0 1 2 3 4
for in 没有任何输出结果
手动获取：a.next().value;
```
#### (2)values()同上
#### (3)entries()既可以遍历属性又可以遍历值
```
for([index, item] of arr.entries()) {
    console.log(item, index);
}
```
7. 数组实例方法includes() find() findIndex()
#### (1)find()
```
arr.find(item => item > 4)
返回第一个符合要求的元素
找不到返回undefined
```
#### (2)findIndex() 
```
arr.findIndex(item => item > 4)
返回第一个符合要求的元素的下标
找不到返回-1

indexOf()不能写条件，只能写元素
```
#### (3)includes()
```
arr.includes(2) 有无该元素 返回布尔值

var arr = [NaN];
indexOf(NaN) 找不到NaN的，返回-1
includes(NaN) true
```
### 二、对象扩展
1. 属性的简洁表示法以及属性名表达式
#### (1)
```
var foo = '123'
var obj = {foo: foo} 可以简写为var obj = {foo}
结果是obj = {foo: '123'}  属性名不是变量
```
#### (2)
```
function fn(x, y) {
    return {x, y};  //{x: x, y: y}
}
```
#### (3)
```
var obj = {
    name: 'xm',
    age: 18,
    getMsg () {  //可以简写成这样
       console.log(this.age, this.name);
    }
}
```
#### (4)属性名表达式
```
以前：var obj = {};
      obj.name = 'xm'
      obj['a' + 'ge'] = 18

es6：var name = 'name',
         age = 'age'
     var obj = {  //通过加[]，[]中就可以使用变量写属性名了
         [name]: 'xm',
         [age]: 18
     }

     var obj = {[name]} 不可以属性简写和属性名表达式同时使用
     var obj = {[name]: name}  就可以 结果是{name: 'name'}
```
2. 属性的可枚举性以及属性的遍历
#### (1)Object.getOwnPropertyDescriptor
```
var obj = {
      age: 18, 
      name: 'xm'
}
console.log(Object.getOwnPropertyDescriptor(obj, 'age')); // 返回对obj的age属性的描述
会返回一个对象，其中有一个属性是enumerable，如果是true则是可枚举的，在遍历的时候可以遍历出来，否则在遍历的时候是遍历不到的
```
#### (2)属性遍历的方式
```
1、for...in
2、Object.key

3、Object.is() Object.assign() 对象扩展运算符
(1)Object.is()  判断两个是否是绝对等于
Object.is('foo', 'foo') true
Object.is(NaN, NaN) true   //可判断NaN
Object.is(-0, +0) false   //符号不同  0 ==/=== -0  true

(2)Object.assign() 将若干个对象的可枚举属性放到一个对象中
var obj = {}
var obj1 = {name: 'xm'}
var obj2 = {age: 18}
var newObj = Object.assign(obj, obj1, obj2) //将obj1和obj2中的可枚举属性加到obj中，同时返回obj 此时obj ==/=== newObj 是true
var newObj = Object.assign(obj); 此时obj ==/=== newObj 是true

var newObj = Object.assign(2); 有一个隐式转换的过程，会先转成number对象

var newObj = Object.assign('123'); 有一个隐式转换的过程，会先转成string对象
0: "1"
1: "2"
2: "3"
length: 3
__proto__: String
[[PrimitiveValue]]: "123"

for in 后只有 0 1 2这三个属性
[[PrimitiveValue]]: "123"是不可枚举的，string对象的0:"1"等外部属性是可枚举的

null,undefined就不会转，就会报错

可添加方法：
var obj = {}
var obj1 = {name: 'xm'}
var obj2 = {getName() {console.log('lalala')}}
var newObj = Object.assign(obj, obj1, obj2)
```
#### (3)对象的扩展运算符... 去的是花括号
```
var {a, b, ...c} = {a: 123, b: 123, d: 123, c: 345}
结果是a = 123, b = 123, c = {d: 123, c: 345}

var obj = {name: 123}
var obj1 = {age: 18}
var newObj = {...obj, ...obj1}

let merge = (target, ...sources) => Object.assign(target, ...sources) //多个对象合并
let merge = (...sources) => Object.assign({}, ...sources)
```
4. Object.keys() Object.values() Object.entries()
```
var obj = {
   name: 'xm',
   age: 17,
   getMsg() {
      return this.name + this.age;
   }
}

var keys = Object.keys(obj);
var values = Object.values(obj);
var entries = Object.entries(obj);
结果是keys = ['name', 'age', 'getMsg']   //结果是数组
     values = ['xm', '17', f]
     entries = [['name', 'xm'], ['age', 17], ['getMsg', f]]
该结果也是迭代器对象，也可以通过for..of来循环
```
### 三、字符串扩展
+ 返回结果都是布尔值
#### 1、includes() 
```
console.log('hello world'.includes('world', 6);  //true  从指定位置开始匹配
```
#### 2、startsWith()
`url.startsWith('admin');`
#### 3、endsWidth()
`url.endsWith('php');`
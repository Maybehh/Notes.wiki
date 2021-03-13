### 一、class
#### 1、
##### (1)
```
class Person {  //不能有,分隔开
        constructor(name='dg', age='60') {
              this.name = name;
              this.age = age;
        }
        showMsg() { //所有的方法都是写在原型上的，即Person.prototype.showMsg = function () {}
              console.log(this.age, this.name)
        }
        print() {
              console.log('xxx');
        }
        newProp = 123;   //这里写的属性写在constructor里，即this.newProp = 123
}
console.log(typeof Person);   //是function

var p = new Person();
p.showMsg == Person.prototype.showMsg;  //结果是true
```
+ 这里所写的方法通过Person.prototype.showMsg()和p.showMsg()可调用
+ 这里所写的属性通过p.newProp可以读取，Person.newProp读取不到
##### (2)class表达式
```
const Person = class {
    construtor(name) {
        this.name = 'xm';
    }
var p = new Person();
```
##### (3)立即执行class
`var p = new class {}`
##### (4)不具有提升
#### 2、实例属性、实例方法
```
class A {
    constructor() {
        this.name = 'xm';
    }
}

var a = new A();
//a.name => 'xm'
//实例访问没有自行添加或实例变量其实是原型上的，只是实例后从原型拿
```
#### 3、this指向 
+ es6 class中的普通和静态方法中的this都是指向undefined的，且只要没绑定就会一直是undefined
```
class Person {
     constructor() {
        this.name = 'hh'
     }
     static print () {
        console.log(this)
     }
}
var {print} = Person; 
print();  //这里的this不会绑给window
结果是undefined
Person.print()
结果是打印Person类

class Person {
     constructor() {
        this.name = 'hh'
     }
     print () {
        console.log(this)
     }
}
var per = new Person();
per.print()
结果是打印per（即Person实例）
var {print} = per;
print()  //这里的this不会绑给window
结果是undefined
```
+ es6 class中使用 p.print()（即实例.方法()）调用的话，this就绑定给实例了（也可以类.静态方法，this就绑定给类了）
+ 
```
class Person {
    constructor () {
        this.name = 'xm';
    }
    showName () {
        this.print(`my name is ${this.name}`);
    }
    print (data) {
        console.log(data);
    }
}
var p = new Person();
var {showName} = p;  //解构

showName()的结果是报错，this指向的是undefined
解决：
(1)constructor () {
        this.name = 'xm';
        this.showName = this.showName.bind(this);  //绑定了this给p，因此showName得到的this指向p的showName函数
   }

(2)箭头函数（本身就有绑定this即bind的功能）
constructor () {
    this.name = 'xm';
    this.showName = () => this.print(`my name is ${this.name}`);
}
print (data) {
    console.log(data);
}
箭头本身没有this，按照规则绑定一个this点（父级的作用域）

function F() {  
    var name = 123;
    var fn = () => console.log(this.name);
    fn();
}
fn是在F的作用域下的，则它父级作用域是window

本例中constructor是当级作用域，则this的指向是class Person{}（因此是new后的p）
```
#### 4、静态属性 静态方法
```
class A {
  static fn () {}
  static info = 123;
}

//都是直接加在类上的
A.fn = function () {}  //这样子的写法只有类能调用，实例无法调用
A.abc = 123;  //这样子的写法只有类能调用，实例无法调用
```
+ 静态方法静态属性是添加在Person类上的，没有在Person类的prototype，所以实例访问不到
+ 静态方法静态属性只能通过类名调用，不可以使用实例对象调用
#### 5、继承
##### (1)super当函数
```
class A {
   constructor (name='dengxuming') {
        this.name = name;
   }
   print () {
        console.log(this.name);
   }
   static fn () {
   }
}
class B extends A {  //子类是没有this的，需要借用super()后产生this后绑定到自己身上
   constructor (name) {
        super(name);  //一定要super()，并且是最先，执行super就默认调用父级的constructor
        this.name = 'B';
   }
}

var b= new B('dengxiaobao');
b.print()结果是B

//子类可以调用父类的静态方法和静态属性
B.fn()
```
##### (2)super当对象
```
super当对象用有点像new了父类的一个实例，但是有限制，即该对象使用方法、变量等都是在原型上面找，使用方法时，方法内部的this指向子类实例
class A {
   constructor (name='dengxuming') {
        this.name = name;
   }
   print () {
        console.log(this.name);
   }
}
class B extends A {  //super将this绑定到子类
   constructor (name) {
       super(name);
   }
   print () {  //super找的是父类原型对象上的
       super.print();   //结果是dengxiaobao  super找的是父类原型对象
       console.log(super.name);   //undefined   只能找父级类原型上的 A.prototype.name的就可以
   }
}
var b = new B ('dengxiaobao');
```
#### 6、
```
class A {}
class B extends A {}
```
##### (1)子类__proto__表示构造函数的继承  
`B.__proto__ == A`
##### (2)子类__proto__.prototype 表示方法的继承  
`B.__proto__.prototype == A.prototype`
#### 7、不能直接 A() 会报错的 构造函数 F() 就可以
#### 8、面向对象语言的三大特性
+ 封装
+ 继承
+ 多态
    - 当子类继承了父类之后，必然要继承父类中的方法，但是，发现父类的方法空有其壳，如果子类想要调用该方法，必须自己先实现这个方法
### 二、promise
+ promise表示一个异步操作；每当我们new一个promise的实例，这个实例，就表示一个具体的异步操作（其实也可以处理同步的，下一点仅仅是作为异步的参考）
+ 因为是异步操作所以内部拿到操作的结果后，无法使用return把操作结果返回给调用者，这时候，只能使用回调函数的形式把成功或失败的结果返回给调用者
+ 通过.then指定回调函数
+ new一个Promise实例的时候，就会立即执行我们为Promise构造函数传递的function
+ promise.then()返回的是一个promise：
+ 当then中回调函数没有明确返回时（即写上return，则返回的是undefined，因为函数没有写return默认都是返回undefined），默认执行resolve回调（其中得到的data是undefined（返回值））
+ 当then中没有指定err的回调函数但结果是reject时，就会报错，后续的then都不会继续执行
#### 1、console.dir(promise);  //.dir可以打印出属性和方法等
#### 2、三种状态
+ pending 就绪状态
+ resolved 成功状态
+ rejected 失败状态
+ pending 就绪状态 => resolved 成功状态 //参数是获得到数据
+ pending 就绪状态 => rejected 失败状态  //参数是获得到数据
+ 一旦生成结果是无法再改变的
#### 3、实例方法Promise.prototype.then
##### (1)
```
var p = new Promise(function (resolved, rejected) {
     var num = Math.random() * 100;
     if(num < 50) {
        resolved(num); //pending => resolved
     }else {
        rejected('太大了'); //pending => rejected
     }
})

p.then(function (data) {console.log(data);}, function (err) {console.log('err');});
   //第一个函数处理resolved状态的事情，第二个函数处理rejected状态的事情
```
##### (2)支持链式调用
```
   p  //第二次调用的时候看第一次返回的是什么，如果是常量（除promise对象）默认状态是resolved，
        如果是promise对象则根据它的状态触发第二次
   .then(data => data, err => err)  //触发第二次的resolved
   .then(data => console.log(data + 'sec'), err => console.log(data + 'sec'), 

   p //触发第二次的resolved
   .then(data => new Promise((resolved, rejected) => resolved(123)), err => err)
   .then(data => console.log(data + 'sec'), err => console.log(err + 'err'));

   p //触发第二次的rejected
   .then(data => new Promise((resolved, rejected) => rejected(123)), err => err)
   .then(data => console.log(data + 'sec'), err => console.log(err + 'err'));
```
#### 4、Promise.all Promise.race
##### (1)Promise.all
```
var p1 = new Promise((resolved, rejected) => {
     var num = Math.random() * 100;
     if(num < 50) {
        resolved(num + 'p1'); //pending => resolved
     }else {
        rejiected('太大了'); //pending => rejected
     }
})
var p2 = new Promise((resolved, rejected) => {
     var num = Math.random() * 100;
     if(num < 50) {
        resolved(num + 'p2'); //pending => resolved
     }else {
        rejiected('太大了'); //pending => rejected
     }
})
var p3 = new Promise((resolved, rejected) => {
     var num = Math.random() * 100;
     if(num < 50) {
        resolved(num + 'p3'); //pending => resolved
     }else {
        rejiected('太大了'); //pending => rejected
     }
})

Promise.all 全部都是resolved才会触发resolved，否则就是rejected（等所有结果都返回才执行then）
Promise.all([p1, p2, p3]).then(data => console.log(data), err = console.log(err));
返回的信息(data)有多个则是数组形式    //data或err就是resolved或rejected里的参数
```
##### (2)Promise.race
```
var p1 = new Promise((resolved, rejected) => {
     setTimeout(function () {
          resolved('p1');
     }, Math.random() * 5000);
})
var p2 = new Promise((resolved, rejected) => {
     setTimeout(function () {
          resolved('p2');
     }, Math.random() * 5000);
})
var p3 = new Promise((resolved, rejected) => {
     setTimeout(function () {
          resolved('p3');
     }, Math.random() * 5000);
})

Promise.race([p1, p2, p3]).then(data => console.log(data), err = console.log(err));
//看第一个返回的的状态就执行，其他的就不管了（只会返回一个）
```
#### 5、封装常用方法
##### (1)异步加载图片
```
const loadUrl = url => new Promise((rejected, resolved) => {
     let img = new Image();
     img.src = url;
     img.onload = () => resolved(img);
     img.onerror = () => rejected(new Error('can not load image'));
})
```
##### (2)ajax
```
const myAjax = (type='GET', data={}, url) => {
     new Promise((resolved, rejected) => {
         $.ajax({
            type,
            url,
            data,
            success: data => resolved(data),
            error: err => rejected(err)
         })
     })
}
再利用then就可以实现改变了

也可以这么写：
$(function () {
   $('#btn').on('click', function () {
        $.ajax({
            url: './data.json',
            type: 'get',
            dataType: 'json'
        }).then(function (data) {console.log('success')}, function (data) {console.log('error')});
   }
})
```
#### 6、promise.catch()
`promise.then().then().then().catch(function (err) {console.log(err.message})`
.then按顺序执行，此时如果有then出错但没有写err回调，会报错，后续then不执行，直接执行catch()
#### 7、成功获取一个文件后再获取下一个
```
const fs = require('fs');

function getFileByPath(fpath) {
    var promise = new Promise(function (resolve, reject) {
         fs.readFile(fpath, 'utf-8', (err, dataStr) => {
               if(err) return reject(err);
               resolve(dataStr);
         }
    });
    return promise;
}

getFileByPath('./file/1.txt')
  .then(function (data) { 
          cosole.log(data);
          return getFileByPath('./file/2.txt')
        }
   )
   .then(function (data) { 
          cosole.log(data);
          return getFileByPath('./file/3.txt')
        }
   )
   .then(function (data) { 
          cosole.log(data);
        }
   );
```
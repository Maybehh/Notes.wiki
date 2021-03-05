#### 一、arguments 见JS函数 16-38 74-90
#### 二、函数自调用 见JS函数 52
+ 即加上()可以立即执行
#### 三、call和apply  见JS函数 126
#### 四、在 JavaScript 严格模式下，如果 apply() 方法的第一个参数不是对象，则this指向被调用函数的所有者（对象）。在“非严格”模式下，它成为全局对象
#### 五、预编译 见JS函数 264
#### 六、作用域 见JS函数 309
#### 七、执行符号() 见JS函数 338-367
+ [链接地址](https://www.cnblogs.com/renweiboke/articles/12807461.html)
+ 加了执行符号就被立即执行，且可执行函数表达式会放弃函数名字（函数被销毁了，原来的指向函数的变量不在指向函数，变成undefined，变量还在，只是值是undefined）
#### 八、闭包 见JS函数 369
+ 可以解决命名冲突 见JS函数 627
#### 九、unicode≤255占一个字节，大于255占两个字节
#### 十、原型 见JS函数 497
+ a可以修改删除增加A中prototype中的引用值，原始值不可以修改增加删除 见JS函数 519
+ 指向问题 见JS函数 544
#### 十一、object.create() 见JS函数 569-582
#### 十二、圣杯原型模式 见JS函数 589-625
#### 十三、obj.name会被隐式转换成obj['name']
+ 具体坑见JS 函数 669
#### 十四、枚举 
+ for in 见JS函数 669
+ in 见JS函数 717
#### 十五、instanceof
+ A instanceof B 看A对象的原型链上是否有B的原型(B.prototype)
+ 数组也是对象  [] instanceof Array 返回true
+ 可以在控制台写[] instanceof Array 结果是true  因为[]不可能是变量名，因此直接写就是数组数据类型了，但控制台不可以写{} instanceof Object 会报错（系统规定）  var Obj = {}  obj instanceof Object 就可以
#### 十六、判断是数组的方法 见JS函数 728
#### 十七、不可配置属性 见JS函数 744
#### 十八、[] + "" = "" 会进行引用隐式类型转换（toString()）
#### 十九、一些注意事项 见JS函数 755-762
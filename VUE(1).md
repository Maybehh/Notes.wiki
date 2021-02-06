### 一、原理
```
Object.defineProperty(obj, 'b', {
      value: 10,
      writable: false,
      enumerable: false,
      configurable: false,
      get() {  //读操作会自动执行get()，返回的都是10000
         return 10000
      }
      set() {  //写操作会自动执行set()，写入的都是20000
         return 20000
      }
}
```
### 二、vue的两个核心
#### 1、响应的数据绑定
##### (1)当数据发生改变时，自动更新视图
##### (2)利用Object,defineProperty中的getter/setter代理数据
#### 2、视图组件
##### (1)ui界面映射组件树
##### (2)组件可重用，可维护
### 三、虚拟DOM
#### (1)提供一种方便的工具，使得开发效率得到保证
#### (2)保证最小化的DOM操作，使得执行效率得到保证
+ 可以借助算法实现局部dom结构更新，减少了重排重绘
+ 借助render函数实现：
```
h('div', {class:'demo', id:'demo1'}, ['hello world', 'h1', h('p', {class:'demo2'}, ['我是p标签'])]).render()
相当于创建了
<div class="demo" id="demo1">
  hello worldh1
  <p class="demo2">我是p标签</p>
</div>
```
##### 1、封装函数：创建js虚拟节点
```
function vElement(tagName, prop, children) {
   if(!(this instanceof vElement)) {   //用户不用new也可以调用
       return new vElement(tagName, prop, children);
   }
   if(Object.prototype.toString.call(prop) === '[object Array]') {  //判断prop是否有值
       children = prop;
       prop = {};
   }
   this.tagName = tagName;
   this.children = children;
   this.prop = prop;

   var count = 0;  //记录子节点个数
   this.children.forEach(function (child, index) {
       if(child instanceof vElement) {
            count += child.count;
       }
       count++;
   })
   this.count = count;
}

var dom = vElement('div', {class:'demo', id:'demo1'}, ['hello world', 'h1', vElement('p', {class:'demo2'}, ['我是p标签'])]);
```
##### 2、虚拟dom变真实dom
```
vElement.prototype.render = function () {
    var el = document.createElement(this.tagName);
    var children = this.children;
    var prop = this.prop;
    for(var item in prop) {
        var curProp = prop[item];
        el.setAttribute(item, curProp);
    }
    children.forEach(function (child, index) {
        if(child instanceof vElement) {
            var childDom = child.render();
        }else {
            var childDom = document.createTextNode(child);
        }
        el.appendChild(childDom);
    })
    return el;
}
```
### 四、mvvm模式
+ M：model数据模型（vue实例中的data）
+ V：view视图模板（html）
+ vm：view-model视图模型（M、V层中间，也就是vue所要做的事）（vue实例）

### 五、vue实例
+ (1)构造器
在实例化Vue时，需要传入一个选项对象，它可以包含数据、模板、挂载元素、方法、生命周期钩子等选项
+ (2)vue的属性和方法
每个vue实例都会代理其data对象里所有的属性

#### 1、CDN引入
```
<script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
<div id="demo">
   <span v-bind:data="message" v-bind:id="id" v-bind:class="[myClass1, myClass2]" 或者v-bind:class="{class1:ifClass}" v-show="ifShow" v-if="ifShow">{{name}}</span> 
   //message、id均是变量
   <div v-for="item in m">{{item.title}}</div>  //遍历，同wx:for
   <button v-on:click="click">点击</button> //绑定事件，其他事件类似
   <input type="text" name="" v-on:keyup.enter="keyup"/> //事件修饰符，只有点击enter按键才会触发绑定的keyup事件函数
   <input type="text" name="" v-model="value" v-on:keyup="keyup"/> //双向绑定，js改value则input会变成value值，input改则js层value也会跟着改
   {{changeName}}
</div>
<script>
   var vm = new Vue({  //创建入口点
       el: '#demo',  //挂载使用vue的节点（仅有#demo节点使用vue模式）
       data: {
           name: 'll',
           message: '123',
           id: 'demo1',
           myClass1: 'C234',  //绑定多个用数组形式
           myClass1: 'C345',
           ifClass: true, //结果是class="class1"
           ifClass: false, //结果是class  class没有值
           ifShow: true/false, //v-show通过display:none来控制元素是否显示（一定存在），v-if是元素是否会存在（会删除节点）
           m: [{title: "18"}, {title: "10"}],
           value: 123
       },
       beforeCreate: function () {
           console.log('beforeCreate');
       },
       computed: {  //计算属性 监控变量 this.name变化则changeName也变
           changeName: function () {
                return this.name + 123;
           }
       }，
       methods: {  //事件绑定
           click: function () {
               console.log(1);
           },
           keyup: function () {
               console.log(this.value);
           }
   });
   console.log(vm);
   console.log(vm.name); //结果是ll，即是直接绑定在vue实例vm上的
</script>
```
+ style和class的绑定方式一样
+ v-if会频繁触发重排重绘（适合不频繁切换状态）（但好像display也会触发重排重绘，因此if和show都会触发重排重绘，看具体要求选择if还是show）删除节点和添加属性相比，添加属性的性能更高，因此更适用
+ v-show适合频繁切换状态

### 五、生命周期图
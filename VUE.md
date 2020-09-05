一、Object.defineProperty(obj, 'b', {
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

二、vue的两个核心
1、响应的数据绑定
(1)当数据发生改变时，自动更新视图
(2)利用Object,defineProperty中的getter/setter代理数据

2、视图组件
(1)ui界面映射组件树
(2)组件可重用，可维护

三、虚拟DOM
(1)提供一种方便的工具，使得开发效率得到保证
(2)保证最小化的DOM操作，使得执行效率得到保证

可以借助算法实现局部dom结构更新，减少了重排重绘

借助render函数实现：
h('div', {class:'demo', id:'demo1'}, ['hello world', 'h1', h('p', {class:'demo2'}, ['我是p标签'])]).render()
相当于创建了
<div class="demo" id="demo1">
  hello worldh1
  <p class="demo2">我是p标签</p>
</div>

1、封装函数：创建js虚拟节点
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

2、虚拟dom变真实dom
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

四、mvvm模式
M：model数据模型
V：view视图模板
vm：view-model视图模型


### 一、声明式渲染
+ 命令式编程：命令“机器”如何去做事情(how)，这样不管你想要的是什么(what)，它都会按照你的命令实现。
+ 声明式编程：告诉“机器”你想要的是什么(what)，让机器想出如何去做(how)
### 二、vue指令
指令是带有v-前缀的特殊属性。指令属性的值预期是单一javascript表达式
```
v-text       v-html
v-show       v-if
v-else       v-else-if
v-for        v-on
v-bind       v-model
v-pre        v-cloak
v-once

//v-cloak能够解决插值表达式闪烁问题
当vue.js放在页面代码最后网速太慢有可能出现<p>{{ msg }}</p>在页面中渲染为{{msg}}的情况，此时这么写：
<style>
    [v-cloak] {
        display: none;
    }
</style>
<p v-cloak>{{ msg }}</p>
在vue.js加载完成之前<p v-cloak>{{ msg }}</p>就display: none不显示，vue.js加载完后自动就把v-cloak去掉就变成<p>{{ msg }}</p>，此时就渲染显示

//v-text
1、无闪烁问题（当然是<p v-text='msg'></p>而不是<p v-text='msg'>---</p>的形式才没有闪烁问题）
2、会覆盖所有内容 <p v-text='msg'>---{{msg}}</p>  {{msg}}会覆盖---{{msg}}

//v-html
<p v-html='msg'>---{{msg}}</p> 同v-text只不过会解析为html
msg: '<h1>你好</h1>'

//v-bind
<input type="button" v-bind:title="mytitle">  //v-bind:中绑定的属性的属性值会被当成js代码执行，mytitle在js中就是一个变量

//v-on
v-on:click="hh"
v-on:click="hh(..)"  和不加括号区别在加了括号可以传参

//事件修饰符
v-on注册的事件都是冒泡的
.capture注册事件为捕获
.stop阻止事件传播 在外层.capture.stop，按照事件的触发顺序先捕获后冒泡，因此点击内层的点击触发事件不会触发；在内层设置.stop，则外层捕获的会发生，该元素的事件会发生，然后stop，冒泡过程不发生
.prevent 阻止默认行为
.self仅自身触发的事件才会执行，通过冒泡等触发的不执行
.passive见官方文档

//v-bind 是m决定v
v-model="msg" m v双向绑定（不用写属性，绑定的是value，根据具体的表单元素决定value的值）

//class v-bind时对象的属性可加引号可不加
当属性带-就必须加引号

//v-for
v-for="item in 10"  数字的话从1开始
加key  key只能是number或者string

//v-show当元素至始至终不显示不用时，使用v-show是一定会创建元素，因此有较大的初始渲染开销

//@keyup.113  113是键盘码
@keyup.113="add"
起别名：Vue.config.keyCodes.f2 = 113;
@keyup.f2="add"
```
### 三、html模板  字符串模板  render函数
#### 1、html模板
```
<div v-html="message"></div>
<script> 
    var vm = new Vue({
        el: "#demo",
        data: {
            message: "<div>hello world</div>"
        },
        methods: {
            add() {...}   //因为是直接绑定在vue实例上的，因此add函数中的this指向vue实例
        }
    })
结果的结构是
<div>
   <div>hello world</div>    //会按html的结构渲染，没有v-html就只是一串字符串
</div>
```
#### 2、字符串模板
##### (1)
```
<div id="demo">
   <div v-bind:class="{vue1:id}"></div>
   {{message}}
   <div v-html="message"></div>
</div>
<script>
   var vm = new Vue({
      el: "#demo",
      data: {
          message: "<div>hello world{{id}}</div>",
          id: "true"
      },
      template: `<div>
                   hello world{{id}}
                </div>`
   }
</script>
则结果的结构是
<div>hello world{{id}}</div>
最终显示：hello worldtrue

会把demo这个结构全部覆盖改用成template里的，然后按照vue的规则进行渲染
```
##### (2)在script写模板
```
<script type="x/template" id="template1">
     <div v-bind:xx="xx">
         hello world{{id}}
     </div>
</script>
<script>
    var vm = new Vue({
         el: "#demo",
         template: "#template1"
    }
</script>
```
#### 3、render函数（接近底层的方法，性能比较高）  //注意render函数中没有v-等指令
```
var vm = new Vue({
     el: "#demo",
     render(createElement) {
         var dom = createElement("div", {
             attrs: {
                 id: "1"
             },
             class: {
                 vue1: true,
                 vue2: false
             },
             dompros: {   //该dom元素的innerHTML就是"<div>html</div>"，后面写再多也是无效的
                 innerHTML: "<div>html</div>"
             }
         },["hello", createElement("p", ["world"])]);
         return dom;
     }
})

var login = {
   template: '<h1>这是登录组件</h1>'
}
render (createElement) {
   return createElement(login);
}
看render函数官方文档
```
### 四、过滤器
+ 调用过程就近，先调用私有再调用全局，私有有就不再调用全局了
### 五、自定义指令
+ 第一个参数el是原生的js对象
#### 1、bind
是指令在第一次绑定到元素上时，只执行一次，是在dom解析过程中，渲染到dom树上，还没有插入文档dom，这时候调用focus方法没有作用（一个元素只有在插入文档dom后才能获取焦点）
### 六、生命周期
#### 1、beforeCreate()
第一个，初始化一个空的vue实例对象，data和methods中的数据还没有初始化
#### 2、created()
第二个，data和methods被初始化好了，想要调用data和methods最早得在这里调用
#### 3、beforeMount()
第三个，模板在内存中渲染好了，但未渲染到页面中，所以此时document.get啥的获取不到
#### 4、mounted()
第四个，页面已经渲染到页面中了，vue实例对象创建完毕，最早可以操作dom的时候
+ 组件结束创建阶段进入运行阶段
#### 5、beforeUpdate()
执行该函数时数据更新，界面还未更新
#### 6、updated()
执行时页面更新完毕
#### 7、beforeDestroy()
执行该函数时，vue实例对象处于销毁阶段，此时的data等仍然可用
#### 8、destroyed()
vue实例对象已经被销毁，data等不可用

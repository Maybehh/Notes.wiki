### 一、组件
#### 1、Vue.component
##### (1)全局
```
<div id="demo">
   <my-component></my-component>
</div>
<div id="demo1">
   <my-component></my-component>
</div>
<script type="text/javascript">
//全局下，任何一个Vue实例都可以使用，div仍存在，替换的是<my-component></my-component>
   Vue.component("my-component", {
        template: `<div>我是一个组件</div>`
   })
   new Vue({
      el: "#demo"
   })
   new Vue({
      el: "#demo1"
   })
</script>
```
##### (2)局部
```
<div id="demo">
   <my-component></my-component>
   <llw></llw>  //替换成功
</div>
<div id="demo1">
   <my-component></my-component>
   <llw></llw>  //报错
</div>
<script type="text/javascript">
   Vue.component("my-component", {
        template: `<div>我是一个组件</div>`
   })
   new Vue({
      el: "#demo",
      components: {
          "llw": {
              template: `<div>我是局部组件</div>`
          }
      }
   })
   new Vue({
      el: "#demo1"
   })
</script>
```
#### 2、指令Vue.directive
##### (1)全局
```
Vue.directive("focus", {
    update() {}
})
new Vue({
   el: "#demo"
})
```
##### (2)局部
```
new Vue({
   el: "#demo",
   directive: {
      focus: {
         update() {}
      }
   }
})
```
#### 3、创建组件
+ vue.extend()具体见官方文档
##### 3.1、vue.extend和vue.component
```
<my-com1></my-com1>

var com1 = Vue.extend({  //创建组件对象
   template: '<h3>这是使用Vue.extend创建的组件</h3>'
})
Vue.conmponent('myCom1', com1);

Vue.conmponent('myCom1', Vue.extend({
   template: '<h3>这是使用Vue.extend创建的组件</h3>'
}));

Vue.conmponent('myCom1', {
   template: '<h3>这是使用Vue.component创建的组件</h3>'
});
```
##### 3.2、template标签方式
```
<div id="app">
    <mycom></mycom>
</div>

<template id="tmp">
    <div>
       <h1>年后</h1>
       <h3>你好</h3>
    </div>
</template>

<script>
   Vue.conmponent('mycom', {
        template: '#tmp'
   });
</script>
```
##### 3.3、通过对象字面量
```
var login = {
    template: '<h2>你好</h2>'
}

//全局
<script>
   Vue.conmponent('mylogin', login);
</script>

//私有
<script>
   new Vue({
      el: ...,
      components: {
          'mylogin': login,
          login,  //即login: login
      }
   })
</script>
```
### 二、html模板规则
```
<table>
   <div></div>
</table>
结果会是
<div></div>
<table></table>

<table>
   <my-component></my-component>
</table>
结果类似

打破：
<table>
   <tr is="my-component"></tr>
</table>
就会成功按结构渲染
```
### 三、字符串模板
```
不用遵循html模板规则，怎么写就怎么渲染
即可以
new Vue({
   el: "#demo",
   template: `<table><my-component></my-component></table>`
})
会成功按缩写结构渲染（table内包裹my-component）
```
### 四、组件内可以写数据
#### (1)
```
Vue.component("my-component", {
    template: `<div>我是一个组件{{count}}</div>`,
    data: function () {  //要写成函数的形式，局部，只在该组件内有效
       return {  //这个return的对象会赋给data，就和之前的形式一样了
           count: 0
       }
    }
})
```
#### (2)
```
var data = {  //这样子data是全局变量，改变的count是data下的，因此会点击一个该组件所有的该组件都改变
    count: 0;
}
Vue.component("my-component", {
    template: `<div>
                   <button @click="count++">{{count}}</button>
               </div>`,
    data: function () {
        return data;
    }
})
```
### 五、自定义属性props
+ props是只读的（可以改，改完修改成功且报错）
+ data是可读可写的
```
<div id="demo">
   <my-component :name="name"></my-component>
</div>
Vue.component("my-component", {
    template: `<div>
                  <button @click="count++">{{count}}</button>
                  {{name}}
               </div>`,
    data: function () {
        return {
           count: 0;
        }
    },
    props: ["name"]  //获取name
    //设置权限的版本
    props: {
        name: {
           type: String,  //限制必须是字符串类型
           default: "llw",   //设置默认值（就算标签里没有写name属性也会自动加上的）
           required: true  //必须在标签里写name属性，否则报错
        }
    }
})

new Vue({
    el: "#demo",
    data: {
       name: "llw"  //设置name
    }
})
```
### 六、避免获取props变量后直接添加使用渲染
```
<div id="demo">
   <button @click="clickShow">点击显示</button>
   <my-component :name="num1" v-show="ifShow"></my-component> //点击隐藏后再点击出现会重新渲染，此时传0
   <my-component :name="num2"></my-component>
</div>
Vue.component("my-component", {
    template: `<div>
                  <button @click="name++">{{name}}</button>  //能执行但会报错，应该避免props获取变量后直接添加
               </div>`,
    data: function () {
        return {
           count: 0;
        }
    },
    props: {
        name: {
           type: Number,
           default: 0
        }
    }
})

new Vue({
    el: "#demo",
    data: {
       num1: 0,
       num2: 1,
       ifShow: true
    },
    methods: {
       clickShow: function () {
           this.ifShow = !this.ifShow
       }
    }
})

改进：避免了直接获取props的属性后直接用作变量（即不要改props获得的属性值），也避免了重新渲染的问题
<button @click="count++">{{count}}</button>
data: function () {
      return {
         count: this.name;
      }
}
```
### 七、父子组件及其传值
```
<div id="demo">
   <my-component :name="num1" v-show="ifShow"></my-component>
   <my-component :name="num2" v-show="ifShow"></my-component>
</div>

div是父组件（vue实例所绑定的元素），两个my-component都是子组件
```
#### (1)父组件传子组件值（通过props）
#### (2)子组件传父组件值（通过自定义事件）
```
<div id="demo">
   {{total}}
   <llw v-on:addtotal="add"></llw>
   <llw v-on:addtotal="add"></llw>
</div>
<script>
    Vue.component("llw", {
         template: `<div>
                        <button @click="addCount">{{count}}</button>
                    </div>`,
         data: function () {
             return {
                 count: 0
             }
         },
         methods: {
              addCount() {
                 this.count++;
                 this.$emit("addtotal");  //触发addtotal事件，不能addTotal，会被认为是驼峰式，解析成属性就变成了add-total了
              }
         }
    })
   
    new Vue({
         el: "#demo",
         data: {
             total: 0
         },
         methods: {
             add() {
                this.total++;
             }
         }
    })
</script>
```
#### (3)渲染dom节点
##### 1、麻烦的方式：
```
<div id="demo">
   <llw name="<div>我是div</div>"></llw>
</div>
<script>
    Vue.component("llw", {
         template: `
             <div v-html="name">
                <p>我是1p标签</p>
                <p>我是2p标签</p>
                <p>我是3p标签</p>
             </div>
          `,
         props: ["name"]
    })

    new Vue({
        el: "#demo",
        data: {
            total: 0
        }
    })
</script>
```
##### 2、slot
###### (1)无内容
```
<div id="demo">
   <llw></llw>
</div>
<script>
   Vue.component("llw", {
      template: `
         <div>
           <slot>
             <p>我是1p标签</p>
             <p>我是2p标签</p>
             <p>我是3p标签</p>
           </slot>
         </div>
      `
   })
</script>
当组件<llw></llw>里无内容时，会正常渲染（但不会渲染显示slot标签，slot里的内容会显示的）
```
###### (2)有内容
```
<div id="demo">
   <llw>
      <div>我是一个div</div>
      <div>我是二个div</div>
      <div>我是三个div</div>
   </llw>
</div>
<script>
   Vue.component("llw", {
      template: `
         <div>
           <slot>
             <p>我是1p标签</p>
             <p>我是2p标签</p>
             <p>我是3p标签</p>
           </slot>
         </div>
      `
   })
</script>
当组件<llw></llw>里有内容时，<llw></llw>里的内容会替换掉<slot>标签所有东西（包括slot标签）
```
###### (3)变换顺序渲染
```
<div id="demo">
   <llw>
      <div slot="one">我是一个div</div>
      <div slot="three">我是二个div</div>
      <div slot="two">我是三个div</div>
   </llw>
</div>
<script>
   Vue.component("llw", {
      template: `
         <div>
           <slot name="one">
             <p>我是1p标签</p>
           </slot>
           <slot name="two">
             <p>我是2p标签</p>
           </slot>
           <slot name="three">
             <p>我是3p标签</p>
           </slot>
         </div>
      `
   })
</script>
<div slot="one">会替换<slot name="one">里的东西（先渲染template，然后看组件是否有内容，再进行替换）
```
### 八、模块和组件
+ 模块化：是从代码逻辑的角度进行划分：方便代码分层开发，保证每个功能模块的职能单一
+ 组件化：是从UI界面的角度进行划分：前端的组件化，方面UI组件的重用
### 九、自定义事件
#### 1、父组件向子组件传递方法
+ 命名问题看官方文档自定义事件
```
//父组件：
<com @funcname="show"></com>  //这里的show就不能有()了，不然就是传show方法执行后的返回值了

//子组件：
methods: {
   myclick () {
       this.$emit('funcname', arg1, arg2);
   }
}
```
### 十、$refs 引用
+ 一个对象，持有注册过 ref attribute 的所有 DOM 元素和组件实例
#### 1、dom元素
```
<h3 ref="myh3">哈哈哈</h3>

<script>
methods: {
   geElement () {
        console.log(this.$refs.myh3.innerText);
   }
}
</script>
```
#### 2、组件
```
<div id="app">
    <login ref="login"></login>
</div>

<script>
    new Vue({
       el: '#app',
       data: {
          msg: ''
       },
       methods: {
          getMsg () {
              this.msg = this.$refs.login.msg;   //login组件中有msg这个data，这样子就可以获取子组件的值或方法
          }
       }
    })
</script>
```
### 十一、单文件组件
#### 1、
+ es6使用import from 导入，export和export default 导出
+ node使用require导入，module.export和exports导出
#### 2、使用export default向外导出，可以使用任意的变量来接收
+ 在一个模块中只能有一个export default
#### 3、一个模块中可以同时使用export default和export
```
export var title = '小行星';
export default {
   name: '嘻嘻嘻'
}
```
#### 4、export只能使用{}形式接收，这种形式叫做按需导出
+ 一个模块可以多个export
+ 接收必须使用导出同名变量，可as改名
```
export var title = '小行星';
export var content = '哈哈哈';
export default {
   name: '嘻嘻嘻'
}

import m222, {title as title123, content} from 'test.js';
//m222是export default导出的内容
```
### 十二、scoped原理（css属性选择器）
+ 给相关元素加上data-xxx类似的属性，`<div data-v-34d3d245></div>`，样式表中div[data-v-34d3d245]来设置样式
### 十三、依赖注入
+ provide
```
provide () {
   return {
      color: #fff,
      number: this.number
   }
}
```
+ inject  
`inject: ["color", "number"]`
+ 非响应式的  
provide中的值改变，并不会引起inject中的值更改
### 十四、自定义指令
+ bind能获取window和document但是无法获取其他dom元素，因为此时还未插入到dom树中（获取的window等中也没有相关dom元素，是获取不到的）
+ inserted就可以获取其他dom元素
+ update第一次渲染时不会触发
+ css是在script后写的就获取不到相关样式
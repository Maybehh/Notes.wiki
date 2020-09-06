一、组件
1、Vue.component
(1)全局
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

(2)局部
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

2、指令Vue.directive
(1)全局
Vue.directive("focus", {
    update() {}
})
new Vue({
   el: "#demo"
})

(2)局部
new Vue({
   el: "#demo",
   directive: {
      focus: {
         update() {}
      }
   }
})

二、html模板规则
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

三、字符串模板
不用遵循html模板规则，怎么写就怎么渲染
即可以
new Vue({
   el: "#demo",
   template: `<table><my-component></my-component></table>`
})
会成功按缩写结构渲染（table内包裹my-component）

四、组件内可以写数据
Vue.component("my-component", {
    template: `<div>我是一个组件{{count}}</div>`,
    data: function () {  //要写成函数的形式，局部，只在该组件内有效
       return {  //这个return的对象会赋给data，就和之前的形式一样了
           count: 0
       }
    }
})
### 一、做单页面应用
#### 1、__dirname是当前文件夹名
```
import home from '@/component/home';
写在webpack.base.conf.js(在build文件目录下)：
@ = resolve('src')
function resolve(dir) {
   return path.join(__dirname, '..', dir);  //'..'是上一级
}
```
#### 2、使用vue-router
##### (1)在main.js下写
```
   import home from '@/component/home';
   import document from '@/component/document';
   var router = new vueRouter({ 根组件是不变的(App.vue)
       routes: [{
           path: '/',  //加载的是根路径的时候加载home组件
           component: home  //component的值必须是组件的模板对象，不能是组件的引用名称
       }, {
           path: '/document',  //访问/document就会渲染document组件
           component: document
       }]
   })
   new Vue({
      el: '#app',
      router: router,
      template: '<App/>',
      component: {
         App: App
      }
   })
```
##### (2)在router文件夹的index.js下写所有组件
```
在main.js写import router from './router' //import的文件会执行然后获得export出来的

router文件夹的index.js：
import Vue from 'vue';
import vueRouter from 'vue-router';

Vue.use(vueRouter);
var router = new vueRouter({
    routes: [{
      path: '/',
      component: home
    }, {
      path: '/document',
      component: document
    }]
})

export default router;
```
#### 3、导航栏例子
+ 哈希#解释详见https://www.cnblogs.com/joyho/articles/4430148.html
##### (1)哈希值
```
App.vue的template有
<a href="#/about">about</a>

路由配置：
var router = new vueRouter({
    routes: [{
      path: '/about',
      component: about
    }, {
      path: '/document',
      component: document
    }]
})
```
##### (2)其他模式
```
<a href="/about">about</a>

var router = new vueRouter({
    mode: 'history', //默认是hash
    routes: [{
      path: '/about',
      component: about
    }, {
      path: '/document',
      component: document
    }]
})
```
###### 1、会跳转，hash模式就不会跳转，history要和后台配合
```
<li><router-link to="/home">home</router-link></li>
会自动注入一个点击事件（默认是a标签）
写成这个格式就不会跳转了，在渲染时会变成<a href="/home></a>
并且这个格式下的哈希模式，在渲染时会变成<a href="#/home></a>
```
###### 2、在点击之后还会自动添加两个class类名到a标签上，class="router-link-exact-active router-link-active" 只要给这两个类名添加样式就可以改变了
点击其他的时候该元素本身的类名会自动去除
###### 3、类名全局配置：
```
var router = new vueRouter({
    linkActiveClass: 'ac',  //把router-link-active这个类名变成ac了
    mode: 'history', //默认是hash
    routes: [{
      path: '/about',
      component: about
    }, {
      path: '/document',
      component: document
    }]
})
```
###### 4、类名局部配置
`<li><router-link to="/home" active-class="cac">home</router-link></li>`
单独设置点击时该router-link-active这个类名变成cac，其他的在该router内的还是ac

###### 5、修改元素类型
`<li><router-link to="/home" active-class="cac" tag="div">home</router-link></li>`
这个时候就会被渲染成div元素了（其他不变，类名和点击事件仍然会注入）

###### 6、可以包裹其他元素
```
<router-link to="/home" active-class="cac" tag="li">
  <i>你好</i>
  home
</router-link>
```
### 二、引入多个css可以在一个新css文件里@import '...' 引入其他css文件，则html只需要引入import该新css

### 三、重定向
```
var router = new vueRouter({
    routes: [{
      path: '/about',
      component: about
    }, {
      path: '/document',
      component: document
    }, {
      path: '*',  //当上面的全部没有匹配到时，就会渲染error组件（做404提示等）
      //component: error

      redirect: '/home' //重定向，当都没有匹配到时，就会匹配path: '/home'
      redirect: {  //还可以写成对象形式
         path: '/home',
         query: {}  //加值，在url后加数据，即?...&...
      }
      redirect(to){  //根据点击的目的位置改变
         if(to.path === "/123") {
              return '/home'
         }else if(to.path === "/456") {
              return '/document'
         }else {
              return '/about'
         }
      }
    }]
})
```
### 四、匹配问题
```
<router-link to="/" active-class="cac" tag="li"> 跳转根
var router = new VueRouter({  匹配根
    routes: [{
      path: '/',
      component: home  
    }, ...]
})
在匹配的时候，因为匹配后续哪一个都会先匹配到/，因此结果根和具体的位置都会匹配（都会加上class等，因为页面只能有一个（不管写了多少个router-view标签，匹配的结果是对应router-view标签的），所以渲染页面会是具体的位置那个）

<router-link to="/" active-class="cac" tag="li" exact>
<router-link to="/image" active-class="cac" tag="li" exact>
加上exact就会精确匹配到目的位置，当访问/image时，因为/是精准匹配，因此不会激活<router-link to="/" active-class="cac" tag="li" exact>
```
### 五、`<router-link to="/" active-class="cac" tag="li" event="mouseover">`
mouseover的时候就会开始跳转to，路由开始监听匹配

### 六、`<router-link :to="{path: '/'}" active-class="cac" tag="li">`

### 七、`<router-link :to="{name: 'about'}" active-class="cac" tag="li">`
```
var router = new VueRouter({
    routes: [{  //就不用匹配一大长串了，只匹配name就可以了
      path: '/about/1/2/3/4',
      name: 'about',
      component: about
    }, ...]
})
```
### 八、子路由
#### (1)
+ 路径匹配是/...的格式，前面一定有/
+ 每次匹配会把文档里的router-view全部重新匹配，因此每个路由得把所有router-view都声明匹配哪个组件
+ 子路由匹配的组件是渲染在父路由的组件下的
```
//整个过程：
//1、点击home，渲染home组件在#app中的<router-view></router-view>
//2、点击work, 渲染work组件在home组件中的<router-view></router-view>
//
//其他易出错的情况：
//1、<template id='children'>
//      <router-link to="/work">work</router-link>
//      <router-link to="/study">study</router-link>
//      <router-link to="/hobby">hobby</router-link>
//      <router-view></router-view>
//   </template>
//  router同正确例子的写法
// 这样子路径是/work，渲染在#app中的<router-view></router-view>，但在router中 找不到该匹配路由，因此不显示
//
//2、<template id='children'>
//      <router-link to="/home/work">work</router-link>
//      <router-link to="/home/study">study</router-link>
//      <router-link to="/home/hobby">hobby</router-link>
//      <router-view></router-view>
//   </template>
//   
//   var router = new VueRouter({
//      routes: [
//           { path: '/home', component: home },
//           { path: '/home/work', component: work }
//      ]
//   })
// 这样子路径是/home/work，渲染在#app中的<router-view></router-view>，是work组件
//
// 3、不写home组件，直接写
// <div id='app'>
//   <router-link to="/home/work">work</router-link>
//   <router-view></router-view>
// </div>
// 会渲染，work组件必须是在/home路由匹配组件里的<router-view></router-view>渲染，此时路径是/home/work，首先匹配到/home，home组件渲染在#app中的<router-view></router-view>，此时继续匹配子路由，work组件在home组件里的<router-view></router-view>渲染
//
// 3.1、在3的基础上，把home组件变成'<h1>home</h1>'，home组件里没有router-view，因此work组件渲染失败，但是home组件渲染成功，且不会因work组件匹配失败而不渲染
//
// 4、router中
//var router = new VueRouter({
//    routes: [{
//      path: '/home',
//      name: 'home',
//      component: home,
//      children: [{
//          path: '/study',  //加了/之后是在根目录下匹配，此时路径是/study，不管当前的前缀父路由，即相当于在routes: []中增加了{ path: '/study', component: study }
//          component: study
//      }]
//    }]
//});
//
//5、router中
//var router = new VueRouter({
//    routes: [{
//      path: 'home',   //这里前面没有/，不渲染，./也不渲染
//      component: home
//    }]
//});

<div id='app'>
   <router-link to="/home">home</router-link>
   <router-view></router-view>
</div>

<template id='children'>
   <router-link to="/home/work">work</router-link>
   <router-link to="/home/study">study</router-link>
   <router-link to="/home/hobby">hobby</router-link>
   <router-view></router-view>
</template>

// work、study、hobby三个组件只能渲染在home组件中的router-view
var home = {
   template: '#children'
}
var work = {
   template: '<h1>work</h1>'
}
var study = {
   template: '<h1>study</h1>'
}
var hobby = {
   template: '<h1>hobby</h1>'
}

var router = new VueRouter({  匹配根
    routes: [{
      path: '/home',  //会自动加/，即'/home/'
      name: 'home', //此时给这里就不太准确了，会有警告
      component: home,
      children: [{
          path: '',  //默认进入work  /home/
          name: 'home',    //这里就不会报错
          component: work
      }, {
          path: 'study',
          component: study
      }]
    },...]
});

new Vue({
      el: '#app',
      router: router
})
```
#### (2)精准匹配问题
<router-link to="/about/" exact></router-link>

### 九、回到上一页时的浏览位置（刷新本页的时候会自动定位到上次浏览的位置，浏览器为我们做到了这一点，但回退和前进页面并没有做到）
```
var router = new VueRouter({
    linkActiveClass: 'ac',
    mode: 'history', //只在history模式下有效
    scrollBehavior(to, from, savedPosition) {  //通过记录位置实现前进回退定位
        if(savedPosition) {
             return savedPosition;
        }else {
             return {x: 0, y: 0};
        }
    },
    routes: [{
      path: '/about',
      component: about,
      children: [{
          path: '',
          name: 'home',
          component: work
      }]
      }, {
      path: '/document',
      component: document
    }]
})
```
### 十、滚动与哈希值
```
会自动定位到url的锚点(#..)处
scrollBehavior(to, from, savedPosition) { //得有滚动条才会触发
    if(to.hash) {
       return {
          selector: to.hash
       }
    }
}
```
### 十一、参数
```
<router-link to="/login?id=10&name=zs">登录</router-link>
path的匹配规则不用修改，不用增加参数之类的
var login = {
    template: '<h1>登录 --- {{ $route.query.id }}</h1>',  //或者{{ this.$route.query.id }}也可以
    data () {
       return {
          
       }
    },
    created () {
       console.log(this.$route.query.id);
    }
}
```
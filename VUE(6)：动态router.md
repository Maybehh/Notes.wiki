### 一、获取数据
```
user.vue:
<router-link v-for="item in userList" :to="'/user/' + item.id">{{item.name}}</router-link>
<script>
var userList = [{
   id: 1,
   name: 'llw',
   sex: 'male',
   hobby: 'female'
}, {
   id: 2,
   name: 'llw',
   sex: 'male',
   hobby: 'female'
}, {
   id: 3,
   name: 'llw',
   sex: 'male',
   hobby: 'female'
}]

export default {
   data() {
      return {
         userList: userList,
         userInfo: {}
      }
   }
}
</script>
```
### 二、动态获取路由
```
index.js
{
   path: '/user/:id/:name',  //:id代表是可变的，看路由后面接的是啥，如/user/1/ls， 则在$route.params.id就会是1，在$route.params.name就会是ls，  :后面写啥最后的params.就是啥
}
```
### 三、钩子函数created()（在组件渲染完成后会自动执行）
```
user.vue:
<template>
    <div>
       <p>姓名：{{userInfo.name}}</p>
       <p>性别：{{userInfo.sex}}</p>
       <p>爱好：{{userInfo.hobby}}</p>
    </div>
</template>

export default {
    data() {
      return {
         userList: userList,
         userInfo: {}
      }
    }
    created() { //在组件加载完后执行一次，因此组件加载完后内部有其他操作更换id之类的，就不会触发created()
        var id = this.$route.params.id;
        if(id) {
            var userList = this.userList.filter(function (item) {
                return id == item.id
            })[0];
            this.userInfo = userList;
        }else {
            this.userInfo = {};
        }
    }
}
```
### 四、watch实时监控
```
export default {
    watch: {
       // '$route.path': function (newVal, oldVal) {}
       $route(to, from, next) {  //变换路由时会触发
          var id = this.$route.params.id;
          if(id) {
              var userList = this.userList.filter(function (item) {
                  return id == item.id
              })[0];
              this.userInfo = userList;
          }else {
              this.userInfo = {};
          }
      }
    }
}
```
### 五、url拼接数据
user.vue
#### 1、`<router-link to="/user/1?info=follow" exact></router-link>`
```
{{$route.query}}
结果是{'info': 'follow'}
```
#### 2、直接写查询字符串就会直接加到url后
`<router-link to="?info=follow" exact></router-link>`
点击后url后面就会加上?info=follow

#### 3、`<router-link :to="{path: ''（在当前目录下，有写其他的话就是拼接在后面）, query: {info: 'follow', a: '1'}}" exact>它的分享</router-link>`
点击后会在url后加上?info=follow&a=1
### 六、动画切换效果
```
<transition>
   <router-view></router-view>
<transition>
```
#### 1、默认模式
```
<style>  //切换时，to和from的router-view的两个组件，to组件会加上v-enter/v-enter-to和v-enter-active三个类名，from组件会加上v-leave/v-leave-to和v-leave-active三个类名，并且是同时进行的
  .v-enter{ //to组件进来前的样式
     opacity: 0;
  }
  .v-enter-to{ //to组件进来后的样式
     opacity: 1;
  }
  .v-enter-active{  //to组件整个变化过程所用的时间
     transition: 1s 
  }
  .v-leave{
     opacity: 1;
  }
  .v-leave-to{
     opacity: 0;
  }
  .v-leave-active{
     transition: 1s;
  }
</style>
```
#### 2、加入name变换方式
```
<transition name="left">
   <router-view></router-view>
<transition>
这个时候加的类名就是left-enter, left-enter-to等了
.left-enter{
   transform: translateX(100%);
}
....
```
#### 3、`<router-view class="center"></router-view>`
所有组件内的东西都会加上center类名
#### 4、更改mode
```
<transition name="left" mode="out-in">
   <router-view></router-view>
<transition>
先out再in 等out结束了才会in，这个时候就不会同时了
```
#### 5、根据位置进行左右滑动
```
动态改变name值
<transition name="name">
   <router-view></router-view>
<transition>

routes: [{
   path: '/',
   name: 'home',
   meta: {  //注意有子路由的要精确应该给子路由设置meta
      index: 0
   },
   component: home
}, ...]

路由改变meta就会变

App.vue:
data() {
   return { 
      msg: 'llw',
      name: 'left'
   }
}
watch: {
   $route(to, from) {  //监测url
      if(to.meta.index < from.meta.index) {
         this.name = 'right';
      }else {
         this.name = 'left';
      }
   }
}
```
### 七、路由栈
#### 1、$router
```
methods() {
   go() {
      this.$router.forward();
   },
   back() {
      this.$router.back();
   },
   push() {
      this.$router.push('/about');
   },
   replace() { //替换当前路由
      this.$router.replace('/user');
   }
}
```
### 八、钩子函数$router
#### 1、全局
```
var router = new vueRouter({
   routes: [{
       
});
router.beforeEach(function(to, from, next){
   if(to.meta.login) {  //要跳转的得有login才能判断跳转
      next();  //有next()才会有跳转，不写就不会跳转
   }else {
      next('/about');  //跳转到/about
   }
})
```
#### 2、局部
```
在路由里写
var router = new vueRouter({
   routes: [{
      path: '/about',
      component: about,
      beforeEnter(to, from, next) {
         next();  //允许其他页面可以跳转到about页面
      } 
   }]
});
```
#### 3、在组件里写
```
export default {
   beforeRouteEnter(to, from, next) {  //因为是在组件创建之前执行的，因此找不到this，通过传回调函数给next来访问组件实例，在导航变化时执行回调，把组件实例作为回调方法的参数
      next(vm => {  //vm是当前组件的实例
          console.log(vm);
      })
   }
}
```
### 九、渲染两个不同的组件
```
<router-view name="slider"></router-view>
<router-view></router-view>

在routes: [{
   path: '/about',
   ...,
   components: {
      slider: slider,  //有name会自动匹配相应的组件
      default: about   //没有写name的默认会渲染default的about组件
   }
}]
```
### 十、监听文本框输入变化实时输出
#### 1、使用对文本框监听keyup
#### 2、watch监听拼接属性
#### 3、computed计算属性
一、获取数据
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

二、动态获取路由
index.js
{
   path: '/user/:id',  //:id代表是可变的，看路由后面接的是啥，如/user/1， 则在$route.params.id就会是1，  :后面写啥最后的params.就是啥

三、钩子函数created()（在组件渲染完成后会自动执行）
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

四、watch实时监控
export default {
    watch: {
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

五、url拼接数据
user.vue
1、<router-link to="/user/1?info=follow" exact><router-link>
{{$route.query}}

结果是{'info': 'follow'}

2、直接写查询字符串就会直接加到url后
<router-link to="?info=follow" exact><router-link>
点击后url后面就会加上?info=follow

3、<router-link :to="{path: ''（在当前目录下，有写其他的话就是拼接在后面）, query: {info: 'follow', a: '1'}}" exact>它的分享<router-link>
点击后会在url后加上?info=follow&a=1

六、动画切换效果
<transition>
   <router-view></router-view>
<transition>
1、默认模式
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

2、加入name变换方式
<transition name="left">
   <router-view></router-view>
<transition>
这个是时候加的类名就是left-enter, left-enter-to等了
.left-enter{
   transform: translateX(100%);
}
....

3、<router-view class="center"></router-view>
所有组件内的东西都会加上center类名

4、更改mode
<transition name="left" mode="out-in">
   <router-view></router-view>
<transition>

先out再in 等out结束了才会in，这个时候就不会同时了

5、根据位置进行左右滑动
动态改变name值
<transition name="name">
   <router-view></router-view>
<transition>

routes: [{
   path: '/',
   name: 'home',
   meta: {  //注意有子路由的要精确给子路由设置meta
      index: 0
   },
   component: home
}, ...]

路由改变meta就会变

App.vue:
watch: {
   this.$route() {
      
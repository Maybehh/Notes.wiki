1、__dirname是当前文件夹名
import home from '@/component/home';

写在webpack.base.conf.js(在build文件目录下)：
@ = resolve('src')
function resolve(dir) {
   return path.join(__dirname, '..', dir);  //'..'是上一级
}

2、(1)在main.js下写
   import home from '@/component/home';
   import document from '@/component/document';
   var router = new vueRouter({ 根组件是不变的(App.vue)
       routes: [{
           path: '/',  //加载的是根路径的时候加载home组件
           component: home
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

(2)在router文件夹的index.js下写所有组件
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
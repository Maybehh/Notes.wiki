一、vuex是什么
1、vuex是一个专为vue.js应用程序开发的状态管理模式
2、采用集中式存储管理应用的所有组件的状态
3、并以相应的规则保证状态以一种可预测的方式发生变化

二、状态
1、组件内部状态：仅在一个组件内使用的状态
2、应用级别状态：多个组件公用的状态

三、vuex使用
1、安装vuex模块
npm install vuex --save
2、作为插件使用
Vue.use(Vuex)
3、定义容器
new Vuex.Store()
4、注入根实例
{
  store,
}

四、vue核心概念
1、store：类似容器，包含应用的大部分状态
         一个页面只能有一个store
         状态存储是响应式的
         不能直接改变store中的状态，唯一的途径是显示的提交mutations
2、state：包含所有应用级别状态的对象
3、getters：在组件内部获取store中状态的函数
4、mutations：唯一修改状态的事件回调函数
5、actions：包含异步操作、提交mutations改变状态
6、modules：将store分割成不同的模块

五、使用
1、store下的index.js：
import Vue from 'vue';
import Vuex from 'vuex';
Vue.use(Vuex);

var store = new Vue.Store({
    state: {
       count: 100;
    }
})

export default store;

2、main.js引入
import store from './store'

new Vue({
    ...,
    store,
    ...,
})

3、取
在组件中：
<span>{{num}}</span>

export default {
    computed() {
       num() {
          return this.$store.state.count;
       }
    }
}

4、
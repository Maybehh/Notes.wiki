### 一、vuex是什么
#### 1、vuex是一个专为vue.js应用程序开发的状态管理模式
#### 2、采用集中式存储管理应用的所有组件的状态
#### 3、并以相应的规则保证状态以一种可预测的方式发生变化
### 二、状态
#### 1、组件内部状态：仅在一个组件内使用的状态
#### 2、应用级别状态：多个组件公用的状态
### 三、vuex使用
#### 1、安装vuex模块
`npm install vuex --save`
#### 2、作为插件使用
`Vue.use(Vuex)`
#### 3、定义容器
`new Vuex.Store()`
#### 4、注入根实例
```
{
  store,
}
```
### 四、vue核心概念
#### 1、store：类似容器，包含应用的大部分状态
+ 一个页面只能有一个store
+ 状态存储是响应式的
+ 不能直接改变store中的状态，唯一的途径是显示的提交mutations
#### 2、state：包含所有应用级别状态的对象
#### 3、getters：在组件内部获取store中状态的函数
#### 4、mutations：唯一修改状态的事件回调函数
#### 5、actions：包含异步操作、提交mutations改变状态
#### 6、modules：将store分割成不同的模块
### 五、使用
#### 1、store下的index.js：
```
import Vue from 'vue';
import Vuex from 'vuex';
Vue.use(Vuex);

var store = new Vue.Store({
    state: {
       count: 100;
    }
})

export default store;
```
#### 2、main.js引入
```
import store from './store'

new Vue({
    ...,
    store,
    ...,
})
```
#### 3、取
```
在组件中：
<span>{{num}}</span>

export default {
    computed() {
       num() {
          return this.$store.state.count;
       }
    }
}
```
#### 4、改state
```
var store = new Vue.Store({
    state: {
       count: 100;
    },
    mutations: {  //每一个mutation方法只接受两个参数，多个参数装在一个对象中后传对象
       addMutations(state, payload) { //是上面的局部的state
           state.count += payload.a;
       }
    }
})

组件里：
export default {
  methods: {
      add() {
        this.$store.commit('addMutations', {a: 5})
      }
  }
}
```
#### 5、mutations里面写的函数必须是同步的，才可以正确跟踪
#### 6、actions实现异步函数提交
```
组件里：
export default {
  methods: {
      add() {
        this.$store.dispatch('addActions')
      }
  }
}

store文件下的index.js
var store = new Vue.Store({
    state: {
       count: 100;
    },
    mutations: {
       addMutations(state, payload) { //是上面的局部的state
           state.count += payload.a;
       }
    },
    actions: {
       addActions(context) {
           setTimeout(() => {
              context.commit('addMutations', {a: 5});
              context.dispatch('ajaxAction', {name: 'llw'});  //再触发一次异步请求
           }, 1000)
       },
       ajaxAction(context, obj) {
           console.log(obj);
       }
    }
})
```
#### 7、getters
+ 注意方法调用和属性调用的区别（缓存与否）
+ 方法调用需要使用()，不然无法调用
+ v-model与getters：
    - 只能是store赋值给v-model指定的value，v-model指定的value无法改变store，而仅仅是改变store赋的值
    - 当通过操作使v-model指定的值改变了，该value最后的结果就是操作所改变的值，而store不会有任何改变，但store赋给value的值也会被相继改变
    - store相当于起到了一个给v-model赋初值的效果
    - 当通过一系列的操作如$store.getters.getId()[id]得到的值才是与v-model绑定的，而不是这一系列操作与v-model绑定
    - 当通过属性调用读取时，该操作结果得到的值与v-model绑定，会出现缓存，下一次再读取这一系列操作读取的值就是从缓存读出来的，而不是从store刚获取的值
```
store文件下的index.js
var store = new Vue.Store({
    state: {
       count: 100;
    },
    getters: {
       filterCount(state) {
          return state.count > 220 ? 220 : state.count
       }
    }
})

组件中
<span>{{num}}</span>
<script>
export default {
  computed: {
      num() {
         return this.$store.getters.filterCount
      }
  },
  methods: {
      add() {
        this.$store.dispatch('addActions')
      }
  }
}
</script>
```
### 六、辅助函数
#### 1、mapState
```
在组件中：
import {mapState} from 'vuex'  //mapstate()后返回一个对象
(1)
export default {
   computed: mapState({
      num: 'count'  //会去state中获取count后赋给num
   })
}

(2)
export default {
   computed: mapState({
      num(state) { //是该页面中的唯一的那个state
         return state.count + 100;
      }
   })
}

(3)
export default {
   computed: mapState({
      count: 'count'  //获取state里的count赋给该组件的count变量
   })
}

(4)
export default {
   computed: mapState(['count', 'list'])  //获取state里的count赋给该组件的count变量
}
```
#### 2、...
```
export default {
   computed: {
      ...mapState(['count']),  //把mapState()后的对象里的属性放到computed中
      name() {}
   }
}
```
#### 3、mapGetters
```
import {mapState, mapGetters} from 'vuex'
export default {
   computed: {
      ...mapState(['count']),
      ...mapGetters(['filterCount'])
   }
}
```
#### 4、mapMutations
```
export default {
   methods: {
      ...mapMutations({
          de: 'deMutations'
      })
   }
}

传参就只能是de去传参了
@click="de({n: 20})"
```
#### 5、mapActions
```
export default {
   methods: {
      ...mapMutations({
          de: 'deMutations'
      }),
      ...mapActions({
          add: 'addActions'
      })
   }
}
```
### 七、实例
以往传数据是需要一父多子组件之间配合后相互传来传去，比较复杂  
使用vuex就会比较方便
### 八、axios //get后返回promise对象
```
store的index.js中：（要先npm i axios --save）
import axios from 'axios'
var store = new Vue.Store({
    state: {
       list: []
    },
    mutations: {
       listMutations(state, list) {
           state.list = list
       }
    },
    actions: {
       addActions(context) {
           setTimeout(() => {
              context.commit('addMutations', {a: 5});
              context.dispatch('ajaxAction', {name: 'llw'});  //再触发一次异步请求
           }, 1000)
       },
       ajaxAction(context, obj) {
           console.log(obj);
       },
       getList({commit}) {
          axios.get('...').then(function (data) {
              commit('listMutations', data.data);
          })
       }
    }
})

组件里：
<li v-for="item in listData" ...></li>

computed: {
    listData() {
        return this.$store.state.list
    }
},
created() {
    this.$store.dispatch('getList');
}
```
### 九、模块化
```
store的index.js
var selectModule = {   //一个组件中所用的store模块
    state: {...},
    mutations: {...},
    actions: {...}
}

在store中：
var store = new Vue.Store({
    modules: {
       a: selectModule,
       b: ....
       c: ....
    }
})

在组件中：
获取需要改为：
computed: {
   listData() {
       return this.$store.state.a.list
   }
}

触发mutations不用改，因为触发时所用数据state是局部的对应相应组件store模块里的state
```
### 十、分离文件
```
把每个组件的store模块放在一个独立的js文件(store文件夹下)后导出
import axios from 'axios'
var selectModule = new Vue.Store({});
export default selectModule;

在store的index.js
import selectModule from './selectModule'
```
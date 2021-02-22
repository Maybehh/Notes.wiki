### 一、生命周期阶段
#### 1、static defaultProps = {}
+ 初始化props属性默认值，作用是防止组件中某些必须的属性，外界没有传递的时候报错的问题
```
class Count extends React.Component {
   constructor () {
      this.state = {}
   }
   
   static defaultProps = {
        initCount: 0
   }
   
   render () {
   }
}

<Count initCount={3}></Count>
<Count></Count>    //没有传initCount，因此组件内部设置initCount的默认值0
```
#### 2、组件创建阶段（一个组件的生命中只执行一次）
##### 2.1、this.state = {}
+ 初始化组件的私有数据
##### 2.2、componentWillMount
+ 组件Dom元素将要被挂载在页面上
+ 此时，虚拟DOM还未被创建，也没有挂载在页面上
##### 2.3、render
+ 进入render开始创建DOM元素
+ render执行完，虚拟DOM元素创建完毕，但还未挂载在页面上
##### 2.4、componentDidMount
+ 组件已完成挂载，此时state上的数据、内存中的虚拟DOM以及浏览器中的页面已经完全保持一致了
+ 组件创建阶段结束，页面第一次渲染好
#### 3、组件运行阶段
##### 3.1 两种情况：
+ props更新
+ state更新
##### 3.2 props更新
+ **3.2.1 componentWillReceiveProps** 
    - props值已经更新，组件准备接收新的props值
+ **3.2.2 shouldComponentUpdate** 
    - 组件是否需要被更新，返回true则进入下一步，返回false则取消，组件回到正常运行阶段
+ **3.2.3 componentWillUpdate** 
    - 在shouldComponentUpdate的返回结果是true的情况下执行
    - 组件将要被更新，此时组件还没有被更新
+ **3.2.4 render** 
    - 重新渲染内存中的虚拟DOM对象
    - 当render调用完毕，虚拟DOM树已经和组件的state、props等保持一致，都是最新的，但是页面还是旧的
+ **3.2.5 componentDidUpdate** 
    - 组件已经完成了更新，此时页面也是最新的
##### 3.3 state更新
+ **3.3.1 shouldComponentUpdate** 
    - 组件是否需要被更新，返回true则进入下一步，返回false则取消，组件回到正常运行阶段
+ **3.3.2 componentWillUpdate** 
    - 在shouldComponentUpdate的返回结果是true的情况下执行
    - 组件将要被更新，此时组件还没有被更新
+ **3.3.3 render** 
    - 重新渲染内存中的虚拟DOM对象
    - 当render调用完毕，虚拟DOM树已经和组件的state、props等保持一致，都是最新的，但是页面还是旧的
+ **3.3.4 componentDidUpdate** 
    - 组件已经完成了更新，此时页面也是最新的
#### 4、组件卸载阶段（一个组件的生命中只执行一次）
+ componentWillUnmount
    - 这个函数中，组件仍然可以使用，还没有开始卸载
### 二、static propTypes = {}
+ react v.15.*之前，prop-types还和react包在一起，v.15.*之后，官方就把类型校验模块prop-types单独抽取为一个包
```
import ReactTypes from 'prop-types'

class Count extends React.Component {
   constructor () {
      this.state = {}
   }
   
   static defaultProps = {
        initCount: 0
   }
   
   static propTypes = {
        initCount: ReactTypes.number  //定义initCount为number类型，当传入的值不是number类型是，控制台会有警告
   }
   
   render () {
   }
}
```
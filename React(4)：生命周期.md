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
+ 可以访问this.props
+ 可以访问this.state
+ 可以访问组件中的实例方法
+ 等同于vue中的created
```
class Per ... {
    render () {
    }
    
    componentWillMount () {
        this.myFunc()
    }
    
    myFunc () {
    }
}
```
##### 2.3、render
+ 进入render开始创建DOM元素
+ render在return前虚拟DOM还没有开始创建
+ render执行完，虚拟DOM元素创建完毕，但还未挂载在页面上
##### 2.4、componentDidMount
+ 组件已完成挂载，此时state上的数据、内存中的虚拟DOM以及浏览器中的页面已经完全保持一致了
+ 组件创建阶段结束，页面第一次渲染好
+ 最早可操作dom元素的阶段
#### 3、组件运行阶段
##### 3.1 两种情况：
+ props更新
+ state更新
##### 3.2 props更新
+ **3.2.1 componentWillReceiveProps** 
    - props值已经更新，组件准备接收新的props值
    - 子组件第一次被渲染到页面上的时候，不会触发这个函数
    - 在函数中使用this.props.pmsg获取的是上一次的值而不是最新的值
        * 要获得最新的值使用nextProps
          ```
          componentWillReceiveProps(nextProps)
          ```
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
    - 通过this.state/this.props获取的状态是上一次的值而不是最新的值
    - 获取最新的值
    ```
    class Per ... {
      render () {
      }
    
      shouldComponentUpdate(nextProps, nextState) {
          //nextProps是最新的props值
          //nextState是最新的state值
      }
    }
    ``` 
+ **3.3.2 componentWillUpdate** 
    - 在shouldComponentUpdate的返回结果是true的情况下执行
    - 组件将要被更新，此时组件还没有被更新，内存中的虚拟DOM和页面上的DOM都是旧的
    - 通过this.refs获取dom元素
    ```
    render () {
       return <div>
          <h3 ref="h3Title"></h3>
       </div>
    }
    componentWillUpdate () {
       console.log(this.refs.h3Title.innerHTML)
    }
    ```
+ **3.3.3 render** 
    - 重新渲染内存中的虚拟DOM对象
    - 当render调用完毕，虚拟DOM树已经和组件的state、props等保持一致，都是最新的，但是页面还是旧的
+ **3.3.4 componentDidUpdate** 
    - 组件已经完成了更新，此时页面也是最新的
#### 4、组件卸载阶段（一个组件的生命中只执行一次）
+ componentWillUnmount
    - 这个函数中，组件仍然可以使用，还没有开始卸载
#### 5、组件生命周期的执行顺序：
+ Mounting: 
    - constructor()
    - componentWillMount()
    - render()
    - componentDidMount()
+ Updating:
    - componentWillReceiveProps(nextProps)  //获取旧的用this.props
    - shouldComponentUpdate(nextProps, nextState)  //获取旧的用this.props/state
    - componentWillUpdate(nextProps, nextState)  //获取旧的用this.props/state
    - render()
    - componentDidUpdate(prevProps, prevState)
+ Unmounting:
    - componentWillUnmount()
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
### 三、事件绑定
+ 组件内的render函数、生命周期函数、constructor函数里面的this都是指向组件实例
+ 组件内的render函数this指向组件实例
```
render () {
    return <div>
       <input type="button" onClick={this.myFunc}>
    </div>
}
```
+ 组件内调用实例方法的this指向注意
```
render () {
    return <div>
       <input type="button" onClick={this.myFunc}>
    </div>
}

myFunc () {   //普通方法，函数内部的this是undefined（es6中的普通方法中的this都是指向undefined的）
    this.setState({
        count: this.state.count++;
    })
}
想正常改变组件内state，改用箭头函数
myFunc = () => {   //当按钮点击时调用该函数，此时函数内部的this指向组件实例
    this.setState({
        count: this.state.count++;
    })
}
```
### 四、绑定this
+ 在react或vue中，onclick引用定义在组件里的方法，当点击时触发的方法里，this仍是按照组件内部规定的this指向，而不会像原生js一样指向目标元素
+ onClick={this.myFunc()}  不能加括号，加了就是立即执行，因此要传参就必须加个函数包裹一下，vue中加不加括号都不会立即执行
+ jsx中写在组件里的普通方法中的this指向undefined，且只要没绑定就会一直是undefined
+ es6 class中的普通和静态方法中的this都是指向undefined的，且只要没绑定就会一直是undefined
```
class Person {
     constructor() {
        this.name = 'hh'
     }
     static print () {
        console.log(this)
     }
}
var {print} = Person; 
print();  //这里的this不会绑给window
结果是undefined
Person.print()
结果是打印Person类

class Person {
     constructor() {
        this.name = 'hh'
     }
     print () {
        console.log(this)
     }
}
var per = new Person();
per.print()
结果是打印per（即Person实例）
var {print} = per;
print()  //这里的this不会绑给window
结果是undefined
```
+ es6 class中使用 p.print()（即实例.方法()）调用的话，this就绑定给实例了（也可以类.静态方法，this就绑定给类了），当然组件不能这么用
+ 注意以下两种区别：
    - onClick={this.myFunc} 这里this指向组件实例，只是把组件实例里的方法暴露给onClick引用，并没有给myFunc函数里的this绑定，仍然是undefined
    - onClick={() => {this.myFunc('a', 'b')}} 这里给myFunc函数里的this绑定上了组件实例，这里的方法是组件实例去调用的
#### 1、上面的箭头函数
#### 2、onClick里bind
+ call和apply修改完this后会立即调用，bind修改完this后不会立即调用
+ bind的第2个参数（包含第2个参数）开始都是传入函数的参数
```
<input onClick={this.myFunc.bind(this)}>
myFunc () {   //普通方法，函数内部的this是undefined
    this.setState({
        count: this.state.count++;
    })
}
```
#### 3、constructor里bind
+ bind函数调用结果有一个返回值，是被改变了this指向的函数的拷贝
+ bind不会改变原函数的this指向
```
<input onClick={this.myFunc}>
constructor () {
    this.state = {}
    this.myFunc = this.myFunc.bind(this)
}
```
#### 4、箭头函数里调用
```
<input onClick={() => {this.myFunc('a', 'b')}}>
myFunc (a, b) {
    this.setState({
        count: this.state.count++;
    })
}
```
### 五、数据传输
+ react中并没有实现双向绑定，仅仅实现M层向V层的数据传输
+ 在使用文本框时，如果有写value属性但没有绑定onChange事件或写上readOnly则会有警告，此时的文本框是只读的
+ 这里的onChange效果有点像oninput事件
+ 写上readOnly警告会消失，此刻就显式设置上了只读（之前是隐式默认只读）
+ 写上onChange警告会消失且文本框可读可写，但是因为value已经绑定死了，因此可以输入，会触发onChange事件，文本框内容会变，但是一会就又变回去了，以肉眼看到的效果就是文本框内容一直不变
+ 获取文本框中最新文本的3种方式：
    - document.getElementById
    - ref
    - 事件对象的参数e
+ 模拟双向绑定：
```
<input type="text" value={this.state.msg} onChange={this.txtChanged} ref="txt"/>

txtChange = (e) => {
   this.setState({
       msg: e.target.value
   })
}
```
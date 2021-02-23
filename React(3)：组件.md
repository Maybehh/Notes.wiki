### 一、组件
+ 在React中，构造函数就是一个最基本的组件
+ 如果想要把组件放到页面中，可以把构造函数的名称当作组件的名称，以HTML标签的形式引入页面中即可
```
注意：React在解析所有的标签的时候，是以标签的首字母来区分的，如果标签的首字母是小写，那么就按照普通的HTML标签来解析，如果首字母是大写，则按照组件的形式去解析渲染
function Hello () {   //这里的H必须大写
   return <div>   //一定要return
       <h1>组件</h1>
   </div>
}

ReactDOM.render(<div>
     <Hello></Hello>
</div>, document.getElementById('app'));
```
### 二、给组件传数据
#### 1、props
+ 通过props得到的任何数据都是只读的，不能重新赋值
```
//在组件中，如果想要使用外部传过来的数据，必须显式地在构造函数参数中，定义props属性来接收
//参数可以换名字，不一定要以props命名
function Hello (props) {
   console.log(props.name);  //得到传给Hello组件的name属性的值
   return <div>
       <h1>组件{props.name}</h1>
   </div>
}

var person = {
    name: 'gg',
    age: 22,
    gender: '男',
    address: '北京'
}

ReactDOM.render(<div>
     <Hello name={person.name} age={person.age} gender={person.gender} address={person.address}></Hello>
</div>, document.getElementById('app'));
```
#### 2、...传值
```
ReactDOM.render(<div>
     <Hello {...person}></Hello>
</div>, document.getElementById('app'));
```
#### 3、父组件向子组件传递方法
+ 一样使用props传递
```
//父组件
<Son reload={this.load}></Son>

//Son组件中
this.props.reload()
//注意里面的this指向，如果在父组件中已绑定了this或者未绑定是undefined，那么在子组件中使用时的this也是指向父组件中已经绑定好的或者未绑定是undefined（除非在子组件中子组件自己重新绑定）
```
#### 4、分离组件
```
//Hello.js中：
import React from 'react';

function Hello (props) {
   return <div>
       <h1>组件{props.name}</h1>
   </div>
}

export default Hello
```
+ 想要有提示符就把文件类型改成jsx
+ 需要插件解析Hello.jsx文件后缀
```
{ 
   test: /\.jsx?$/,
   use: 'babel-loader',
   exclude: /node_modules/
}.
```
#### 5、class
**1. class基本使用**
```
class Per {
    // 在每个class类内部，都有一个 constructor 构造器，如果没有显式定义构造器，那么类内部默认都有个看不见的constructor
    // constructor 的作用，就好比之前的function Person () {}
    // 每当new创建class实例的时候，必然会优先调用 constructor 构造器
    constructor (name, age) {
        this.name = name;
        this.age = age;
    }

    say () {   //实例方法，通过 new 出来的对象调用或Per.prototype.say
        
    }

    static info = 123;   //静态属性，Per.info可以访问，实例不可以
  
    static sayHello () {   //静态方法，Per.sayHello()使用，实例不可以
        console.log('sayHello');
    }
}

var p2 = new Per('望多多', 22);
```
**2. class创建组件**
```
class Hello2 extends React.Component {
     render () {   //必须定义render函数以及在render函数里return一个虚拟dom或null
        return <div>
            <h1>这是使用class类创建的组件</h1>
        </div>
     }
}

ReactDOM.render(<div>
   <Hello2></Hello2>
</div>, document.getElementById('app'))
```
**3、class组件数据传递**
+ 同样this.props是只读的
```
class Hello2 extends React.Component {
     constructor (props) {   //可以改名
        super(props)   
        console.log(props);   //在constructor内访问组件传递数据
        // constructor内不能this.props 
     }
     render () {
        return <div>
            <h1>这是使用class类创建的组件{this.props.address}</h1>
        </div>
     }
}

ReactDOM.render(<div>
   <Hello2 address='San Francisco'></Hello2>
</div>, document.getElementById('app'))
```
**4、class组件私有数据**
```
class Hello2 extends React.Component {
     constructor (props) {
        super(props)   
        console.log(props)
        this.state = {   //直接通过this.state.xxx访问，可读可写
           msg: '....',
           info: '....'
        }
     }
     render () {
        return <div>
            <h1>这是使用class类创建的组件{this.props.address}</h1>
        </div>
     }
}
```
**5、有状态和无状态组件**
+ 使用function创建的组件，叫无状态组件（无私有数据state）
+ 使用class创建的组件，叫有状态组件（有私有数据state）
+ 最本质区别：有无state
+ class有自己的生命周期函数，function无自己的生命周期函数 
### 三、css
+ 加类名
+ 组件内写style
```
// 如果单位是px可省略不写单位，直接写数值，这个时候就不用以字符串写了
1、return <div style={{border: '1px solid #ccc', paddingLeft: '15px'}}>
    <h1>....</h1>
</div>

2、const boxStyle = {border: '1px solid #ccc', paddingLeft: '15px'}
return <div style={boxStyle}>
    <h1>....</h1>
</div>

3、把所有样式对象全部放进一个对象，通过 对象.具体样式对象 来设置

4、把样式对象的汇总对象导为一个独立文件
```
+ css模块化
    - 未启用模块化：
     ```
     不管在哪引入css文件，都相当于在页面的style标签里设置上样式
     //以下两者样式均会生效，但注意第二种还会得到一个导出值itemStyle 
     1、import '..css';  //导入css文件
     2、import itemStyle from '...css';   //这种格式就是模块化
     此时console.log(itemStyle) 结果是{}
     ```
    - 启用模块化：
    ```
    1、
    {
       test: /\.css$/, 
       use: ['style-loader', 'css-loader?modules']
    }

    此时itemStyle的结果是一个对象：
    {
       body: 'dfnjhuis',
       box: 'sdjewnfj'
    }
    键名是css文件中自己写的css选择器（.box之类的）
    键值是生成的对应的新类名，在组件里设置相应类名:
    return <div className={itemStyle.box}>
    </div>
    通过这样子使得类名不同来实现局域化css，而不会对页面中其他相同css选择器元素也实现相同样式
    
    2、设置产生的类名
    use: ['style-loader', 'css-loader?modules&localIdentName=[name]_[local]-[hash:5]']
    name是css文件的名字，local是相应的css选择器

    3、:global()
    在css文件中设置
    :global(.box) {
        color: #fff;
    }
    这样子这个.box就不会被重新生成类名，itemStyle对象中就没有该键名
    就会对页面中其他带有box类名的元素设置样式 color: #fff;
    ```
### 四、context
+ 父组件设置context，所有子组件包括以及层层嵌套的所有子组件都可以获得
```
//父组件中
1、在父组件中定义一个function，名为getChildContext（固定的），内部必须返回一个对象，这个对象是要共享给所有子孙组件的数据
getChildContext () {
   return {
       color: this.state.color
   }
}

2、使用属性校验，规定一下传递给子组件的数据类型，需要定义一个静态的childContextTypes（固定的）
import ReactTypes from 'prop-types'

static childContextTypes = {
   color: ReactTypes.string
}

//子孙组件中使用
3、先做属性校验，校验父组件传递过来的参数类型（固定名称，一定要先做）
static contextTypes = {
    color: ReactTypes.string
}

4、子孙组件中使用
<h5 style={{color: this.context.color}}></h5>
```
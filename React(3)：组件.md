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
//在组件中，如果想要使用外部传过来的数据，必须显式地在构造函数参数列表中，定义props属性来接收
//参数列表的第一个参数，可以换名字，不一定要以props命名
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
#### 3、分离组件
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
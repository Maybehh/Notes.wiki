### 一、安装
+ react包
    - 创建React组件、组件生命周期等
    - `import React from 'react'`
+ react-dom 
    - 封装了和 DOM 操作相关的包，比如：把组件渲染到页面上
    - `import ReactDOM from 'react-dom'`
### 二、使用
#### 1、创建虚拟DOM对象
+ 参数1是字符串类型的参数，表示要创建的元素类型
+ 参数2是一个属性对象，表示创建的这个元素上，有哪些属性
+ 从参数3开始可以放好多的虚拟DOM对象，表示当前元素的子节点
```
var myDiv = React.createElement('div', {title: 'this is a div', id: 'myDiv'}, '这是一个div')
```
#### 2、渲染到界面上
```
//ReactDOM.render('要渲染的虚拟DOM元素', '要渲染到页面上的哪个位置中');
ReactDOM.render(myDiv, document.getElementById('app'));
```
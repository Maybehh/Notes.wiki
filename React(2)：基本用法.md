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
var myH1 = React.createElement('h1', null, '这是一个h1');
var myDiv = React.createElement('div', {title: 'this is a div', id: 'myDiv'}, '这是一个div', myH1);
```
#### 2、渲染到界面上
```
//ReactDOM.render('要渲染的虚拟DOM元素', '要渲染到页面上的哪个位置中');
ReactDOM.render(myDiv, document.getElementById('app'));
```
#### 3、JSX语法（符合xml规范的js语法）
+ 可以在js文件中写类似于HTML那样的代码，快速定义虚拟DOM结构，而不必一个元素一个元素地创建
+ JSX内部在运行时，也是先转换成 React.createElement 这样的JS代码，再渲染到页面中
+ 使用：
    - `npm i babel-preset-react`
    - 配置.babelrc文件
        ```
        {
           "presets": ["env", "stage-0", "react"],
           "plugins": ["transform-runtime"]
        }
        ```
    - 使用
        ```
        var myTitle = '你好';
        var mydiv = <div>
            这是使用 jsx 语法创建的div元素
            <h1 title={ myTitle }>你知道原理吗？</h1>   //{}内的会被当成JS代码执行
        </div>

        ReactDOM.render(mydiv, document.getElementById('app'));
        ```
+ 没有class这一属性，要写类名必须写成className属性名，class在react中是关键字
+ 没有for这一属性，label要写for必须写成htmlFor属性名，for在react中是关键字
+ 在JSX创建DOM时，所有的节点必须有唯一的根元素进行包裹
+ 循环渲染
```
var arr = [];
for(var i = 0; i < 10; i++) {
   var p = <p className="myp">但是，你知道原理吗？</p>
   arr.push(p);
}

var myTitle = '你好';
var mydiv = <div>
     这是使用 jsx 语法创建的div元素
     <h1 title={ myTitle }>你知道原理吗？</h1>
     <p className="myp">但是，你知道本质吗？</p>
     <label htmlFor=''></label>
     {arr}
</div>
```
+ 注释
```
单行注释结束的那个花括号必须独立一行
{
   //这是注释
}

{ /* 这是注释 */ }
```
+ key
  ```
  for(var i = 0; i < 10; i++) {
    var p = <p className="myp" key={i}>但是，你知道原理吗？</p>
    arr.push(p);
  }
  ```
    - 引入组件的key是最好加在组件上而不是加在组件内部内容上
     ```
      return <div>
        {this.state.cmts.map((item, i) => {
             return <CommentItem {..item} key={i}></CommentItem>
        })}
      </div>
     ```
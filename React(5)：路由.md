### 一、安装
+ 有不同的包web、native、anywhere
+ web
`npm i react-router-dom`  
`import {HashRouter, Route, Link} from 'react-router-dom'`
    - HashRouter表示一个路由的根容器，将来所有和路由有关的东西，都要包裹在HashRouter里面，而且，一个网站中，只需要使用一次HashRouter
    - Route表示一个路由规则，在Route上，有两个比较重要的属性path和component
    - Link表示一个路由的链接，就像`<router-link to=""></router-link>`
### 二、使用
#### 1、HashRouter
```
//根组件 App.jsx
render() {
   return <HashRouter>  //在一个HashRouter中只能有唯一的一个根元素
       <div>
          <h1>这是网站的APP根组件</h1>
          <HashRouter></HashRouter>  //不会报错，但在一个网站中只需要使用唯一一次<HashRouter></HashRouter>就可以了
       </div>
   </HashRouter>
}
```
#### 2、Link
```
render() {
   return <HashRouter>
       <div>
          <h1>这是网站的APP根组件</h1>
          <hr/>
          <Link to="/home">首页</Link>&nbsp;&nbsp;
          <Link to="/movie">电影</Link>&nbsp;&nbsp;
          <Link to="/about">关于</Link>
       </div>
   </HashRouter>
}
```
#### 3、Route
```
import Home from './home.jsx'

render() {
   return <HashRouter>
       <div>
          <h1>这是网站的APP根组件</h1>
          <hr/>
          <Link to="/home">首页</Link>&nbsp;&nbsp;
          <Link to="/movie">电影</Link>&nbsp;&nbsp;
          <Link to="/about">关于</Link>
          <hr/>
          <Route path="/home" component={Home}></Route>
          <hr/>
          <Route path="/movie" component={Movie}></Route>
          <hr/>
          <Route path="/about" component={About}></Route>
       </div>
   </HashRouter>
}
```
+ react没有router-view之类的
+ Route具有两种身份
    - 路由匹配规则
    - 占位符，表示将来匹配到的组件都放到这个位置
### 三、路由参数
#### 1、默认情况下，路由中的规则是模糊匹配的，如果路由可以部分匹配成功，就会展示这个路由对应的组件
#### 2、精确匹配
`<Route path="/movie" component={Movie} exact></Route>`
#### 3、匹配参数 
+ `<Route path="/movie/:type/:id" component={Movie} exact></Route>`
+ 组件中获取：`this.props.match.params.type`
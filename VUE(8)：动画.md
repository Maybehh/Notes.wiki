### 一、半场动画
+ enter是入场动画（出现）
+ leave是离场动画（消失）
### 二、钩子
+ 第一个参数el是要执行动画的那个dom元素，是原生的js dom对象
#### 1、before-enter事件
动画开始之前的样式
#### 2、enter事件
动画进入后的样式，可以设置动画结束的样式，transition在这里设置
##### 2.1、 el.offsetWidth; 这句话得加在enter事件触发的函数里，不然没有过渡效果（和offset相关就行，offsetHeight等都可以)（写了done()也不会有过渡效果，必须得写el.offsetWidth）
+ 这里的第二个参数done函数其实就是下一阶段的after-enter事件的触发函数，把done()写在enter事件触发函数内，可以接着调用after-enter的触发函数，好处：enter触发函数执行完后，会有一点时间间隔才会接着调用after-enter触发函数，直接写在enter里就可以直接调用，不会有时间间隔
##### 2.2、 jq的方式必须使用第二个参数done进行回调（见官网）
#### 3、after-enter事件
动画结束后触发的事件
### 三、注意事项
#### 1、
```
li { transition: all .8s ease; }
.v-enter-active { transition: all .6s ease; }
//当li元素有插入和删除时，插入和删除的设定（即.v-等类名内的样式）样式的动画效果是.6s，其他的动画效果是.8s
//如果没有设置.v-enter-active就是.8s
```
#### 2、
```
控制transition-group中的元素位移
.v-move { transition: all .6s ease; }
必须设置.v-leave-active { position: absolute; }不然没有位移过渡效果
//设置position: absolute后若没有设置宽高，默认是内容撑开的宽高
//设置为display: block;就是块级元素，默认宽是100%，可设置宽高，设定后宽高就是设定的值，但是仍然占满一行，因为默认外边距会占满剩余空间
插入删除过渡动画和位移过渡动画同时开始
```
#### 3、
```
transition-group默认渲染为span标签
<ul>
  <transition-group>
      <li v-for="item in list">{{ item.id }}</li>
  </transition-group>
</ul>
最后渲染为
<ul>
  <span>
      <li v-for="item in list">{{ item.id }}</li>
  </span>
</ul>

//tag属性可更改
<transition-group tag="ul">
    <li v-for="item in list">{{ item.id }}</li>
</transition-group>
渲染为
<ul>
    <li v-for="item in list">{{ item.id }}</li>
</ul>
```
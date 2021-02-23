### 一、继承
#### 1、简单继承
```
.div {
    border: 1px;
    background-color: red;
}

.divext {
    @extend .div;
    border-width: 3px;
}
结果是
.div, .divext {
  border: 1px;
  background-color: red;
}

.divext {
  border-width: 3px;
}
```
#### 2、关联继承
```
.div {
    border: 1px;
    background-color: red;
}

.div.other {
    box-shadow: inset;
}

.divext {
    @extend .div;
}
结果是
.div, .divext {
  border: 1px;
  background-color: red;
}

.div.other, .other.divext {
  box-shadow: inset;
}
```
#### 3、链式继承
```
.div1 {
    color: #000;
}

.div2 {
    color: red;
    @extend .div1;
}

.div3 {
    color: aquamarine;
    @extend .div2;
}
结果是
.div1, .div2, .div3 {
  color: #000;
}

.div2, .div3 {
  color: red;
}

.div3 {
  color: aquamarine;
}
```
#### 4、伪类继承
```
a:hover {
    text-emphasis: none;
}

.b:hover {
    text-decoration: beige;
}

.hoverLink {
    color: red;
    @extend :hover;
}
结果是
a:hover, a.hoverLink {
  text-emphasis: none;
}

.b:hover, .b.hoverLink {
  text-decoration: beige;
}

.hoverLink {
  color: red;
}
```
### 一、使用
+ lessc -v
+ 浏览器只能识别css，less只是用来提升css可维护性的一个工具，需要把less编译成css
+ lessc path/xxx.less path/xxx.css  编译 
+ vscode自动编译插件
+ 直接引入less文件
```
<link rel="stylesheet/less" href="style.less">
<script src="less.js"></script>   //引入能够解析less的插件
```
+ @import 'base.less'; 在less文件中引入其他less文件
### 二、语法
#### 1、注释
+ /**/这样的样式才会编译
#### 2、变量
```
@color: #fff;
a {
  color: @color;
}
```
#### 3、混入
+ 可以将一个定义好的样式引入到另一个样式中
```
.addRadius {
    border-radius: 10px;
}
div {
    width: 200px;
    .addRadius;
}
结果是：
.addRadius {
    border-radius: 10px;
}
div {
    width: 200px;
    border-radius: 10px;
}

//动态传参
.addRadius(@r) {
    border-radius: @r;
}
div {
    width: 200px;
    .addRadius(5px);
}

//不传参数取默认值
.addRadius(@r: 10px) {
    border-radius: @r;
}
div {
    width: 200px;
    .addRadius();
}
```
#### 4、嵌套
```
.addRadius(@r: 10px) {
    border-radius: @r;
}
div.hh {
    width: 200px;
    .addRadius();
    > div.xx {
        width: 100px;
    }
    div {
        width: 50px;
        p {
            color: #dfd;
        }
    }
}

结果是：
div.hh {
  width: 200px;
  border-radius: 10px;
}
div.hh > div.xx {
  width: 100px;
}
div.hh div {
  width: 50px;
}
div.hh div p {
  color: #dfd;
}
```
#### 5、伪类
```
div.hh {
    width: 200px;
    .addRadius();
    div {
        width: 50px;
        &:hover {
            text-decoration: dashed;
        }
    }
}
结果：
div.hh {
  width: 200px;
  border-radius: 10px;
}
div.hh div {
  width: 50px;
}
div.hh div:hover {
  text-decoration: dashed;
}
```
#### 6、伪元素
```
div.hh {
    width: 200px;
    .addRadius();
    &::before {
        content: '';
    }
}
结果：
div.hh {
  width: 200px;
  border-radius: 10px;
}
div.hh::before {
  content: '';
}

//不加&
div.hh {
    width: 200px;
    .addRadius();
    ::before {
        content: '';
    }
}
结果：
div.hh {
  width: 200px;
  border-radius: 10px;
}
div.hh ::before {
  content: '';
}
```
#### 7、其他情况
```
div {
    color: @color
}
div {
    border-top: #dfd;
}
结果是
div {
    color: '#fff';
}
div {
    border-top: #dfd;
}
//即不会合并
```
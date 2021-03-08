#### 一、flex是复核属性，且必须配合父元素display:flex使用
+ 以下6个属性设置在项目上（子元素）上：
    - flex-grow: 放大比例
    - flex-shrink: 缩小比例
    - flex-basis: 伸缩基准值
    - flex: 是flex-grow, flex-shrink和flex-basis的简写
    - order: 排列顺序
    - align-self: 单个项目对齐方式
+ 弹性盒子被称为容器
+ 弹性盒子里的子元素被称为项目
+ 主轴         侧轴、交叉轴
#### 二、flex-grow
+ 根据所设置的比例分配盒子所剩余的空间（该行或该列），默认值0
+ 两栏布局：
    - 首尾设置固定宽，中间那个设置{flex-grow: 1;}
#### 三、flex-shrink
+ 多出盒子的部分，按照比例大小砍掉相应的大小，默认值1
#### 四、flex-basis（项目在主轴上的排列优先看这一个
+ 伸缩基准值，项目占据主轴的空间，该属性设置元素的宽度或高度，如果同时出现width和flex-basis则会取flex-basis的值
+ 如果基准值相加大于容器宽度那么由下列公式分配宽度给子元素
    - (flex-basis / (flex-basis相加)) * 容器的宽度
#### 五、flex
+ 常用简化写法：
    - flex: 1;  就是  flex: 1 1 0%;
    - flex: 3;  就是  flex: 3 1 0%;
+ 部分css属性在flexbox盒子里面不起作用：float, clear, column, vertical-align等等
#### 六、order
+ 定义项目的排列顺序，数值越小，排列越靠前，默认为0（可正可负），负的小于0小于正数
#### 七、align-self
+ 允许单个项目有与其他项目不一样的对齐方式，可覆盖align-items属性。
+ 默认为auto，表示继承父元素的align-items属性，如果没有父元素，则等同于stretch
+ 值：auto | flex-start | flex-end | center | baseline | stretch
    - baseline: 基线对齐，和同轴的其他元素的文字基准线对齐（第一条）
+ 某些原因导致的盒子的某些特殊位置，该盒子往往作为基准线参考对象
+ 该元素有文字就找同轴文字基准线对齐，没有就是dom元素的最底部分和文字基准线对齐
+ stretch: 项目没有设置高度的话和父级容器一样的高度
#### 八、以下6个属性设置在容器上:
    - flex-direction决定主轴的方向
    - flex-wrap是否换行
    - flex-flow: flex-dorection和flex-wrap的简写
    - justify-content项目在主轴上的对齐方式
    - align-items在侧轴上如何对齐
    - align-content多根轴线的对齐方式
#### 九、flex-direction: row默认 | row-reverse起点在右端 | column | column-reverse起点在下沿
+ 结构顺序是123， 结果是123变成321
#### 十、flex-wrap: nowrap默认 | wrap | wrap-reverse
+ flex-shrink值失效
+ wrap: 换行，第一行在上方
+ wrap-reverse: 换行，第一行在下方(每一行都是从左边开始)
#### 十一、justify-content: center; 作用多行元素单行都可以
+ flex-start | flex-end | center | space-between | space-around
+ 这个可以做到居中对齐
#### 十二、align-items: flex-start | flex-end | center | baseline | stretch
+ stretch（默认值）当项目未设置高度或者设为auto，将占满整个容器的高度
+ 可实现水平垂直居中
#### 十三、align-content: center; 此方法在盒子里只有一行元素时不生效
+ flex-start | flex-end | center | stretch | space-around | space-between
+ stretch: 轴线占满整个交叉轴
#### 十四、transparent透明是可以透明看到底部的，而白色会遮挡
#### 十五、[多行时的对齐问题](https://blog.csdn.net/zSY_snake/article/details/80200089?utm_source=app&app_version=4.5.2)
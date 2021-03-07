#### 一、transform-style: flat|preserve-3d
+ flat: 默认，子元素将不保留其 3D 位置
+ preserve-3d : 子元素将保留其 3D 位置
+ 注意：transform-style 属性需要设置在父元素中, 高于任何嵌套的变形元素
+ 设置了transform-style:preserve-3d的元素，就不能防止子元素溢出设置overflow：hidden；否则会导致preserve-3d失效
#### 二、景深perspective
+ 可以简单的把perspective理解成人距离显示器的距离
+ 此值越大的效果越差 越小效果越好 
+ 假设你距离100米和1米的距离去看一个边长一米的正方体
+ 重点记住perspective的值要大于3d物体的值
+ perspective: 600px ;默认值none
+ 物体距离人眼的距离是600px;
+ translateZ()后的景深不变
+ 0和负值无效
#### 三、perspective-origin:默认值是50% 50% 即从中间看物体
+ 可以变换角度，perspective-origin: top等
#### 四、在3D变形中，除了perspective属性可以激活一个3D空间之外，在3D变形的函数中的perspective()也可以激活3D空间。他们不同的地方是:perspective用在舞台元素上（变形元素们的共同父元素）;perspective()就是用在当前变形元素上，并且可以与其他的transform函数一起使用
```
.stage{
   perspective: 600px;
}
.stage box{
   transform: perspective(600px);
}

注意：当有多个变形元素时，第一种只有一个透视点（在第一个那里），第二种每一个变形元素都有一个透视点(视点perspective-origin)，因此绘制的结果不同
```
#### 五、backface-visibility: visible | hidden   在元素运动过程中，能否展示元素的背面（能否通过背面看到前面的内容，即透不透明，玻璃和木板的区别）
#### 六、3d变化是二人转：元素在转，坐标轴其实也在转
eg:两个相同的元素, 其中一个设置了rotateY(180deg), 然后同时设置translateZ(100px)；这时, 他们在空间的距离是200px, 而不是0;
#### 七、css3动画性能优化
+ 1. 尽可能多的利用硬件能力，如使用3D变形来开启GPU加速（使用3d GPU会自动开启以加速，优化页面性能）
    - translate3d(0, 0, 0); 与拆开写结果相同
    - rotate3d(2, 1, 3, 45deg)是以(2，1，3)矢量方向为轴进行旋转，与拆开写结果不同
    - 如：一个元素通过translate3d右移500px的动画流畅度会明显优于使用left属性
        * 注：3D变形会消耗更多的内存与功耗，应确实有性能问题时才去使用它，兼在权衡
+ 2、注意：如动画过程有闪烁（通常发生在动画开始的时候），可以尝试下面的Hack：
    - backface-visibility: hidden;
    - perspective: 1000;
+ 3、尽可能少的使用box-shadows与gradients, 这两个都是页面性能杀手，能避免尽量避免
+ 4、尽可能的让动画元素不在文档流中，以减少重排
    - 使用：position: fixed; position: absolute;等
+ 5、优化 DOM reflow
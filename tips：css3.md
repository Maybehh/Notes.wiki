#### 一、word-break、word-wrap 见css3 knowledge 133
#### 二、text-overflow 见css3 knowledge 148
#### 三、@font-face 见css3 knowledge 153
#### 四、transform 见css3 knowledge 164
#### 五、animation 见css3 knowledge 202
#### 六、transition 见css3 knowledge 198
#### 七、will-change 见css3 knowledge 235   mdn
#### 八、box-shadow：inset/outset
+ inset阴影在背景之上，内容之下
+ 和元素（边框+padding+content）一样大小
+ inset设置扩展半径时，正值是往里面增加
+ 阴影位移：右下为正值，左上为负
+ 内容是始终不动的，不管阴影如何操作
+ 在偏移、模糊度、扩展都为0的情况下，阴影就好像不存在（因此在outset下，元素设opacity很低时，其实是看不到阴影的，同理，inset时，在背景和内容之间也是没有一块阴影夹着的）
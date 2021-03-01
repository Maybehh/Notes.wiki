#### 一、css中有一条规则，要求关闭text-decoration，而使用边框来建立链接的下划线。（对图片来说，即图片的下划线是由边框设置上的而不是text-decoration）  
因此，在<a>中取消图片链接（图片链接的效果是有边框）的链接样式是用border: none;
#### 二、post和get见Head First HTML AND CSS 第2版的679页
#### 三、属性百分数的根据
+ text-indent：根据父元素的宽度
+ font-size：根据父元素的font-size
+ vertical-align: 根据本元素的line-height
+ 其他属性的都是根据自己的font-size属性的值来百分比
+ 上下外边距是根据父元素的width而不是height（见css权威指南221页）
#### 四、继承一般都是继承计算值
+ line-height: 1; 继承的就是1而不是计算值，继承的元素（即当前元素）的line-height是根据自己的font-size缩放的（1就是一样大小缩放）
#### 五、css中只在值包含空格时使用引号来包围值
#### 六、不带margin叫盒子，带外边距的叫盒子模型，求盒子宽高是不带外边距的
#### 七、凡是带有inline都有文字特性
#### 八、选择器权重  css knowledge 74
#### 九、background-position css knowledge 101
#### 十、text-indent css knowledge 157
#### 十一、text-align css knowledge 165
#### 十二、white-space css knowledge 187
#### 十三、line-height css knowledge 198
#### 十四、行框、行内框等
#### 十五、谷歌body的margin是8px，font-size是14px，ie这两项和谷歌一样
#### 十六、rem、px、em各大浏览器（但可能有版本问题）现在都认识
#### 十七、font属性的少用的值见css knowledge 282
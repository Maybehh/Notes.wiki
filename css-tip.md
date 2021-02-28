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


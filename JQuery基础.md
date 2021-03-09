### 一、$选中
+ $==jQuery  $()就等于jQuery()，就是执行jQuery函数
+ 查找dom元素用的是sizzle
+ $('div>p') $('.div') $('#div') 返回的是类数组JQ对象，使用方法会对类数组中每一个JQ对象都使用（但仅限于写的方法）读的方法jq会默认使用类数组中的第一个元素进行方法使用
```
var oDiv = document...T/C... 是类数组
$(oDiv) 是类数组[div#demo, div.demo]（叫jquery对象）
$('div').attr()会默认找获取的第一个(索引0)div的attr(..)
```
+ $(null/undefined)返回的是空的jquery对象
+ $(function(){})会执行函数（在文档解析完后执行）
+ $('p, div, span')将每一个选择器匹配到的元素合并后一起返回，顺序是按照html里的元素顺序依次选取而不是按照$()里写的选取顺序 多项选择器
+ $('p', '#demo')找#demo下的p
+ 
```
$('ul>li:nth-child(2)')
$('ul>li:nth-last-child(2)')
$('ul>li:nth-last-child(even)')
$('ul>li:only-child')
$('ul>li:first-child') ul下的第一个li
$('ul>li:last-child') ul下的最后一个li
$('ul>li:eq(2)') ul下的第三个li（索引从0开始） $('li').eq(1) li中第二个li
$('ul>li:odd') ul下的奇数索引li  1（即第2个元素）开始  $('li').odd() 无这种方法
$('ul>li:even') ul下的偶数索引li

$('ul:first-of-type')
$('ul:last-of-type')
$('ul:nth-of-type(2)')
$('ul>li:nth-last-of-type(even)')
$('ul:nth-last-of-type(2n+1)')
$('ul:only-of-type')
```
+ 
```
$('li').filter(object) object是jq对象，以匹配当前元素
$('li').filter(element) dom元素，以匹配当前元素
$('li').filter('.demo') 筛选有demo类名的li
$('li').filter(function (index) {  //返回true才会筛选出来
    return index % 3 == 0;
})
$('li').filter(function (index) {  
    return true;  //全部筛选出来
})
$('li').not(function (index) {  //和filter功能相反
    return false;  //全部筛选出来
})
```
+ 
```
$('li').has('p') 有p的li，修改的是li
$('li').find('p') 在li中找p，修改的是p
```
+ $('li').eq(1).is('.demo') 判断li中第二个li是不是带类名demo
+ $('*')通配符选择器
+ 层级选择器：（还有后代和直接后代两个一起）
```
$('p + span') 紧接span兄弟  next选择器
$('p ~ span') 后所有span兄弟
```
+ 属性选择器：
```
$('[class]') 属性名选择器
$('[class=tool]') 属性值选择器
$('[class!=tool]') 非属性值选择器
$('[class^=tool]')
$('[class$=tool]')
$('[class*=tool]')
$('[src][type]') 复合属性
$('[class][class^=tool][class*=lang]') 同时满足多个要求
```
+ 表单：
```
$(':input') 可以选择<input>, <textarea>, <select>(不会选中option), <button>
$(':text') 匹配所有的单行文本框，和input[type='text']一样
类似的有其他input的type: :password/:radio/:checkbox/:image/:reset/:button/:file
```
+ 表单状态：
```
$(':enabled')
$(':disabled')
$(':checked') 会把被选中的元素选中，如果是select中的只会选中option
$(':selected') 只会选中option
```
+ 返回的至少是一个空的对象，不会返回undefined或null
+ 选取出来的顺序都是按照html文档里的顺序
### 二、函数式写法（在原型上添加了一系列方法，调用一次后返回的是对象，因此可以再链式调用）
```
$('li').eq(1).css().html()
$('li').eq(1).click(function () {
    console.log('li');
})
```
### 三、css()
1. .css('width', '100px').css('height', '100px')
2. .css({width: '100px'/100, height: '100px'/100})
3. .css('width') 返回当前width样式的值（字符串形式），这时无法链式调用，即取值无法链式调用（赋值可以）  
不能直接.css() 会报错
### 四、html()和text()
1. 
```
.text('123');
.text('<span>span</span>') 结果内容就是<span>span</span>字符串
.text()获取文本内容（字符串形式）
```
2. 
```
.html('<span>span</span>') 插入文本内容为span的span标签
.html()获取html内容（字符串形式）
```
### 五、prop()和attr()
+ prop()就是设置和获取属性（即原来html元素和dom元素可以一一映射的）（属性：element.propertyName）
+ attr()设取能/不能一一映射的（特性：getAttribute()等）
+
```
checked = "checked"（只写checked值就是"checked"）   
element.checked = true/false（无论是否checked写在标签里都可以获取和设置）
attr('checked')中获取的直接是在标签里设置的checked，有设置就返回设置的值，没有设置就返回undefined（不论实际是否被选中）
prop('checked')中获取的是根据是否被选中，选中就是true，未选中就是false（checked属性不一定要写在标签里）
```
+ 补充：（是在普通dom元素情况下的，没有使用jq）
    - element.propertyName
        * 设置的都是写在行间样式里
        * 读取的只要可以通过element.propertyName的就可以获取，不管行间样式有无写
        * width等是出现在element.style里的，直接element.width是获取不到的
        * style标签或者外部写的样式并不会存储到element.style里，只有行间写的才能存储到element.style里
    - setAttribute
        * 设置的都是写在行间样式里
        * 读取的都是必须写在行间样式的，不管是不是setAttribute设置的，只要行间样式有设置，就可以获取，行间没有设置的就是null
        * 读取不到style标签或外部css写的
        * 行内写style="" 获取到的style就是空，不管外部css或者style标签怎么写的
### 六、next()、prev()、index()
+ next(): 下一个兄弟节点
+ prev(): 上一个兄弟节点
+ index(): 返回在兄弟节点中的索引
+ this中返回的是原生的dom对象，不能直接调用jquery方法（必须是jquery对象才能调用jquery方法）
```
因此必须$('li').click(function() {
   $(this).css('background-color', 'red');
})

$('li').click(function() {
   $('li').css('background', '#888');
   $(this).css('background-color', 'red');
   console.log($(this).index());
})
```
### 七、addClass()和removeClass()
+ removeClass()清除该元素所有类名，removeClass('active')仅清除该元素的active类名
+ addClass()和removeClass()参数可以是函数
```
$('li').click(function() {
   $('.active').removeClass('active');
   $(this).addClass('active');
})

$('li').addClass(function(index) {   //index是每个li在获取的jquery类数组中的索引
   if(index % 3 == 0) {
       return 'aaa';
   }
} 
```
### 八、toggleClass()
+ $('li').eq(0).toggleClass('aaa'); 有这个类名就帮你删除，没有这个类名就帮你增加  
点一下颜色变再点一下颜色恢复
### 九、A.insertBefore(B) A插入到B前   A.before(B) A的前面是B
+ $('li').eq(4).insertBefore($('li').eq(0)); (剪切地移位，即位置改变)
+ $('li').eq(0).before($('li').eq(4)); (剪切地移位，即位置改变)
+ 返回的元素不同：
insertBefore返回的是$('li').eq(4)  
before返回的是$('li').eq(0)  
因此后续链式调用的操作对象也不同  
+ after和insertAfter类似
### 十、C.appendTo(D) C插入到D中 C.append(D) D插入到C  （子元素都是加在父级的最后一个子元素后）
+ C.appendTo(D)返回C
+ C.append(D)返回C
### 十一、prependTo和prepend类似，不过是把子元素加在父级的第一个子元素前
### 十二、remove()和detach() 把元素删除后返回被删除的元素
+ remove()删除后返回的是dom元素，而detach()删除后返回的是dom元素以及绑定的事件
```
$('.item1').click(function () {
   item1 = $(this).remove();
})  
$('.item2').click(function () {
   item2 = $(this).detach();
})
$('p').click(function () {
   $('.wrapper').append(item1).append(item2);
}) 
整个过程中item1和item2是dom结构中的那一个，多次点击只会覆盖（每一次点击都会覆盖），而不会增加新的
重新增加后，再次点击item1就不会消失了，因为这时item1仅仅只是dom元素，并没有绑定事件
```
### 十三、on()和off()
1. 
```
$('.item1').on('click', {name: 'dg'}, function (e) {  //中间的{name: 'dg'}是函数的参数，是第三个参数
    console.log(e.data);  //e.data就是参数{name: 'dg'}
})

$('.item1').on('click', 'a', 'a', function (e) {   //第二个参数是事件源，判断点击是否在item1中的a标签，写成
    console.log(e.data);  //e.data就是'a'            写成字符串'a'被认为是事件源
    console.log($(this).html());   //this指的是a标签 
})

$('<div class="item">div3</div>').appendTo($('.wrapper'));
$('<div class="item">div3</div>')创建了一个div元素
事件都是事先绑好的：
事件绑定在.wrapper上，因此动态添加的div点击也可以执行
但如果绑定在单独.item上，则新增加的div无法执行点击事件（看在代码中的书写顺序，添加后再绑定，则新添加的也会绑定上，先绑定再添加，则新添加的就不会绑定上）

可一次绑定多个事件：
$('div').on({mouseout: function(){}},{mouseover: function(){}}, 'a');
//两个事件的事件源都是a标签，事件源只能写一个元素，不存在组合事件源
```
2. 解除绑定off()
```
$('.item').off('click');

$('.wrapper').on('click', '.item', function(e) {})
事件是绑定在.wrapper上的，而不是.item上的，因此$('.item').off('click');解绑是无效的
$('.wrapper').off('click'); 才正确

$('.wrapper').off('click', '.item1'); '.item1'是解绑源，仅解除.wrapper点击事件中的.item1的触发源

function a() {}
function b() {}
$('.wrapper').on('click', '.item1', a);
$('.wrapper').on('click', '.item1', b);
$('.wrapper').off('click', '.item1', a);
```
3. jq事件绑定都是dom2级
+ 绑定执行顺序：自身绑定的优先于事件源绑定
+ on('click')绑定和click()绑定优先级一样，谁先绑定谁先执行
+ jq中没有捕获
+ jq中大部分事件都是冒泡的
4. 匿名绑定函数无法解绑该函数，只能通过全部解绑来解绑该函数
### 十四、one()
$('.wrapper').one('click', '.item1', a); 绑定后只监听一次后就解绑
### 十五、scrollTop()  获取滚出去的高度   scrollLeft() 
```
$(window).scroll(function () {
   $('.wrapper').css('top', $(window).scrollTop() + 100 + 'px');
})
```
### 十六、innerWidth、outerWidth
+ innerWidth: content + padding（记得左右都加的） 
+ outerWidth: content + padding + border 当参数是true时，求出的是content + padding + border + margin
```
$('div').outerWidth(true);
$('div').width(); 获得width属性（内容区）
```
### 十七、创建标签
+ `$('</div>')`不能创建标签（</div>叫做伪标签）
+ `$('<div>')、$('<div/>')`可以创建一个div单标签，但是不能创建带内容的标签
+ `$('<div>div</div>')`创建带内容的标签必须写全开闭标签
```
$('<div class="wrapper"><p><span></span></p></div>').appendTo($('body'));
```
### 十八、
```
$('body').click(function(e) {
   console.log(e.pageY);    //相对文档的距离
   console.log(e.clientY);  //相对窗口的距离
   console.log(e.screenY);  //相对于电脑屏幕的距离
})

$('input').keydown(function () {
   console.log(e.which);    //键盘位置键值
})
      
$('input').on('mousedown contextmenu', function (e) {
   e.preventDefault();
   console.log(e.which);    //鼠标位置键值 1 2 3
})

$('input').on('mousedown contextmenu', function (e) {
   e.preventDefault();
   console.log(e.button);   //鼠标按钮键值 0 1 2
})
```
### 十九、stopPropagation()
```
<p>pppp
  <span>span</span>
</p>

$('span').click(function (e) {
  e.stopPropagation();
  e.preventDefault();
  //既想取消冒泡又想取消默认，可以直接写return false; 即上面两行可以简写为return false; 后面的console就不执行了
  console.log('span');
})
$('p').click(function () {
  console.log('p');
})
```
### 二十、offset()和position()
+ offset()是相对于文档的，position()是相对于最近的已定位父级元素，返回的是一个对象，内含位置信息
+ offset().left/top，position().left/top
### 二十一、parent() offsetParent() parents() closest()
+ parent()返回它的直接父级元素
+ parent('p')如果直接父元素是p，则会返回p元素，如果直接父元素不是p，则会返回空类数组
+ offsetParent()返回最近的已定位父级元素，直到html，没有就会返回html  
传参无效，都是返回最近的已定位父级元素
+ parents()返回所有的父级元素，直到html
+ parents('div')仅返回所有的父级div元素
+ closest()返回最近的祖先以及自己指定元素：$('span').closest('div');  可以返回自己即$('span').closest('span');
### 二十二、val() 返回该元素的value值
### 二十三、each(function(index, ele) { return false;}) 循环遍历该jquery对象，如果有return false就执行到return false就停止
### 二十四、end()回退到上一次选择出来的
+ $('li').eq(0).css(..).end().eq(4).css()就回到$('li')选出来的状态的对象而不是.eq(0)选出来的元素
+ $('li').eq(0).css(..)的li元素中的prevObject存储了$('li')所选出来的元素，即上一次选出来的对象
+ .end()即返回prevObject，即写了.prevObject一样的效果
+ $('li')（第一层选出来的）默认是从document选出来的
+ $(document)jquery对象中没有prevObject属性
### 二十五、
+ siblings()当前元素节点的所有兄弟节点（不包括自己）
+ prevAll()当前元素节点前面的所有兄弟节点
+ nextAll()当前元素节点后面的所有兄弟节点
+ eq(-8)为倒数第8个
```
$('li:eq(2)').prevUntil($('li:eq(0)')).css();  选中$('li:eq(0)')和$('li:eq(2)')之间的所有元素，即
$('li:eq(1)')设置css
$('li:eq(2)').nextUntil($('li:eq(5)')).css();  选中$('li:eq(2)')和$('li:eq(5)')之间的所有元素，即
$('li:eq(3)')和$('li:eq(4)')设置css
prevUntil()和nextUntil()可以传jquery对象或者dom对象
```
### 二十六、clone() 克隆节点 当参数为true时，事件也可以克隆
```
var a = $('li:eq(3)').clone();
var a = $('li:eq(3)').clone(true);
```
### 二十七、wrap()、wrapInner()、wrapAll()、unwrap()
+ wrap()：`$('li:eq(0)').wrap($('<div>'));` 在li:eq(0)外包裹一个div
+ wrapInner()：`$('li:eq(0)').wrapInner('<p>'); ` 在li:eq(0)内包裹一个p标签，并且li:eq(0)内的文本也会被写进`<p>`中  
即把li:eq(0)的innerHTML包裹在`<p>`中
+ 参数写法有多种.wrap($('div'))、.wrap('div')：是在当前元素下包裹原html结构中的 第一个div元素 的innerHTML
    - 会把当前元素包裹在指定元素的最深层的元素内（如果有多个最深层元素，就放在第一个里面）
    - 最深层元素如果有文本，则该元素放置在文本的后面
    - $('li').wrap($('div'))，如果li有多个，则第1个li包裹完后，html的结构变了，会根据最新的html结构获取指定元素再去包裹第2个li，以此类推
+ `.wrap($('<div>'))、.wrap('<div>')`：是仅在当前元素下包裹一个新的div
+ .wrapInner()同.wrap()
+ wrap()和wrapInner()可以传函数：
```
$('li').wrapInner(function(index) {
   if(index == 0) {
      return '<div>';
   }else if(index == 1) {
     return '<p>';
   }else {
     return '<span>';
   }
}
```
+ $('li').wrapAll('div');  把所有的li包裹在一个div里， 位置不同的会被移到第一个li出现的位置，然后包裹（仅包裹li，不会包裹其他元素，中间有夹杂其他元素则后续的li会进行移位，因此移位的过程中会破坏html结构）
wrap()是对每一个li逐一进行包裹
+ $('li:eq(0)').unwrap()解除包裹，返回的是$('li:eq(0)')，解除其上一层包裹它的元素，其他和li:eq(0)在同一元素下的兄弟元素也会被解除包裹，会破坏html结构
+ .unwrap().unwrap()解除两次，body和html等结构化元素不能被解除
+ $('li').unwrap()是对每一个li逐一进行解除的
### 二十八、add()
+ $('li').eq(0).add($('li').eq(4)).add(..).css()  
对$('li').eq(0)和$('li').eq(4)进行操作
### 二十九、slice()
$('li').slice(0, 2).css() 算头不算尾 即截取0和1
### 三十、empty()
清空html内容：$('ul').empty()  即$('ul').html('')
### 三十一、serialize串联表单数据 serializeArray串联数据成数组
```
<form action=''>
   <input type="text" name="username">
   <input type="text" name="age">
   <input type="submit">
</form>

$('input:eq(2)').click(function (e) {
   e.preventDefault();
   $('form').serialize();/serializeArray();
}) //username=aimee&age=18/变成一个类数组，每一个数组元素有name和value
```
+ 多个表单 $('form') 会把所有表单的拼接在一起再返回
```
<form action=''>
    <input type="text" name="username">
    <input type="text" name="age">
    <input type="submit">
 </form>

 <form action=''>
    <input type="text" name="username">
    <input type="text" name="age">
    <input type="submit">
 </form>
<script>
$('input:eq(2)').click(function (e) {
    e.preventDefault();
    console.log($('form').serialize());
})
</script>
结果是username=1&age=2&username=3&age=4

serializeArray的结果：
[{…}, {…}, {…}, {…}]
0: {name: "username", value: "1"}
1: {name: "age", value: "2"}
2: {name: "username", value: "3"}
3: {name: "age", value: "4"}
length: 4
__proto__: Array(0)
```
+ 纯读取的操作只会对第一个，其他操作会对每一个
### 三十二、自定义事件
+ trigger()主动触发自定义或者系统的事件，可以为事件传参
+ trigger()触发事件是会事件冒泡 触发li会冒泡到ul
```
$('#demo').on('eat', function (event, a) {
   //console.log(a);  //打印100
   $(this).animate({width: $(this).width() + a});
})  
var timer = setInterval(function () {
   if($('#demo').width() > 300) {
       $('#demo').remove();
       clearInterval(timer);
   }else {
       $('#demo').trigger('eat', [100]);   //触发一次eat事件，参数必须是以数组形式传入
                                             [100, 200]中a是100，必须再传一个参数function(event, a, b)
                                             此时b是200，argument[0]是event
   }
}, 500)
```
### 三十三、get()
+ 获取dom元素  
$('div').get(0)获取jquery对象（类数组）中的0索引，并返回该dom元素
+ eq(0)  
eq(0)返回的还是jq对象，只不过只有一个元素，该元素是dom元素
### 三十四、pushStack()
+ $('li').pushStack($('li:eq(0)'))把li:eq(0)压入到栈中，然后返回li:eq(0)这个jQuery对象
```
ret.prevObject = this;
return ret;
```
+ [链接地址](https://blog.csdn.net/qiqingjin/article/details/50756763)
### 三十五、原始书写格式
即window.onload = function () {}
1. 
```
$(document).ready(function () {
    $('div').addClass('div');
});
在document准备好时执行函数（加载解析完后）（比window.onload先执行）  
$(document).ready(function () {})与$(window).ready(function () {}) 好像就没有区别，谁先写谁先执行
```
2. 
```
$().ready(function () {
    $('div').addClass('div');
});
1的简写格式
```
3.
```
$(function () {
    $('div').addClass('div');
});
另一种简写
```
### 三十六、find()和children()
1. $('aside').find('.javascript');  //找包含在aside标签里含有的类名为javascript的子或孙子元素，并返回后代元素的集合
2. $('aside').children('.javascript');  //找包含在aside标签里含有的类名为javascript的子元素(只有子元素)，并返回子元素的集合
3. dom.parent()返回dom的父元素（返回的同样是一个类数组）
### 三十七、jq有隐式迭代，在对一个类数组使用方法会对类数组中的每个元素使用方法
### 三十八、鼠标事件
1. 双击会触发单击和双击事件
2. mouseup等是对左键点击来说的（键盘或鼠标）
3. hover([over,] out) 第一个函数是鼠标进入的触发函数，第二个是鼠标离开的触发函数
4. mouseover和mouseout 鼠标进入或移出指定元素及其子元素时触发
mouseenter和mouseleave则不会
5. mousemove 元素上移动即有
6. scroll 中间滚轮 
$('div').scroll(function () {}) 在div上滚动（不一定滚轮，拖动滚动条也可以）
### 三十九、键盘事件
1. $(document).keydown()/.keyup()/.keypress()
得获得焦点的元素进行相关操作才能触发相应事件，document是文档，你所有操作在当前文档进行的（你在当前文档代表文档已聚焦）都会触发相应事件
2. 先keydown后keypress
3. 三者区别见csdn收藏
### 四十、resize()
当调整浏览器窗口的大小时，发生resize事件，绑定在window上
`$(window).resize()`
### 四十一、focus()和blur()
### 四十二、change() value改变触发（确定输入后才会改变value，根据具体的input类型确定其value改变的时机)
### 四十三、select()
输入框(textarea和input)可选文本被选中后触发
### 四十四、submit()
1. form表单里的input type='button' 没有提交功能，而<button>和input type='submit'有
```
$('form').submit(function () {return false;}); //返回假值就无法提交了  e.preventDefault()也提交不了
$('input[type=button]').click(function () {$('form').submit();}); //这样子input type='button' 就有提交功能
```
### 四十五、live()现已删除，性能消耗大
1. 动态js加进去的元素对其绑定事件.mouseover()等是无效的，必须是html里写有的元素
解决方法：使用live绑定
2. 后推出了on方法.on('mouseover', 'a', function() {}) 利用第二个参数事件源即可为动态添加的元素加上处理事件（不是直接绑定在新添加的元素上的，而是通过事件源触发事件，on的绑定元素还是html中有写的）
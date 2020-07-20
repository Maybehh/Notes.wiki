一、$选中
$==jQuery  $()就等于jQuery()，就是执行jQuery函数
查找dom元素用的是sizzle

$('div>p') $('.div') $('#div') 选中的仅有一个返回的是标签

$('div') 选中多个的
var oDiv = document...T/C... 是类数组
$(oDiv) 是类数组[div#demo, div.demo]（叫jquery对象）
$('div').attr()会默认找获取的第一个(索引0)div的attr(..)

$(null/undefined)返回的是空的jquery对象
$(function(){})会执行函数

$('p', '#demo')找#demo下的p

$('ul>li:first') ul下的第一个li
$('ul>li:last') ul下的最后一个li
$('ul>li:eq(2)') ul下的第三个li（索引从0开始） $('li').eq(1) li中第二个li
$('ul>li:odd') ul下的奇数索引li  $('li').odd() 无这种方法
$('ul>li:even') ul下的偶数索引li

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

$('li').has('p') 有p的li，修改的是li
$('li').find('p') 在li中找p，修改的是p

$('li').eq(1).is('.demo') 判断li中第二个li是不是带类名demo

二、函数式写法（在原型上添加了一系列方法，调用一次后返回的是对象，因此可以再链式调用）
$('li').eq(1).css().html()
$('li').eq(1).click(function () {
    console.log('li');
})

三、css()
1、.css('width', '100px').css('height', '100px')
2、.css({width: '100px'/100, height: '100px'/100})
3、.css('width') 返回当前width样式的值（字符串形式），这时无法链式调用，即取值无法链式调用（赋值可以）
   不能直接.css() 会报错

四、html()和text()
1、.text('123');
   .text('<span>span</span>') 结果内容就是<span>span</span>字符串
   .text()获取文本内容（字符串形式）
2、.html('<span>span</span>') 插入文本内容为span的span标签
   .html()获取html内容（字符串形式）

五、prop()和attr()
prop()就是设置和获取特性（即原来html元素和dom元素可以一一映射的）
attr()设取能/不能一一映射的

checked = "checked"
attr('checked')中获取的直接是在标签里设置的，有设置就返回设置的值，没有设置就返回undefined（不论实际是否被选中）
prop('checked')中获取的是根据是否被选中，选中就是true，未选中就是false

六、next()、prev()、index()
next(): 下一个兄弟节点
prev(): 上一个兄弟节点

index(): 返回在兄弟节点中的索引

this中返回的是原生的dom对象，不能直接调用jquery方法（必须是jquery对象才能调用jquery方法）
因此必须$('li').click(function() {
   $(this).css('background-color', 'red');
})

$('li').click(function() {
   $('li').css('background', '#888');
   $(this).css('background-color', 'red');
   console.log($(this).index());
})

七、addClass()和removeClass()
removeClass()清除该元素所有类名，removeClass('active')仅清除该元素的active类名

$('li').click(function() {
   $('.active').removeClass('active');
   $(this).addClass('active');
})
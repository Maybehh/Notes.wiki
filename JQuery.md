一、$选中
$==jQuery  $()就等于jQuery()，就是执行jQuery函数
查找dom元素用的是sizzle

$('div>p') $('.div') $('#div') 选中的仅有一个返回的是标签

$('div') 选中多个的
var oDiv = document...T/C... 是类数组
$(oDiv) 是类数组[div#demo, div.demo]（叫jquery对象）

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
3、.css('width') 返回当前width样式的值，这时无法链式调用，即取值无法链式调用（赋值可以）
   不能直接.css() 会报错

四、html()和text()
1、.text('123');
   .text('<span>span</span>') 结果内容就是<span>span</span>字符串
2、.html('<span>span</span>') 插入文本内容为span的span标签











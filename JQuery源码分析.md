一、链式以及实现
function jQuery(selector) {
  return new jQuery.prototype.init(selector);   //返回独立作用域的实例
}

jQuery.prototype = {
  init: function (selector) {
       var dom = document.getElementById(selector);
       this[0] = dom;
       this.length = 1;
       return this;
  },
  css: function () {
       console.log("css");
       return this;    //以实现链式
  },
  html: function () {
       console.log("html");
  }
}

一个函数的prototype指向Object
调用new jQuery.prototype.init(selector)后返回的this对象的_proto_指向init.prototype，但init.prototype指向Object，又因为css()方法在jQuery.prototype上，因此需要jQuery.prototype.init.prototype = jQuery.prototype;
jQuery('demo').css();才有效

链式调用：jQuery('demo').css().html();

二、避免类库碰撞，因此通过立即执行函数封闭自己的作用域  命名空间：var tool = {} 使用时要tool.啥的比较麻烦
(function() {
   window.jquery = window.$ = jQuery;
   function jQuery() {}
})
jquery('div').css().html();

三、结构化
(function(global, factory) {
   factory(global);
})(this, function(window) {}); //即factory的作用域是可以自行传参决定的

四、选中模块
$('<li>', {html: 123, dg: ds});  对象里的参数：若是方法存在就执行，没有就被当成属性加在li上
$($()) 参数可以是jquery对象

?:是忽略此子表达式（?:写在该子表达式里的前面）的意思
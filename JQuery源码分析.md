function jQuery(selector) {
  return new jQuery.prototype.init(selector);
}

jQuery.prototype = {
  init: function (selector) {
       var dom = document.getElementById(selector);
  },
  css: function () {
  }
}

一个函数的prototype指向Object
调用new jQuery.prototype.init(selector)后返回的this对象的_proto_指向init.prototype，但init.prototype指向Object，又因为css()方法在jQuery.prototype上，因此需要jQuery.prototype.init.prototype = jQuery.prototype;
jQuery('demo').css();才有效
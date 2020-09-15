一、event模块
1、为什么需要这一个模块
因为node单线程异步的特性

2、event.EventEmitter
var event = require('event');
var event1 = new event();

(1)on：添加事件
event1.on('call', function(name, age) {
   console.log('calling1', name, age);
})
event1.on('call', function() {
   console.log('calling2');
})
event1.on('call', function() {
   console.log('calling3');
})
event1.on('show', function() {
   console.log('show');
})

event1.emit('call', 'lw', '18');  //会依次执行call事件队列里的函数，即打印calling1, calling2, calling3
event1.emit('show');

(2)once：添加只触发一次的事件
event1.once('show', function() {
   console.log('show');
})

event1.emit('show');
event1.emit('show');
event1.emit('show');
只会打印一次show

(3)prependListener：和on一样，事件添加到事件队列头部
event1.on('call', function() {
   console.log('calling1');
})
event1.prependListener('call', function() {
   console.log('calling2');
})
event1.on('call', function() {
   console.log('calling3');
})
会依次执行call事件队列里的函数，即打印calling2, calling1, calling3

(4)prependOnceListener：和once一样，事件添加到事件队列头部
(5)emit：触发事件
(6)removeListener：删除某个事件

源码：
function eventEmitter() {
    this.eventList = {};
}

eventEmitter.prototype.on = function (eventname, cb) {
    if(!this.eventList[eventname]) {
         this.eventList[eventname] = [];
    }
    this.eventList[eventname].push(cb);
}

eventEmitter.prototype.emit = function (eventname, ...arg) {
    //var arg = Array.prototype.slice.call(arguments, 1);
    var arr = this.eventList[eventname];
    var self = this;
    arr.forEach(function (item) {
        item.apply(self, arg);
    }
}



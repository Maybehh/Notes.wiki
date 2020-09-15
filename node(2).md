一、event模块
1、为什么需要这一个模块
因为node单线程异步的特性

2、event.EventEmitter
var event = require('events');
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
var cb1 = function () {
    console.log('show');
}
event1.removeListener('show', cb1);
//仅仅是只remove show事件下的cb1函数，若show事件还有绑定其他的函数，还是依然会绑定的

(7)removeAllListeners
event1.removeAllListeners('show');  //移除show事件的所有绑定函数

(8)源码：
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

(9)event的继承
var event = require('events');

class phone extends event {
    sendMessage() {
        console.log(111);
    }
}

var iphone = new phone();
iphone.sendMessage();
iphone.on('call', function () {
    this.sendMessage();
});
iphone.emit('call');

二、fs模块
1、文件操作
(1)fs.readFile(file[, options], callback)
fs.readFile('./data.txt', 'utf-8', function (err, data) { //读取失败或成功后触发
     if(err) {
         console.log(err);
         return;
     }
     console.log(data);
});

(2)fs.readFileSync(file[, options])  //同步
(3)fs.writeFile(file, data[, options], callback)
fs.writeFile('./dest.txt', data, 'utf-8', function() { //data是要写入的数据，写入是覆盖写入，会把之前写的全部覆盖
     console.log('write success');
})
(4)fs.writeFileSync(file, data[, options])  //同步
(5)fs.stat(path, callback)   //读取文件的状态
(6)fs.statSync(path)
var stat = fs.statSync('./data.txt');
console.log(stat);
if(stat.isFile()) {  //判断是否是文件
   ....
})

2、文件夹操作
(1)fs.mkdir(path[, mode], callback)   //创建
fs.mkdir('./dir2', function () {
    fs.writeFile(...);
})
(2)fs.mkdirSync(path[, mode])
(3)fs.readdir(path[, options], callback)
var path = require('path');
fs.readdir('./dir2', function(err, data) {
   if(err) {
       console.log(err);
       return;
   }
   data.forEach(function (item) {
       //console.log(__dirname);
       var stat = fs.statSync('./dir2/' + item);  //stat是从当前命令行文件fs的位置开始的，在本例中是C:/..../fs/（自己建了一个fs文件夹，下有dir2下有各文件）
       console.log(item + '----' + stat.isFile());
   })
})
(4)fs.readdirSync(path[, options])
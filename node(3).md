一、网络操作
1、服务端api
http.createServer([requestListener])
http.IncomingMessage
http.ServerResponse

2、http.createServer([requestListener])会返回一个http.Server对象，参数requestListener会作为request事件的回调函数
例：
var http = require('http');
(1)
var server = http.createServer(function(res, req) {
    res.end('<h1>hello world</h1>');   //有请求就会触发，res是返回内容
})
server.listen(3000);

(2)同(1)
server.on('request', function(req, res) {  //请求时触发
    res.end('llw');
})

server.on('close', function () {})

3、
server.on('request', function(req, res) {  //请求时触发
    console.log(req.headers);
    console.log(req.url);   //localhost:3000后的东西，第一遍请求网址，第二遍请求图标（vue history模式下点击会请求跳转，如果后台没有返回一个页面就会乱，hash模式下就不会跳转，匹配路由用加载好的组件切换展示）
    console.log(req.method);  //GET/POST
    console.log(req.httpVersion);  //版本
    res.end('llw');
})

4、nodemon index.js 即可实时监控变化

5、写在请求体(http body)里的数据，如果一次仅处理一个请求的全部的话，有可能会阻塞而不能去接受处理其他用户的请求，不符合服务器的要求
req.on('data', function (data) {
    console.log(data);
})
req.on('end', function () {
    console.log('end');
})

6、res.end([data][, encoding][, callback])用于声明整个请求已经发送完毕，每个响应必须调用一次，放在最后（如果没有写就会一直在请求，即数据请求回来了显示了也会一直在请求，一直在转）

7、res.write(chunk[, encoding][, callback])用于往请求主体汇总写入数据(会拼接在res.end之前)

8、res.statusCode() 可操作响应状态码
res.statusCode = 200

9、res.statusMessage() 可操作响应状态信息

10、res.writeHead(statusCode[, statusMessage][, callback])

11、express插件
var url = require('url');

function epx() {
    this.routers = [];
}
epx.prototype.use = function (route, fn) {
    this.routers.push({
        path: route,
        fn: fn
    })
}
epx.prototype.handle = function (req, res) {
    var count = 0;
    var obj = url.parse(req.url, true);  //true把req.url变成对象
    req.pathName = obj.pathname;
    req.query = obj.query;
    while(true) {
        var layer = this.routers[count++];
        if(!layer) {
            return false;
        }
        if(req.pathName === layer.path) {
            layer.fn(req, res);
            return true;
        }
    }
}
module.exports = epx;

实例：
var fs = require('fs');
var url = require('url');
var epx = require('./lib/epx');

var app = new epx();
app.use('/taobao', function (req, res) {
    render('taobao.html', res);
})
app.use('/baidu', function (req, res) {
    render('baidu.html', res);
})
app.use('/form', function (req, res) {
    render('form.html', res);
})
app.use('/index', function (req, res) {
    render('index.html', res);
})
app.use('/api', function (req, res) {
    var query = req.query || {};
    if(query.user === 'llw' && query.pd === '123456') {
       res.end('login success')
    }else {
       res.end('login fail')
    }
})
var server = http.createServer(function (req, res) {
    if(app.handle(req, res)) {
        return;
    }else {
       res.end('404');
       res.statusCode = 404;
    }
})

function render(fileName, res) {
    fs.readFile('./views/' + fileName, function (err, data) {
        if(err) {
            res.statusCode = 500;
            res.end('500');
        }
        res.end(data);
    })
}

12、<a href="/taobao"></a>  //    /taobao是该项目根目录下的taobao  目录结构是web/view/index....等html文件，即会变成web/taobao，在web开启了node服务器，就变成了localhost:3000/taobao，再经过解析
一、网络操作
1、服务端api
http.createServer([requestListener])
http.IncomingMessage
http.ServerResponse

2、例：
var http = require('http');

var server = http.createServer(function(res, req) {
    res.end('<h1>hello world</h1>');   //有请求就会触发，res是返回内容
})
server.listen(3000);


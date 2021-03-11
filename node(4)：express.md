### 一、托管静态文件
+ 静态文件的原理就是fs.readFile((content) => {})后res.end(content)
+ express.static() 参数就是静态文件存放目录，通过拼接url后readFile()后res.end()
+ app.use()第一个参数是虚拟路径（真实的文件目录不存在，但是访问就必须加上这个路径访问）
+ 可以有多个目录作为静态资源目录（可以写多次app.use(express.static('..'))）
### 二、use
`app.use((req, res) => {});` 处理所有的请求
+ 一旦匹配就不再匹配了，因此顺序很重要
### 三、中间件
#### 1. use方式
```
app.use('/user', (req, res, next) => {
   console.log('有人');
   next();
});
app.use('/user', (req, res, next) => {
   console.log('来了');
   next();
});
app.use('/user', (req, res) => {
   console.log('结束');
});
//next方法的作用是把请求传递到下一个中间件
```
#### 2. 路由方式(get/post/put/delete)
1. 使用
```
app.get('/user', (req, res, next) => {
   console.log('有人');
   next();
}, (req, res, next) => {
   console.log('来了');
   next();
}, (req, res) => {
   console.log('来了');
   res.send('abc');
});
```
2. next('route')
+ 跳转到下一个路由（路由是有app.get/post/put/delete之类的，下面的第一个app.get只是一个路由）
```
app.get('/user', (req, res, next) => {
   console.log('有人');
   next('route');
}, (req, res) => {
   console.log('来了');
   res.send('abc');
});

app.get('/user', (req, res) => {
   console.log('结束');
   res.send(111);
});
```
3. 其他写法具体见官方文档
#### 3、body-parser
+ 提交数据参数处理中间件
+ 仅处理post请求
```
const bodyParser = require('body-parser');
//处理application/x-www-form-urlencoded类型
app.use(bodyParser.urlencoded({extended: false}));
//处理json类型
app.use(bodyParser.json());
 
app.post('/login', (req, res) => {
   let data = req.body;
   if(data.username == 'admin' && data.password == '123') {
       res.send('success');
   } else {
       res.send('failure');
   }
});
``` 
+ get请求中使用`req.query`就可以拿到提交数据对象，无需通过中间件
+ put delete
```
app.put('/login', (req, res) => {
   res.end('put');
});
app.delete('/login', (req, res) => {
   res.end('delete');
});
```
#### 四、express.static()见官方文档
#### 五、path.resolve()见官方文档
#### 六、[链接地址](http://javascript.ruanyifeng.com/nodejs/express.html)
+ var app = express()
    - app实际上是一个函数
    - http.createServer(app)
+ next()带有参数，看具体参数的解释后执行
+ 如果要指定HTTP头信息，回调函数就必须使用setHeader和end，其他情况下end或send都可以
+ 发送文件使用sendFile
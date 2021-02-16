### 一、托管静态文件
+ 静态文件的原理就是fs.readFile((content) => {})后res.end(content)
+ express.static() 参数就是静态文件存放目录，通过拼接url后readFile()后res.end()
+ app.use()第一个参数是虚拟路径（真实的文件目录不存在，但是访问就必须加上这个路径访问）
+ 可以有多个目录作为静态资源目录（可以写多次app.use(express.static('..'))）
### 二、use
`app.use((req, res) => {});` 处理所有的请求
+ 一旦匹配就不再匹配了，因此顺序很重要
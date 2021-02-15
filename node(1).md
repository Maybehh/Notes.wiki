### 一、chrome架构
+ html是webkit内核解析的，js是v8引擎解析的
+ node就是写在服务器的js
### 二、
1. node.js是一个基于chromeV8引擎的js运行环境
2. node.js使用了一个事件驱动、非阻塞式I/O的模型，使其轻量又高效
3. node.js的包管理器npm，是全球最大的开源库生态系统
### 三、node.js的模块系统
1. nodejs的模块系统是基于commonjs规范
2. commonjs规范
commonjs规范加载模块是同步的，也就是说，只有加载完成，才能执行后面的操作。AMD规范则是非同步加载模块，允许指定回调函数。由于nodejs主要用于服务器编程，模块文件一般都已经存在于本地硬盘，所以加载起来比较快，不用考虑非同步加载的方式，所以commonjs规范比较适用。但是，如果是浏览器环境，要从服务器端加载模块，这时就必须采用非同步模式，因此浏览器端一般采用AMD规范。
3. module.exports和exports的区别
+ 导出的是module.exports
+ 会先隐式地var module.exports = {}
+ 两种module.exports的方式
```
function add() {}
(1)module.exports = add  //把add这个函数导出，是函数
(2)module.exports.add = add   //把add这个函数加在隐式{}里后导出，是对象

exports：
是var exports = module.exports
(1)如果是exports = add，则导出的是{} //因为导出的是module.exports
(2)如果是exports.add = add，则导出的是{add}  //因为.是在exports里加属性，而exports又指向module.exports（引用值），因此是同一个地址，即相当于是在module.exports里加add属性
```
4. 模块会有缓存机制，多次require一个模块，只有第一次会真正去加载并进行缓存，之后都是读取缓存数据
5. 模块化的变量不会污染全局变量（获取不了没有exports的全局变量）
(function(exports, require, module, __filename, __dirname){..})
是写在每个js文件里的，每个js文件都有五个参数有着相关信息
6. 三种：
+ common.js
+ amd(require.js)
+ cmd(sea.js)
### 三、包
一个文件夹中由多个js等其他类型文件和package.json组成  
它就是一个包，package.json写明这个包的信息
+ 全局安装的包位于node.js环境的node_modules目录下，全局安装的包一般用于命令行工具
+ 
### 四、package.json
1. main字段：这个字段的值是你程序主入口模块的id，如果其他用户需要你的包，当用户调用require()方法时，返回的就是这个模块的导出(exports)
2. dependencies：指定了项目运行所依赖的模块
3. devDependencies：指定项目开发所需要的模块
4. 指定版本：比如1.2.2，遵循'大版本.次要版本.小版本'的格式规定，安装时只安装指定版本。
+ 波浪号：比如~1.2.2，表示安装1.2.x的最新版本（不低于1.2.2），但不安装1.3.x，也就是说安装时不改变大版本号和次要版本号。
+ 插入号：比如^1.2.2，表示安装1.x.x的最新版本（不低于1.2.2），但是不安装2.x.x，也就是说安装时不改变大版本号。需要注意的是，如果大版本号为0，则插入号的行为与波浪号相同，这是因为此时处于开发阶段，即使是次要版本号变动，也可能带来程序的不兼容。
+ latest：安装最新版本
### 五、npm的使用
1. npm init：自动生成一个package.json文件
+ npm init -y 可以直接跳过选项，默认生成package.json
2. npm install：安装一个包依赖
3. npm uninstall：卸载模块
4. 在包里执行 node . 会默认执行包的入口文件
5. require的参数是包里的package.json里的name选项
6. npm install --production 仅仅安装生产环境所需要的包
### 六、node.js的模块分为两类
1. 原生模块：原生模块是在node.js源代码编译的时候编译进了二进制执行文件，加载速度最快
2. 文件模块：文件模块是动态加载的，加载的速度比原生模块慢，但是node.js对原生模块和文件模块都进行了缓存，于是在第二次require时，是不会有重复开销的
3. require方法接收以下几种参数的传递
+ (1)http, fs, path等，原生模块（node.js封装好的）
+ (2)./mod或../mod相对路径的文件模块
+ (3)绝对路径的文件模块
+ (4)vue,非原生模块的文件模块（vue等是别人写好的，不是node里面封装好的，是引用的，因此是文件模块）
+ 注意：相对路径和绝对路径都是找的指定位置的文件，非原生模块的文件模块则是先查找到当前目录下的node_modules，如果没有就找父目录，直到根目录
### 七、终端基本命令
+ notepad 打开记事本
+ mspaint 打开画图
+ calc 打开计算机
+ write 写字板
+ sysdm.cpl 打开环境变量设置窗口
+ 环境变量的作用是设置所在目录，通过命令行可以不用进入对应目录输入文件名就可以打开对应文件
+ md 创建目录
+ rmdir(rd) 删除目录，目录内没有文档
+ rd /s/q 文件名   有子目录的删除 /s是子目录，/q是不给用户显示删除之类的反馈信息，安静地删除
+ echo on a.txt 创建空文件
+ echo 123 > a.txt a.txt覆盖写入123
+ del 删除文件
+ rm 文件名 删除文件
+ cat 文件名 查看文件内容
+ cat > 文件名 向文件中写上内容  回车后会等待输入 ctrl+C结束输入
+ 使用>是覆盖写入，>>是追加写入
### 八、REPL
+ read-eval-print-loop 读取代码-执行-打印结果-循环这个过程
+ node命令进入REPL环境
+ _表示最后一次的执行结果
+ .exit退出REPL环境
### 八、global全局导出
```
//导出js文件中
var flag = 123;
global.flag = flag;

//导入js文件中
require('./index.js');   //第一次会去执行index.js文件一次，然后缓存，多次require会直接从缓存获取，不会再执行index.js了
console.log(global.flag);
```
### 九、获取json
```
//json中
{
   "username": "离开"
}

//获取
var m = require('data.json');
console.log(m);   //m是对象{username: "离开"}
```
### 十、不写后缀会默认按 js、json、node三种文件顺序去读取
+ 读取到一种后就不会继续读取了
### 十一、yarn
1. 安装
`npm install -g yarn`
2. 常用命令
+ yarn init 初始化包
+ yarn add 安装包
+ yarn add xxx --dev 开发环境包
+ yarn remove 移除包
+ yarn upgrade 更新包
+ yarn global add xxx 全局
+ 设置下载镜像的地址
```
npm config set registry url  
yarn config set registry url  
```
+ yarn install 安装所有依赖
+ yarn run 执行命令 

### 一、注意点：
+ 在package.json文件中dependencies是生产过程中各插件的版本号
+ 而devDependencies是开发过程中各插件的版本号
+ ^是大于该版本号的意思
+ 代码合成打包的时候不需要将插件给打包进去，拿到代码的人使用npm init就可以将package.json中的插件安装完毕
+ 打包到服务器端时，localhost:8080访问服务器时如果有index.html是会默认打开该文件的，没有的话才会打开服务器端的文件目录
+ css独立打包会出现图片位置不一的情况，因此要打包到服务器，注意rules的改变./[name].[ext]
+ webpack、less去看官方文档以及上传的ppt
+ webpack是基于node构建的，node的所有语法在webpack中都是支持的
+ webpack打包生成的bundle.js默认是严格模式的（导入mui.js等第三方js中有用到在严格模式中被禁用的东西时会报错）
    - 移除严格模式
    ```
    npm install babel-plugin-transform-remove-strict-mode
    .babelrc：
    {
        "plugins": ['transform-remove-strict-mode']
    }
    //其他方法见具体github文档
    ```
+ touch-action：谷歌在移动端的优化的类名，可以查mdn看具体用法（可以去除谷歌中的控制台警告问题）
### 二、nrm
+ nrm的作用是切换下载包的源地址
+ 切换后使用命令还是使用npm
```
npm i nrm -g
nrm ls  //ls就是list，查看可以使用的安装包的源地址
nrm use cnpm //现在就是使用cnpm源地址，并没有安装cnpm，无法使用cnpm命令
npm i xx //还是使用npm命令进行操作
```
### 三、常见的静态资源
+ Js
 1. .js  .jsx  .coffee  .ts
+ css
 1. .css  .less  .sass  .scss
+ images
 1. .jpg  .png  .gif  .svg  .bmp
+ 字体文件(fonts)
 1. .svg  .ttf  .eot  .woff  .woff2
+ 模板文件
 1. .ejs  .jade  .vue
### 四、webpack作用
+ 能够处理JS文件的互相依赖关系
+ webpack能够处理JS的兼容问题，把高级的、浏览器不识别的语法转化为低级的、浏览器可以识别的语法
### 五、使用
#### 1、命令
```
webpack 要打包的文件路径 打包好的输出文件路径
打包的结果会放在指定的输出文件路径下，包括bundle.js、index.html、图片，css文件等样式文件会被一起写在bundle.js中
```
#### 2、使用配置文件
+ 使用配置文件就可以直接使用webpack命令而不用指定文件在命令里
```
输入webpack时，webpack做了以下几步：
1、首先，webpack发现，我们并没有通过命令的形式指定入口和出口
2、webpack会项目根目录中找webpack.config.js的配置文件
3、当找到配置文件后，会去解析执行这个配置文件，当解析执行完配置文件后，就得到了配置文件中导出的配置对象
4、当webpack拿到配置对象后，就拿到了配置对象中指定的入口和出口，然后进行打包构建
```
#### 3、webpack-dev-server 自动打包编译
```
在配置文件的script中配置命令
'script': {
   'dev': 'webpack-dev-server'
}
使用 npm run dev 就相当于执行 webpack-dev-server
```
+ 注意：webpack-dev-server 这个工具，如果想要正常运行要求在本地项目中必须安装webpack（即使全局安装了webpack也得在项目文件夹里再安装一个本地的）
#### 4、webpack-dev-server 下的 bundle.js
+ webpack-dev-server 会把项目打包到服务器上，可根据结果的地址访问，此时的bundle.js不是输出在配置文件指定的位置上了
+ 看命令执行结果看具体的webpack output 的位置，html应该引入这个地址下的bundle.js，而不是项目目录里的bundle.js（两个bundle.js不是同一个）
+ webpack-dev-server 打包生成的 bundle.js 并没有存放在实际的物理磁盘上而是直接托管到了电脑的内存中，所以在打包后的项目根目录下，找不到bundle.js（原因是快）
#### 5、命令参数
##### 1、命令中加参数（可在配置文件script中配置）
```
--open 打开浏览器
--port 3000 端口为3000
--contentBase src  网址打开后的默认位置，路径是文件夹的话就会默认打开index.html  //设置项目中的相对路径的根目录
--hot 热更新 每次只打包更新修改的部分而不重新打包整个文件， 修改css样式表时会无刷新浏览器更新，修改js或在js中修改样式就会刷新浏览器更新，这样子可以减少请求的发送
```
##### 2、devSerer配置
```
const webpack = require('webpack');

devServer: {
    open: true,
    port: 3000,
    contentBase: 'src',
    hot: true
}, 
plugins: [
    new webpack.HotModuleReplacementPlugin()
]
```
#### 6、把页面放到内存中
+ 放入内存的所有文件都在服务器根目录下
##### 1、
```
1、npm i html-webpack-plugin

2、配置文件中
const htmlwebpackPlugin = require('html-webpack-plugin');
plugins: [
   new htmlwebpackPlugin({  //创建一个在内存中生成HTML页面的插件
       template: path.join(__dirname, './src/index.html);  //指定要放在内存中的界面
       filename: 'index.html'  //生成的在内存中保存的页面名字
   })
]

3、打包即可
```
##### 2、使用html-webpack-plugin后，页面中无需手动引入bundle.js，插件会自动生成script标签引入正确位置的bundle.js后插入在页面中
#### 7、使用样式表
+ link href 会发起二次请求
+ 在main.js导入
```
webpack默认只能处理js文件，处理其他类型文件需要第三方加载器loader

1、npm i style-loader css-loader less-loader
   装sass-loader要先装node-sass（看提示，npm可能装不了node-sass，得用cnpm）
2、配置
module: {
   rules: [
      { 
        test: /\.css$/,
        use: ['style-loader', 'css-loader'],  //调用顺序从右到左，处理结果后给前一个loader，如先css-loader处理，处理后的结果再交给style-loader处理，最后的结果直接交给webpack进行打包合并，最终输出到bundle.js中
      }, {
        test: /\.less$/,
        use: ['style-loader', 'css-loader', 'less-loader']
      }, {
        test: /\.sass$/,
        use: ['style-loader', 'css-loader', 'sass-loader']
      }
   ]
}
```
#### 8、url-loader
##### 1、
```
1、npm i url-loader file-loader
2、{
        test: /\.(jpg|png|gif|bmp|jpeg)$/,
        use: 'url-loader'
   },
   {
        test: /\.(ttf|eot|svg|woff|woff2)$/,
        use: 'url-loader'
   }
```
##### 2、默认情况下是生成base64编码的图片
```
use: 'url-loader?limit=3333'
limit给定的值是图片的大小，如果图片大小大于或等于limit的值，则不会被编译成base64
但引用的图片的名字会被重命名
```
```
use: 'url-loader?limit=3333&name=[name].[ext]'
保持原来的名字和后缀
```
##### 3、webpack-dev-server下会把图片打包到根目录下（同bundle.js）
+ 当两张同名图片出现在不同文件夹下，打包后就会覆盖
+ 解决：
```
use: 'url-loader?limit=3333&name=[hash:8]-[name].[ext]'
```
#### 9、引入bootstrap
```
1、<link href="/node_modules/bootstrap/dist/css/bootstrap.css">  //注意当前/的位置，看--contentBase参数  //二次请求

2、import 'bootstrap/dist/css/bootstrap.css'
//如果要通过路径的形式去引入node_modules中的相关文件，可以直接省略路径前面的node-modules这一目录，直接写包名+具体的文件路径，默认会去node_modules中找 
```
#### 10、json中不能写注释
#### 11、babel
+ webpack只能处理一部分es6新语法，需要借助loader
##### 1、在webpack中，可以运行如下两套命令，安装两套包，去安装babel相关的loder功能（两套都要下载）：
```
1、cnpm i babel-core babel-loader babel-plugin-transform-runtime -D  //下载转换
2、cnpm i babel-preset-env babel-preset-stage-0 -D  //下载语法
```
##### 2、配置
```
{
   test: /\.js$/,
   use: 'babel-loader',
   exclude: /node_modules/    //除node_modules之外的js才需要处理，而且转换node_modules后会项目会无法运行
}
```
##### 3、在项目根目录中新建一个叫做.babelrc的babel配置文件，这个配置文件属于JSON格式
```
{
   'presets': ['env', 'stage-0'],   //语法
   'plugins': ['transform-runtime']   //插件
}
```
### 六、webpack与vue
#### 1、包的查找规则：
找到node_modules中的对应包的文件夹，打开后找到package.json的包配置文件，在package.json中查找main属性（main属性指定了这个包在被加载时候的入口文件）
#### 2、使用
##### 1、npm i vue -S
##### 2、main.js中
`import Vue from 'vue';` 导入的Vue构造函数功能不完整，只是提供了runtime-only的方式，并没有提供像网页中那样的使用方式，查看包后发现引入的是vue.runtime.only.js
##### 3、解决2的问题：
+ `import Vue from '../node_modules/vue/dist/vue.js';`
+ webpack.config.js配置文件设置
```
resolve: {
   alias: {  //修改vue被导入时候的包的路径 
       'vue$': 'vue/dist/vue.js'
   }
}
```
#### 3、在runtime-only下使用VUE单文件组件
##### 3.1、webpack需要loader
+ `cnpm i vue-loader vue-template-compiler -D`
+ 
```
{
   test: /\.vue$/,
   use: 'vue-loader'
}
```
##### 3.2、render渲染（webpack在runtime-only下单文件组件必须使用render才能渲染）
```
render (createElements) {
   return createElements(login);
}

简写： render: h => h(login);
```
#### 4、vue-router
```
import Vue from 'vue';
import VueRouter from 'vue-router';
Vue.use(VueRouter);
```
#### 5、抽离路由模块
`export default router`
### 七、webpack发布
#### 1、新建webpack.pub.config.js
+ 把webpack.config.js的内容复制到webpack.pub.config.js中
+ 在package.json中配置
```
"scripts": {
    "pub": "webpack --config webpack.pub.config.js"
}
```
+ 打包
```
npm run pub
//这样子打包的配置文件就是webpack.pub.config.js
```
+ 这样子重新定义发布情况下的配置文件进行发布
#### 2、打包结果dist文件夹中图片集中放置在images文件夹里
```
use: 'url-loader?limit=3333&name=images/[hash:8]-[name].[ext]'
```
#### 3、每次打包前先删除原来的dist文件夹，以免dist文件夹中保留有之前打包的未覆盖结果
+ 插件clean-webpack-plugin
```
const cleanWebpackPlugin = require('clean-webpack-plugin');
new cleanWebpackPlugin (['dist', 'aaa']);  //参数是要删除的文件夹名称
```
#### 4、分离第三方包
```
const webpack = require('webpack');

entry: {
   vendors1: ['jquery', 'vue']   //把要抽离的第三方包的名称放到这个数组中
}

plugins: [
   new webpack.optimize.CommonsChunkPlugin({
       name: 'vendors1',    //指定要抽离的入口名称
       filename: 'vendors.js'   //将来在发布的时候，除了会有一个bundle.js，还会多一个vendors.js文件，里面存放了所有的第三方包
   })
]

这个时候多了js文件，放入到js目录中
output: {
   path: path.join(__dirname, './dist'),
   filename: 'js/bundle.js'
},
plugins: [
   new webpack.optimize.CommonsChunkPlugin({
       name: 'vendors1',
       filename: 'js/vendors.js'
   })
]
```
#### 5、压缩代码
```
plugins: [

//压缩js代码
   new webpack.optimize.UglifyJsPlugin({
       compress: {   //配置压缩选项
           warnings: false   //移除警告
       }
   }),
   new webpack.optimize.DedupePlugin({   //设置为产品上线环境 ，进一步压缩JS代码
       'process.env.NODE_ENV': '"production"'
   }),

//压缩html代码
   new htmlwebpackPlugin({
       template: path.join(__dirname, './src/index.html),
       filename: 'index.html',
       minify: {
          collapseWhitespace: true,  //合并多余空格
          removeComments: true,  //移除注释
          removeAttributeQuotes: true  //移除属性上的双引号
       }
   })
]
```
#### 6、抽离css文件
```
const ExtractTextPlugin = require('extract-text-webpack-plugin');
module: {
   rules: [
       {
           test: /\.css$/, 
           use: ExtractTextPlugin.extract({
               fallback: 'style-loader',
               use: 'css-loader', 
               publicPath: '../'  //指定抽取的时候，自动为图片路径等加上../前缀
           })
       },
       {
           test: /\.scss$/, 
           use: ExtractTextPlugin.extract({
               fallback: 'style-loader',
               use: ['css-loader', 'sass-loader']
           })
       }
   ]
},
plugins: [
   new ExtractTextPlugin('css/style.css')   //抽取css文件
]

//这样子打包后所有的scss、css样式表都会被放进输出文件夹下的css文件夹下的style.css输出文件而不是默认写进bundle.js了
```
#### 7、压缩抽离出来的css文件
```
const OptimizeCssAssetsPlugin = require('optimize-css-assets-webpack-plugin');
plugins: [
   new OptimizeCssAssetsPlugin();
]
```
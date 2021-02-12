### 一、注意点：
+ 在package.json文件中dependencies是生产过程中各插件的版本号
+ 而devDependencies是开发过程中各插件的版本号
+ ^是大于该版本号的意思
+ 代码合成打包的时候不需要将插件给打包进去，拿到代码的人使用npm init就可以将package.json中的插件安装完毕
+ 打包到服务器端时，localhost:8080访问服务器时如果有index.html是会默认打开该文件的，没有的话才会打开服务器端的文件目录
+ css独立打包会出现图片位置不一的情况，因此要打包到服务器，注意rules的改变./[name].[ext]
+ webpack、less去看官方文档以及上传的ppt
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
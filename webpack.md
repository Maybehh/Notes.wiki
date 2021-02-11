### 一、注意点：
+ 在package.json文件中dependencies是生产过程中各插件的版本号
+ 而devDependencies是开发过程中各插件的版本号
+ ^是大于该版本号的意思
+ 代码合成打包的时候不需要将插件给打包进去，拿到代码的人使用npm init就可以将package.json中的插件安装完毕
+ 打包到服务器端时，localhost:8080访问服务器时如果有index.html是会默认打开该文件的，没有的话才会打开服务器端的文件目录
+ css独立打包会出现图片位置不一的情况，因此要打包到服务器，注意rules的改变./[name].[ext]
+ webpack、less去看官方文档以及上传的ppt
### 二、nrm
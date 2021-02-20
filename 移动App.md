### 一、某些概念
- webApp： 基于浏览器实现的，有特定功能的网站，如百度脑图
    + 优点：跨平台
    + 缺点：依赖网络，有白屏效果，用户体验差，不能调用底层设备，如摄像头
- nativeApp：用android和object-c等原生语言开发的
    + 优点：体验好，非常适合做游戏（性能高），可以直接调用底层设备
    + 缺点：不能跨平台
- hybridApp：利用前端所学知识开发移动端App，兼具2者优势
    + 优点：跨平台，体验好，能调用底层设备
    + 缺点：相对于原生开发App体验差，不适合做游戏
    + 其中一种方式就是给web代码包裹native container
- 注意：使用Java或者ios开发的代码会被编译为原生的机器码（二进制码），java等是编译执行，js是解释执行
- ionic、weex、react-native三个打包工具，可以把程序打包成移动app
    + angular与ionic
    + vue与weex
    + react与react-native
    + 注意是固定搭配，用什么框架开发的就必须用什么打包工具


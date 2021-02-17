### 一、类似jq的api，移动端的jq
+ 移动端很少用jq
### 二、谷歌模拟器中不能触发swipe事件，可以触发tap事件
### 三、zepto定制
1. cmd进入zepto-master目录
2. npm install
3. 编辑make文件，找到target.build
4. `modules = (env['MODULES'] || 'zepto event ajax from ie').split(' ')`
'zepto event ajax from ie'这里添加所要定制的模块，如'zepto event ajax from ie fx selector touch'
5. npm run-script dist
6. 打开dist，里面的zepto.js就是定制好的
### 四、官方文档
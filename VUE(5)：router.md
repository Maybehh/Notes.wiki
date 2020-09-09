1、__dirname是当前文件夹名
import hello from '@/component/home';

写在webpack.base.conf.js(在build文件目录下)：
@ = resolve('src')
function resolve(dir) {
   return path.join(__dirname, '..', dir);  //'..'是上一级
}

2、var router = new VUE
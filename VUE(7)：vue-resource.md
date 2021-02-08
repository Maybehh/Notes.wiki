### 一、安装
<script src="https://cdn.jsdelivr.net/npm/vue-resource@1.5.1"></script>
### 二、使用
```
<input type="button" @click="getInfo">

//设置根路径
Vue.http.options.root = 'http://vue.studyit.io/';  //最后斜杠可加可不加
Vue.http.options.emulateJSON = true;   //全局设置post方式提交内容类型

methods: {
    getInfo () {//要以相对路径开头且开头不能为/，否则不会启用根路径配置，开头/的话会被匹配成当前js文件所在的根目录
        this.$http.get('api/getprodList').then(function (result) {
             console.log(result.body)
        });

        //发起post请求  application/x-www-form-urlencoded表单格式所有服务器都可以处理
        //手动发起的post请求，默认没有表单格式，是application/json，所以有的服务器处理不了
        //设置{emulateJSON: true}设置提交内容类型为application/x-www-form-urlencoded
        this.$http.post('http...', {}, {emulateJSON: true}).then(function (result) {
             console.log(result.body)
        });

        this.$http.jsonp('http...').then(function (result) {
             console.log(result.body)
        });
    }
}
```
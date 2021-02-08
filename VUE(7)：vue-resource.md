### 一、安装
<script src="https://cdn.jsdelivr.net/npm/vue-resource@1.5.1"></script>
### 二、使用
```
<input type="button" @click="getInfo">

methods: {
    getInfo () {
        this.$http.get('http...').then(function (result) {
             console.log(result.body)
        });

        //发起post请求  application/x-www-form-urlencoded
        //手动发起的post请求，默认没有表单格式，所以有的服务器处理不了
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
### 一、见官方文档
### 二、多个并发请求
```
axios.all([getUserAccount(), getUserPermissions()])
  .then(axios.spread(function (acct, perms) {
    // 两个请求现在都执行完成
    // acct是getUserAccount()的请求返回数据
    // perms是getUserPermissions()的请求返回数据
  }));
```
### 三、自定义请求
```
const instance = axios.create({
  baseURL: 'https://some-domain.com/api/',
  timeout: 1000,
  headers: {'X-Custom-Header': 'foobar'}
});
instance.get();
instance.request();
```
### 四、拦截器
```
const instance = axios.create({
  baseURL: 'https://some-domain.com/api/',
  timeout: 1000,
  headers: {'X-Custom-Header': 'foobar'}
});

instance.interceptors.request.use(config => {
    //对请求配置参数做处理
    return config;  //返回配置参数
})
```
### 五、在VUE中使用axios
+ vue没有Vue.use(axios)
#### 1、使用
```
import axios from 'axios';
Vue.prototype.$axios = axios;  //将axios绑定在vue原型上，其他组件中可以使用this.$axios

组件中：
methods: {
   getData () {
      this.$axios.get(url, {})
          .then();
   }
}
```
#### 2、axios不支持跨域
```
解决方法：在webpack里设置
module.exports = {
   dev: {
      proxyTable: {   //在代理里设置
           target: 'http://....', //设置调用的接口域名和端口号，注意加http
           pathRewrite: {  //我们在axios里写的地址是'/'，实际上会把请求发送到http://....
                '^/api': '/'
           }
      }
   }
}
```
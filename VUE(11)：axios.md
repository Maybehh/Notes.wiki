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
### 一、创建数据库
#### 1、indexedDB.open('testDB', 1);  //名字和版本号
```
var request = indexedDB.open('testDBLeo', 1);  //有这个数据库就会打开，没有就会创建，版本号只能往上走，不能回退，回退就会onerror
request.onsuccess = function () {}
request.onerror = function () {}
reuqest.onupgradeneeded = function () {} //版本升级触发的事件
```
### 二、创建表
#### 1、createObjectStore('test');  //表名
```
request.onupgradeneeded = function () {
    var db = request.result;
    db.createObjectStore('test');
}
```
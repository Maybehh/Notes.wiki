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
#### 2、设置主键的两种方法
##### 2.1 设置自增主键（autoIncrement: true）
key的值是从1开始递增，1、2、3...
```
var json = {
   "id": '1001',
   "name": 'leonard',
   "sex": 'male'
}
var db = request.result;
db.createObjectStore('test', {autoIncrement: true});
var transaction = db.transaction('test', 'readwrite'); //对test表进行读写
var store = transaction.objectStore('test'); //获取test表
store.add(json);
```
##### 2.2 取数据中字段作为主键（keyPath: 字段名）
```
var json = [{
   "id": 1001,
   "name": 'leonard',
   "sex": 'male'
}, {
   "id": 1002,
   "name": 'leonard',
   "sex": 'male'
}]
var db = request.result;
db.createObjectStore('test', {keyPath: 'id'});   //id作为主键
var transaction = db.transaction('test', 'readwrite'); //对test表进行读写
var store = transaction.objectStore('test'); //获取test表
for(var i = 0; i < json.length; i++) {
  store.add(json[i]);
}
```
### 三、增删改查
#### 1、事务的模式
##### 1.1 读写模式 readwrite
##### 1.2 只读模式 readonly 默认
#### 2、add()
#### 3、get()
```
//字段作为主键
var requestNode = store.get(1002);  //get()参数是key值
requestNode.onsuccess = function () {
    console.log(requestNode.result.name);
}

//自增主键
var requestNode = store.get(1);  //get()参数是key值
requestNode.onsuccess = function () {
    console.log(requestNode.result.name);
}
```
#### 4、getAll()
```
var requestNode = store.getAll();  //不需要参数
requestNode.onsuccess = function () {
    console.log(requestNode.result[0].name);
}
```
#### 5、put() 修改数据
```
var requestNode = store.put(json); //继续添加数据
requestNode.onsuccess = function () {}
requestNode.onerror = function () {}
```
#### 6、delete() 删除某一条数据
```
store.delete(1); //key值
```
#### 7、clear() 删除所有数据
```
store.clear();
```
### 四、索引
#### 1、创建索引
```
var db = request.result;
var store =  db.createObjectStore('test', {keyPath: 'id'});
store.createIndex('indexname', 'name', {unique: true  //出现重复就没有数据});   //索引名称、建立索引字段（可为数组或空）、索引配置参数
```
#### 2、获取索引
```
var db = request.result;
var transaction = db.transaction('test', 'readwrite');
var store = transaction.objectStore('test');
var index = store.index('indexname');
index.get('Leonard').onsuccess = function (e) {
     console.log(e.target.result.age);
}
```
### 五、游标
#### 1、创建游标
```
var db = request.result;
var store =  db.createObjectStore('test', {keyPath: 'id'});

//符合条件的key的数据
//only(z)
var requestNode = store.openCursor(IDBKeyRange.only(201));
requestNode.onsuccess = function () {
    console.log(requestNode.result.value);
}

//upperBound(z, false)可省略false参数   <=z的key的数据
var requestNode = store.openCursor(IDBKeyRange.upperBound(201));
requestNode.onsuccess = function () {
    console.log(requestNode.result.value);
}

//upperBound(z, true)   <z的key的数据
var requestNode = store.openCursor(IDBKeyRange.upperBound(201, true));
requestNode.onsuccess = function () {   //会对requestNode结果进行遍历
    var cursor = requestNode.result;
    if(cursor) {
        console.log(cursor.value);
        cursor.continue();
    }
}

//lowerBound(z, false)可省略false参数   >=z的key的数据
var requestNode = store.openCursor(IDBKeyRange.lowerBound(201));
requestNode.onsuccess = function () {
    console.log(requestNode.result.value);
}

//lowerBound(z, true)可省略false参数   >z的key的数据
var requestNode = store.openCursor(IDBKeyRange.lowerBound(201, true));
requestNode.onsuccess = function () {
    console.log(requestNode.result.value);
}

//bound(x, y)  >=x && <=y
//bound(x, y, true, true)  >x && <y
//bound(x, y, true, false)  >x && <=y
//bound(x, y, false, true)  >=x && <y

//其他参数: next顺序查询、prev逆序查询  nextunique顺序唯一查询 prevunique逆序唯一查询
//store.openCursor(IDBKeyRange.upperBound(201), 'prev');
```
#### 2、游标索引结合使用
```
var db = request.result;
db.createObjectStore('test', {keyPath: 'id'});
var transaction = db.transaction('test', 'readwrite');
var store = transaction.objectStore('test');
store.createIndex('indexname', 'name', {unique: true});
var index = store.index('indexname');
var requestNode = index.openCursor(IDBKeyRange.upperBound(31));

requestNode.onsuccess = funcion () {
    var cursor = requestNode.result;
    if(cursor) {
        if(cursor.value.name == 'leo') {
           cursor.update({
               "id": 209,
               "name": "leoooo",
               "age": 31
           });
           cursor.delete().onsuccess = function () {}
        }
        console.log(cursor.value);
        cursor.continue();
    }
}
```
### 六、indexedDB与web storage比较
#### 1、优势
##### 1.1 存储类型更加丰富
##### 1.2 条件搜索优势明显
##### 1.3 可以在worker中使用
##### 1.4 存储容量大
#### 2、缺点
##### 1.1 兼容
##### 1.2 跨域存储限制（localstorage没有跨域问题， sessionstorage、indexedDB有）
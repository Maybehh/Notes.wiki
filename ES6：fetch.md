#### 一、GET
```
fetch('http://127.0.0.1:8888/?name=xm&age=18', {
     method: 'GET'
})
.then(data => data.text())
.then(data => console.log(data))
```
#### 二、POST
```
fetch('http://127.0.0.1:8888/', {
     method: 'POST',
     headers: new Headers({
          'Content-type': 'application/x-www-form-urlencoded'
     }),
     body: new URLSearchParams([['name', 'xm'], ['age', 18]]).toString(),
     credentials: 'include'  //fetch默认是不带cookies的，加上该代码才会在请求头加上cookies
}) 
.then(data => data.text())
.then(data => console.log(data))
```
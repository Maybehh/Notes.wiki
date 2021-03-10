+ promise本质：解决回调地狱
```
function myPromise(fn) {
     if(typeof fn !== 'function') {
          throw Error(`Promise resolved ${fn} is not a function`)
     }
     
     var self = this;
     this.status = 'pending';
     this.data = null;
     this.resolvedArr = [];
     this.rejectedArr = [];

     function resolved(data) {  //异步的，因此会放最后
        setTimeout(function () {
           if(self.status == 'pending') {   //只有pending才可以变成resolved
              self.status = 'resolved';
              self.data = data;
              self.resolvedArr.forEach(fn => fn());
           }
        }, 0)
     }
     function rejected(err) {   //异步的，因此会放最后
        setTimeout(function () {
           if(self.status == 'pending') {   //只有pending才可以变成rejected
              self.status = 'rejected';
              self.data = err;
              self.rejectedArr.forEach(fn => fn());
           }
        }, 0)
     }
     
     fn(resolved, rejected);
}

myPromise.prototype.then = function (onResolved, onRejected) {
     var self = this;
//     if(this.status == 'resolved') {   //实现连续调用，因此必须返回一个promise对象
//            return new myPromise(function (resolved, rejected) {  //有new所以是执行后返回，执行完function(resolved, rejected)再return这个新的promise
//                                                                  //这里的参数(resolved, rejected)是这个return的新的promise的
//                  var res = onResolved(self.data);   //这里的执行是.then的promise的回调函数
//                  if(res instanceof myPromise) {  //最后得到一个promise对象
//                       res.then(resolved, rejected);  //这里的参数(resolved, rejected)是这个return的新的promise的
//                                                      //执行后改变了当前return的new myPromise的status，这样子才可以决定后续.then的回调函数
//                                                     //假设.then1(data => new Promise(function () {resolved(123)})).then2()，具体的执行情况就是：
//                                                     //.then2的状态取决于.then1的状态，而.then1的状态在这里取决于这个返回的new Promise的状态
//                                                     //这样子写res的返回结果（包括状态和值）其实就传递给了resolved，而resolved其实是这个return的promise////（.then1）的，因此.then1就得到它的结果状态和返回值，供给.then2做判断
//                  } else {
//                       resolved(res);
//                  }
//            })
//     }

//     if(this.status == 'rejected') {
//            return new myPromise(function (resolved, rejected) {
//                  var res = onRejectd(self.data);
//                  if(res instanceof myPromise) {
//                       res.then(resolved, rejected);
//                  } else {
//                       resolved(res);
//                  }
//           })
//     }

     if(this.status == 'pending') {
            return new myPromise(function (resolved, rejected) {
                  self.resolvedArr.push((function (onResolved) {  //存储函数到self.resolvedArr中，但因为每次.then时都是一个新的promise
                                                                    对象，会存储在这个.then的promise的resolvedArr中，因此每个promise的resolvedArr中只会有一个函数
                          return function () {
                               var res = onResolved(self.data);
                               if(res instanceof myPromise) {
                                  res.then(resolved, rejected);
                               } else {
                                  resolved(res);
                               }   
                          }
                  })(onResolved))

                  self.rejectedArr.push((function (onRejected) {  //存储函数到self.rejectedArr中，但因为每次.then时都是一个新的promise
                                                                    对象，会存储在这个.then的promise的rejectedArr中，因此每个promise的rejectedArr中只会有一个函数
                          return function () {
                               var res = onRejected(self.data);
                               if(res instanceof myPromise) {
                                  res.then(resolved, rejected);
                               } else {
                                  resolved(res);
                               }   
                          }
                  })(onRejected))
            })
     }
}

var mp = new myPromise1(function (resolved, rejected) {
     resolved(123);  //setTimeout时因为执行机制问题会放在最后，异步处理先处理后面的then，这时的状态 
                       是pending
})
mp.then1(data => new myPromise2(function (resolved, rejected) {resolved(456)}))
  .then2(data=>console.log(data))
```
+ promise的执行过程：
    - new myPromise1(fn)，执行函数fn
    - 碰到resolved(123)，执行，但因resolved(123)函数内部是setTimeout，因此等主线程执行完后再执行
    - 继续执行mp.then1，此时的状态是pending
    - 在then1中，myPromise1的resolvedArr和rejectedArr中加入了回调函数
        * 回调函数中onResolved和onRejected是传入then1的参数
        * self指向myPromise1
        * resolved, rejected是返回的then1Promise的
    - 返回then1Promise
    - 返回后，继续执行then2，then1Promise的resolvedArr和rejectedArr中加入了回调函数
        * 回调函数中onResolved和onRejected是传入then2的参数
        * self指向then1Promise
        * resolved, rejected是返回的then2Promise的
    - 返回then2Promise
    - 无主线程代码，执行myPromise1的函数的resolved(123)中的setTimeout，确定状态是resolved，myPromise1的resolvedArr执行回调函数
    - 返回结果，myPromise2，因此执行res.then(resolved, rejected)，此刻resolved, rejected是返回的then1Promise的
    - 即执行myPromise2.then(resolved, rejected)，myPromise2的resolved(456)同样等主线程执行完后再执行
    - 执行myPromise2.then()，myPromise2的resolvedArr和rejectedArr中加入了回调函数
        * 回调函数中onResolved和onRejected是传入myPromise2.then()的参数，这两个作为myPromise2.then()的参数的resolved, rejected是返回的then1Promise的
        * self指向myPromise2
        * 非回调函数resolved, rejected是返回的thenmyPromise2的
    - 返回thenmyPromise2
    - 无主线程代码，执行myPromise2的函数的resolved(456)中的setTimeout，确定状态是resolved，myPromise2的resolvedArr执行回调函数
    - 执行resolved回调函数，又这个resolved是属于then1Promise，此时then1Promise的状态以及数据就改变了，then1Promise的resolvedArr执行回调函数
    - 结果是执行resolved(undefined)，resolved是then2Promise的
    - then2Promise的状态以及数据改变，无回调函数，结束
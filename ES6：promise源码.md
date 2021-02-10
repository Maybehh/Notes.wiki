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
           if(self.status == 'pending') {
              self.status = 'resolved';
              self.data = data;
              self.resolvedArr.forEach(fn => fn());
           }
        }, 0)
     }
     function rejected(err) {   //异步的，因此会放最后
        setTimeout(function () {
           if(self.status == 'pending') {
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
     if(this.status == 'resolved') {   //实现连续调用，因此必须返回一个promise对象
            return new myPromise(function (resolved, rejected) {  //有new所以是执行后返回
                  var res = onResolved(self.data);
                  if(res instanceof myPromise) {  //最后得到一个promise对象
                       res.then(resolved, rejected);  //传的是当前promise的resolved等参数，self指向的是该promise，因此
                                                        执行后改变了当前return的new myPromise的status
                  } else {
                       resolved(res);
                  }
            })
     }

     if(this.status == 'rejected') {
            return new myPromise(function (resolved, rejected) {
                  var res = onRejectd(self.data);
                  if(res instanceof myPromise) {
                       res.then(resolved, rejected);
                  } else {
                       resolved(res);
                  }
            })
     }

     if(this.status == 'pending') {
            return new myPromise(function (resolved, rejected) {
                  self.resolvedArr.push((function (onResolved) {  //存储函数，因为是新的promise
                                                                    对象，因此不会在数组中累加
                          return function () {
                               var res = onResolved(self.data);
                               if(res instanceof myPromise) {
                                  res.then(resolved, rejected);
                               } else {
                                  resolved(res);
                               }   
                          }
                  })(onResolved))

                  self.rejectedArr.push((function (onRejected) {  //存储函数，因为是新的promise
                                                                    对象，因此不会在数组中累加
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

var mp = new myPromise(function (resolved, rejected) {
     rejected(123);  //setTimeout时因为执行机制问题会放在最后，异步处理先处理后面的then，这时的状态 
                       是pending
})
```
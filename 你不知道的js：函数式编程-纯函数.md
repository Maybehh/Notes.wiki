#### 纯函数定义：对于相同的输入，永远会得到相同的输出，而且没有任何可观察的副作用，也不依赖外部环境的状态
#### 纯函数是指不依赖、修改其作用域之外变量的函数
```
var arr = [{name: 'duyi'}];
function add(_arr) {
   var obj = {name: 'cst'};
   var newArr = [];
   for(var i = 0; i < _arr.length; i++) {
       newArr[i] = deepClone(_arr[i]);
   }
   newArr.push(obj);
   return newArr;
}

var newArr = add(arr);   //整个过程中不污染arr数组，即不会改变arr数组
newArr[0].name = 'haha';
newArr.push({name: 'haha'});
```
#### 纯函数是健壮的，改变执行次序不会对系统造成影响，因此纯函数的操作可以并行执行
#### 更好的管理状态，使得可预测性增强，降低代码管理的难度，但是前端基本上都是在和副作用打交道，所有函数都是纯函数这种愿望不可强求
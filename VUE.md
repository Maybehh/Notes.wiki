一、Object.defineProperty(obj, 'b', {
         value: 10,
         writable: false,
         enumerable: false,
         configurable: false,
         get() {  //读操作会自动执行get()，返回的都是10000
           return 10000
         }
         set() {  //写操作会自动执行set()，写入的都是20000
           return 20000
         }
    }

二、vue的两个核心
1、响应的数据绑定
(1)当数据发生改变时，自动更新视图
(2)利用Object,defineProperty中的getter/setter代理数据

2、视图组件
(1)ui界面映射组件树
(2)组件可重用，可维护

三、虚拟DOM
(1)提供一种方便的工具，使得开发效率得到保证
(2)保证最小化的DOM操作，使得执行效率得到保证


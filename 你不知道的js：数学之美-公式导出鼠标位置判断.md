```
function bindEvent () {
   oBox.onmouseenter = function (e) {
       get(e, 'in');
   }
   
   oBox.onmouseleave = function (e) {
       get(e, 'out');
   }
   
   function get(event, state) {
       var d = getDer(event);
       var dir = '';
       switch(d) {
          case 0: 
             dir = '-top';
             break;
          case 1: 
             dir = '-right';
             break;
          case 2: 
             dir = '-bottom';
             break;
          case 3: 
             dir = '-left';
             break;
        }
        console.log(state + dir);
   }

   function getDer(event) {
       //获取以物块中心为坐标原点的坐标系，右下是第一象限(x, y均为正)，对角线分位置以确定从哪一条边出入物块
       var d;
       var w = oBox.offsetWidth;
       var h = oBox.offsetHeight;
       var l = oBox.offsetLeft;
       var t = oBox.offsetTop;
       var x = (event.clientX - l - w / 2) * (w > h ? (h / w) : 1);   //缩放为正方形
       var y = (event.clientY - t - h / 2) * (h > w ? (w / h) : 1);   //缩放为正方形
       return d = (Math.round((Math.atan2(y, x) * (180 / Math.PI) + 180) / 90) + 3) % 4;

       //对正方形来说：
       //Math.atan2(y, x) * 180 / Math.PI;得到的结果是-180~180°，转换成0~360
       //象限中：top: -45~-135° right: 0~45, -45~0  bottom: 45~135  left: -180~-135 135~180
       //变成0~360： top: 45~135 right: 135~225 bottom: 225~315 left: 0~45 315~360
       //除以90后四舍五入：top: 1 right: 2 bottom: 3 left: 0 4
       //数值个数不一，同加3：top: 4 right: 5 bottom: 6 left: 3, 7
       //模4：top: 0 right: 1 bottom: 2 left: 3
       //top: 0 right: 1 bottom: 2 left: 3来表示
       //不是正方形就进行缩放使之成为正方形
   }
}
```
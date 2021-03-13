#### 一、我的第一个地图应用
##### 1、进入高德开放平台注册申请key，引入js
##### 2、`<div id='container'></div>`
##### 3、`new AMap.Map('container');`
##### 4、异步引用
```
  <script>
    window.init = function () {
        new AMap.Map('container');
    }
  </script>
  <script src='....&callback=init'></script>
```
##### 5、动态创建<script>插入

#### 二、地图的属性
##### 1、级别
```
  var map = new AMap.Map('container', {
      zoom: 14, //地图级别越高越具体（越大）
      center: [121, 30]  //初始化地图中心点
  });
```
##### 2、方法
**2.1** map.getZoom()  
**2.2** map.setZoom(12)  
**2.3** map.getCenter().toString()  
**2.4** map.setCenter([121, 22])  
**2.5** map.setZoomAndCenter(12, [121, 22])  
**2.6**  
map.getCity(function (info) {  
&emsp;console.log(info);  //info就是行政区信息对象  
}  
**2.7** map.setCity('北京市');  //写到哪都可以大兴区、xx街道  
**2.8**
```
map.getBounds() //地图在屏幕的显示范围对象（右上角和左下角的位置坐标）  
getBounds().northeast  
getBounds().southwest
```
**2.9**
```
var myBounds = new AMap.Bounds([116, 20], [117, 40]) //左下角和右上角，尽力拉伸，不是很精准
map.setBounds(myBounds)
```
**2.10** 设置限制范围（允许查看的地图范围）划过去时会重新被拉回到限制区域  
```
var bounds = map.getBounds();
map.setLimitBounds(bounds);  

var bounds = map.getBounds();
bounds.northeast.R = 118;  //设置比当前显示区域大一点的限制范围
map.setLimitBounds(bounds);
```
清除限制 map.clearLimitBounds();  
**2.11** 地图的平移（中心点）  
map.panBy(50, 100); //向左向上px  
map.panTo([116, 39]);  //移到指定坐标  
**2.12** 获取鼠标的经纬度 
``` 
map.on('click', function (e) {
   console.log(e.lnglat);  //lng 经度 lat 纬度  lnglat经度纬度对象
}
```
**2.13** 设置鼠标的样式  
map.setDefaultCursor('pointer');  

##### 3、事件
`map.on('moveend', function () {}) //地图移动结束时`  
`map.on('zoomend', function () {}) //地图级别发生改变时`

#### 三、地图搜索
##### 1、插件
###### **1.1**
```
AMap.plugin('AMap.Autocomplete', function () {  //加载完的回调函数
    searchText.oninput = function () {
       new AMap.Autocomplete().search(this.value, function (status, data) {
          console.log(data.tips[0].location);
          console.log(data.tips[0].name);
       });
    }
});
```
###### **1.2**  
```
<script src='...&plugin=AMap.Autocomplete'></script>
<script> 
     new AMap.Autocomplete().search(oInput.value, function (status, data) {
          console.log(data.tips[0].location);
          console.log(data.tips[0].name);
       });
</script>
```
###### **1.3**
```
  new AMap.Autocomplete({
     input: 'searchText'   //searchText是input框id
  })
```
##### 2、POI(Point of Interest)兴趣点
```
var map = new AMap.Map('container', {
      zoom: 14, //地图级别越高越具体（越大）
      center: [121, 30]  //初始化地图中心点
});

AMap.service(['AMap.PlaceSearch'], function () {  //注册服务
   new AMap.PlaceSearch({  //想要显示图片得在服务端
       city: '010',  //区域号码
       cityLimit: true, //是否强制限定在特定区域内搜索
       pageSize: 5,  //一页仅展示5个结果
       pageIndex: 2,  //显示第2页
       map: map, //展示在哪个地图里
       panel: 'setCenterNode'  //放在哪个元素下，为id
   }).search('电影院');
});
```
##### 3、结合
###### **3.1**
```
var searchNode = new AMap.Autocomplete({
    input: 'searchText'   //searchText是input框id
});

var placeSearch = new AMap.PlaceSearch({
    map: map 
});

AMap.event.addListener(searchNode, 'select', function (e) {  //被选择的元素的相关信息
     placeSearch.search(e.poi.name);
})
```
###### **3.2 周边查找**
```
AMap.service(['AMap.PlaceSearch'], function () {
   new AMap.PlaceSearch({  //想要显示图片得在服务端
       city: '010',  //区域号码
       type: '餐饮',   //搜索内容类型
       cityLimit: true, //是否强制限定在特定区域内搜索
       pageSize: 5,  //一页仅展示5个结果
       pageIndex: 2,  //显示第2页
       map: map, //展示在哪个地图里
       panel: 'setCenterNode'  //放在哪个元素下，为id
   }).searchNearBy('北京', [116, 39], 1000, function () {
            //'北京': 搜索结果的内容得包含北京或与北京相关
            //[116, 39]: 中心点
            //1000: 中心点方圆1000米内
   });
});
```
#### 四、添加标记
##### 1、多点标记
```
var marker = new AMap.Marker({
   icon: 'https://a.amap.com/jsapi_demos/statics/demo-center/icons/poi-marker-default.png', //标记的图标
   position: [116, 39], //标记的坐标
   offset: new AMap.Pixel(-50, -500)  //像素的偏差值 右下为正
});
marker.setMap(map);
```
##### 2、自定义标记
```
var mk1 = new AMap.Icon({
   size: new AMap.Size(500, 500),  //图标大小
   image: '...',
   imageSize: new AMap.Size(100, 100),   //最终在map里面显示的大小
   imageOffset: new AMap.Pixel(-50, -50)  //移动，区域大小位置是不变的，仅仅是图标在规定区域内的偏移，溢出的会被裁剪
});

var marker = new AMap.Marker({
   position: [116, 39],
   icon: mk1
});

marker.setMap(map);

map.add([marker1, marker2]);  //另一种添加方法
```
##### 3、清除标记
`marker.setMap(null);`
`map.remove([marker, marker2]);`
#### 五、缩放比例尺控件
##### 1、Scale
```
<script src='...&plugin=AMap.Scale'></script>
<script>
    map.addControl(new AMap.Scale())
</script>
```
##### 2、ToolBar
```
<script src='...&plugin=AMap.Scale, AMap.ToolBar'></script>
<script>
    map.addControl(new AMap.Scale());
    map.addControl(new AMap.ToolBar());
</script>
```
#### 六、地图类型转换
##### 1、2D和3D地图之间的转换
```
var map = new AMap.Map('container', {
    viewMode: '3D',   //默认是2D
    pitch: 90,  //改变看的角度
    buildingAnimation: true  //建筑会有动画效果
});
```
##### 2、
```
<script src='...&plugin=AMap.ControlBar'></script>
map.addControl(new AMap.ControlBar({
    showZoomBar: true,   //级别的调整按钮
    showControlButton: false,  //只剩一个指南针，取消可以倾斜旋转角度的按钮
    position: { //控制按钮的位置
       right: '50px',
       top: '30px'
    }
});
```
#### 七、路线指定
##### 1、驾车路线
```
<script src='...&plugin=AMap.Driving'></script>
<script>
new AMap.Driving({
    map: map,
    panel: 'panel'  //id
}).search([
    {keyword: '北京南站', city: '北京'},  //起点
    {keyword: '北京西站', city: '北京'}   //终点
], function(status, data) {
     
});
</script>
```
##### 2、驾车路线坐标
```
new AMap.Driving({
    map: map,
    panel: 'panel'  //id
}).search(new AMap.LngLat(116, 39),  //起点
          new AMap.LngLat(116, 40),  //终点
   function(status, data) {
   
});

//点击得出路线效果
map.on('click', function (e) {
   num++;
   if(num % 2 == 1) {
       arr = [e.lnglat.R, e.lnglat.P];
   } else {
       new AMap.Driving({
           map: map,
           panel: 'panel'  //id
       }).search(new AMap.LngLat(arr[0], arr[1]),  //起点
                 new AMap.LngLat(e.lnglat.R, e.lnglat.P),  //终点
                 function(status, data) {
   
                 });
   }
});
```
##### 3、步行路线
```
<script src='...&plugin=AMap.Walking'></script>
<script>
new AMap.Walking({
    map: map,
    panel: 'panel'  //id
}).search([
    {keyword: '北京南站', city: '北京'},  //起点
    {keyword: '北京西站', city: '北京'}   //终点
], function(status, data) {
     
});
</script>
```
坐标格式同驾车，两个点的格式为`[], []`  
多个点的格式：`[[], [], []]`  
（可new AMap.Pixel()也可[]）  
多个点的格式：
```
.search([[x1, y1], [x2, y2], [x3, y3]], function(status, data) {
     
});
```
##### 4、货车路线
```
new AMap.TruckDriving({
    map: map,
    panel: 'panel',
    city: 'beijing',  //城市，必需
    size: 1  //大小，必需
  }).search([{lnglat: [116, 39]},
             {lnglat: [116, 40]},
             {lnglat: [117, 40]}],
  function (status, data) {
      cosole.log(data);
  }
);

new AMap.TruckDriving({
    map: map,
    panel: 'panel',
    city: 'beijing',  //城市，必需
    size: 1  //大小，必需
  }).search([{keyword: '北京南站'},
             {keyword: '北京西站'},
             {keyword: '天宫院'}],
  function (status, data) {
      cosole.log(data);
  }
);
```
##### 5、骑行路线
```
<script src='...&plugin=AMap.Riding'></script>
<script>
new AMap.Riding({
    map: map,
    panel: 'panel'  //id
}).search([ //不能有中间路径
    {keyword: '北京南站', city: '北京'},  //起点
    {keyword: '北京西站', city: '北京'}   //终点
], function(status, data) {
     
});

坐标同驾车
```
##### 6、公交路线
```
<script src='...&plugin=AMap.Transfer'></script>
<script>
new AMap.Transfer({
    map: map,
    panel: 'panel'  //id
}).search([ //不能有中间路径
    {keyword: '北京南站', city: '北京'},  //起点
    {keyword: '北京西站', city: '北京'}   //终点
], function(status, data) {
     
});

new AMap.Transfer({
    map: map,
    panel: 'panel',  //id
    city: '北京'  //必须
}).search([116, 39], [116, 50], function(status, data) {
     //注意坐标位置是否在指定城市内
});
```
##### 7、总结
可以有中间路径的格式`[{lnglat: []}, {lnglat: []}, {lnglat: []}]或[[], [], []]`  
不可以的：`[], []或new AMap.Pixel(), new AMap.Pixel()`
#### 八、控件
##### 1、MapType
```
<script src='...&plugin=AMap.MapType'></script>
map.addControl(new AMap.MapType({
   defaultType: 0, //默认    1是卫星  没有其他的了
   showRoad: true  //显示路况
}));
```
##### 2、OverView 鹰眼
```
<script src='...&plugin=AMap.OverView'></script>
map.addControl(new AMap.OverView({
     visible: false  //隐藏
}));
```
##### 3、Scale
```
<script src='...&plugin=AMap.Scale'></script>
map.addControl(new AMap.Scale());
```
##### 4、ToolBar
```
<script src='...&plugin=AMap.ToolBar'></script>
map.addControl(new AMap.ToolBar());
```
##### 5、控件添加删除
```
var ov = new AMap.OverView({
     visible: true
});
ov.hide();
ov.show();
```
#### 九、地图内部状态改变时触发事件
##### 1、complete
```
map.on('complete', function () {
    var text = new AMap.Text({
       text: '地图加载完成',
       position: [116, 39]
    });
    text.setMap(map);
});
```
##### 2、zoomstart、zoomend 地图等级改变触发事件
```
map.on('zoomstart', function () {});
```
##### 3、mapmove、movestart、moveend 地图中心点移动触发事件
```
map.on('mapmove', function () {});  地图中心点移动中
map.on('movestart', function () {});
map.on('moveend', function () {});
```
##### 4、resize 地图页面大小改变事件
```
var map = new AMap.Map('container', {
    zoom: 16,
    center: ...,
    resizeEnable: true  //默认是false
});
map.on('resize', function () {});
```
#### 十、覆盖物状态改变事件
##### 1、mouseover、mouseout、mousemove（marker或text）
```
var text = new AMap.Text({
       text: '覆盖物事件',
       position: [116, 39]
});
text.setMap(map);

text.on('mouseover', function () {});
```
##### 2、hide、show 矢量图形的显示和隐藏
```
var circle = new AMap.Circle({
       radius: 1000,
       center: [116, 39]
});
circle.setMap(map);

var rectangle = new AMap.Rectangle({
       bounds: new AMap.Bounds(new AMap.LngLat(116, 39), new AMap.LngLat(117, 40))
});
rectangle.setMap(map);

circle.hide();
circle.show();
```
##### 3、ContextMenu
```
map.zoomIn(); 放大
map.zoomOut(); 缩小
var contextmenu = new AMap.ContextMenu();
contextmenu.addItem('放大一级', function () {
    map.zoomIn();
}, 0);  //0表示放在contextmenu item的第一项
contextmenu.addItem('缩小一级', function () {
    map.zoomOut();
}, 1);

map.on('rightclick', function (e) {
    contextmenu.open(map, e.lnglat);
    contextmenu.close();
});
```
#### 十一、其他事件
##### 1、dom事件
```
var lis1 = AMap.event.addDomListener(btn1, 'click', function () {});
AMap.event.removeListener(lis1);
```
##### 2、自定义事件
```
var _onClick = function () {
   map.emit('count', {count: count += 1});
};
AMap.event.addListener(map, 'click', _onClick);

var count = 0;
map.on('count', _onCount);

var _onCount = function () {};
```
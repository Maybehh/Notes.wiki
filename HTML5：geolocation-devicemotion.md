#### 一、geolocation
+ window.navigator.geolocation
    - getCurrentPosition()  // 获取当前的位置信息
    - watchPosition() // 监视位置变化，和1参数一样
    - clearWatch() // 清除位置监视
1. getCurrentPosition(s, e, p) //获取的是网络所在地而不是自己的位置
+ success回调  (必须)
+ error回调
+ options参数
+ 需要翻墙（chrome中）// 特别注意，需要在连上vpn的时候才能获取到
```
var success = function (pos) {
    console.log(pos);
};

// 只传一个参数
window.navigator.geolocation.getCurrentPosition(success);
```
+ option参数：
    - enableHighAccuracy 是否需要高精度位置默认false
    - timeout 单位ms 请求超时时间 默认infinity
    - maximumAge 单位ms，位置信息过期时间 设置为0就无条件获取新的地理位置信息 默认0
     ```
     var options = {
        enableHighAccuracy: true,
        timeout: 1000
     }
     window.navigator.geolocation.getCurrentPosition(success, options);
     ```
2. Geoposition对象
```
latitude 纬度
longitude 经度
altitude 海拔
accuracy 定位精准度，单位m
altitudeAccuracy 海拔精准度，单位m
heading 方向
speed 速度
```
3. PositionError对象
```
用户拒绝 code = 1
获取不到 code = 2
连接超时 code = 3
```
4. watchPosition  //不停地取用户的地理位置信息，不停地更新用户的位置信息
```
var id = geolocation.watchPosition() 用于注册监听器，在设备的地理位置发生改变的时候自动被调用。参数与 getCurrentPosition 相同
clearWatch(id) 使用 clearWatch 清除监听
```
#### 二、devicemotion监听加速度变化  //摇一摇
```
window.addEventListener('devicemotion', function(event){
       console.log(event);
});
```
+ 1.accelerationIncludingGravity （包括重心引力，z轴方向加了9.8，在x, y方向上的值两者相同）重力加速度
+ 2.acceleration 重力加速度（需要陀螺仪支持）
+ 3.rotationRate(alpha, beta, gamma)旋转速率
+ 4.interval // 获取的时间间隔
+ 均为只读属性
#### 三、deviceorientation监听设备在方向上的变化  //指南针
```
window.addEventListener(deviceorientation, function(event){
       console.log(event);
});
1.alpha 表示设备沿z轴上的旋转角度，范围为0~360。
2.beta 表示设备在x轴上的旋转角度，范围为-180~180。它描述的是设备由前向后旋转的情况。
3.gamma 表示设备在y轴上的旋转角度，范围为-90~90。它描述的是设备由左向右旋转的情况。
4、webkitCompassHeading：与正北方向的角度差值。正北为0度，正东为90度，正南为180度，正西为270度。因为0度是正北，所以叫指北针。
5、webkitCompassAccuracy：指北针的精确度，表示偏差为正负多少度。一般是10。
```
#### 四、草料二维码生成器
+ 将localhost位置设置为自己电脑的ip后，手机和电脑连同一个网络后手机搜索即可访问（也可将地址去草料后手机扫码）
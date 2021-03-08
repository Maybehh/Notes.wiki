#### 一、audio元素和video元素
+ 1、safari不认识ogg
    - wav、mp3所有浏览器全部认识
+ 2、可以new Audio()等同于 直接写<audio>标签
```
<audio id="audio" src="./成都.mp3"></audio>
<video id="video" src="./成都.mp4"></video>
```
#### 二、一些属性
+ 1、autoplay 自动播放
    - 谷歌对video、audio不会自动播放
    - <audio src="成都.mp3" autoplay></audio>
+ 2、controls 设置控件
`<audio src="成都.mp3" autoplay controls></audio>`
+ 3、preload(none/metadata/auto) 预加载
    - node 不需要加载数据
    - metadata 元数据 诸如时长、比特率、帧大小这样的原数据而不是媒体内容需要加载的（帧的内容是没有加载的）
    - auto 浏览器应当加载它认为适量的媒体内容
    - `<audio src="成都.mp3" autoplay controls preload="auto"></audio>`
+ 4、loop 是否循环播放音/视频
`<audio src="成都.mp3" autoplay controls loop preload="auto"></audio>`
+ 5、poster (video 独有，只有在视频刚加载未播放的时候才会出现，视频播放后不管怎么调都不会出现)
    - 当视频不可用时，使用一张图片替代，否则是空白（而且该属性设置的图片作为视频开始前的封面，不管视频是否有效，都是作为封面）
    - `<video src="成都.mp4" poster="封面.jpg" controls></video>`
+ 6、width、height单独设置一个会成比例缩放，都设置会根据设定决定video的大小，但视频的比例不会变，会根据实际增加空白等，视频始终处于中间位置
    - audio无效，在style标签里写就有效，宽度会变，高度不会变，但会增加空白
+ 7、muted: 规定视频的音频输出应该被静音
    - 谷歌audio不会有声音
    - 谷歌video加了该属性后autoplay有效了但没有声音
    - js设置后不会出现在html标签里，但会生效
+ 8、ended: 返回视频是否播放结束
#### 三、多类型资源
```
<audio id="music">  （这两种格式均可以，写前面的优先）
     <source src="成都.mp3" type="audio/mpeg">
     <source src="成都.ogg" type='audio/ogg"'>
</audio>
```
#### 四、脚本化
```
var audio = document.getElementById('audio');

var audio = new Audio('./laojie.mp3');  //video没有new这种方法

var audio = new Audio();
audio.src = './laojie.mp3';  //记住是异步加载的

var audio = document.createElement('video');
```
#### 五、设置属性
```
controls/loop/preload/autoplay属性
audio.controls = true;
audio.loop = true;
audio.preload = 'auto';
audio.autoplay = true;

currentSrc 资源链接，媒体数据的url地址  //没有audio.onload，因此得用window.onload
注意：window.onload
```
#### 六、方法
+ 1、play() 方法（谷歌不允许带声的视频自动播放，因此直接写play()无效，但是加了事件使用play()就不是自动播放了，就会生效）谷歌audio同video，要与文档交互才能播放
+ 2、pause() 方法
+ 3、load()方法  重新加载视频/音频元素(页面不刷新），用于在更改来源或其他设置后对音频/视频元素进行更新（重播功能，重新从该资源第一帧开始播放）
    - src属性更改也会重新加载
#### 七、音量 volume属性 
表示播放音量，介于0(静音)~1(最大音量)之间，默认1。将muted属性设置为true则会进入静音模式，设置为false则会恢复之前指定的音量继续播放。超过范围会报错[0, 1]
#### 八、播放速率 playbackRate
+ 用于指定媒体播放的速度。该属性值为1.0表示正常速度，大于1则表示”快进”，0~1之间表示”慢放"，负值表示回放。（在快进和慢速到一定值后会认为不符合人类的听感，会自动静音）
+ 现在负值一般是不会回放的，即进度条只会慢点到下一秒而不是回退
+ 每个浏览器实现的会有差别，具体看浏览器实现
#### 九、currentTime/duration属性
+ currentTime 设置或返回音频/视频播放的当前位置
+ duration 返回当前音频/视频的时长(window.onload)  
+ 单位均是秒
#### 十、played/buffered/seekable
+ played属性返回已经播放(看过)的时间段，buffered属性返回当前已经缓冲的时间段，seekable属性则返回用户可以跳转的时间段。这三个属性都是TimeRanges对象，每个对象都有一个length属性以及start()和end()方法，length属性表示当前的一个时间段，start()与end()分别返回当前时间段的起始时间点和结束时间点(单位是秒，起始参数是0)
即.start(0)表示第0段时间段开始的时间
+ 根据已缓冲内容的所占百分比设置进度条
#### 十一、paused/seeking/ended
这三个属性用来查询媒体播放状态，paused为true表示播放器暂停。seeking为true表示播放器正在调到一个新的播放点，如果播放器播放完媒体并且停下来（不能循环播放），则ended属性为true
```
根据paused做同一键切换播放状态
or.onclick = function () {
   if(audio.paused) {
        audio.play();
   }else {
        audio.pause();
   }
}

seeking有事件
audio.onseeking = function () {}
```
#### 十二、canPlayType()方法
```
var a = new Audio();
if(a.canPlayType("audio/mp3")) {   //如果MP3格式的audio能播放
    a.src = "./成都.mp3";
    a.play();
}else{}
```
#### 十三、事件
+ play 一播放就触发
+ pause 暂停触发
+ loadedmetadata 浏览器获取完媒体的元数据触发（较loadeddata先触发）
+ loadeddata 浏览器已经加载完当前帧数据，准备播放时触发，注意兼容IE8
+ ended 播放结束后触发（不再播放，即不能循环播放）
```
audio.onplay = function () {
   console.log(88);
}

audio.onended = function () {
   console.log(88);
}
```
#### 十四、readyState属性音频的当前就绪状态
+ 表示音频元素的就绪状态：
    - 0 = HAVE_NOTHING 没有关于音频是否就绪的信息
    - 1 = HAVE_METADATA 关于音频就绪的元数据
    - 2 = HAVE_CURRENT_DATA 关于当前播放位置的数据是可用的，但没有足够的数据来播放下一帧/毫秒
    - 3 = HAVE_FUTURE_DATA 当前及至少下一帧的数据是可用的
    - 4 = HAVA_ENOUGH_DATA 可用数据足以开始播放
#### 十五、networkState 属性返回音频的当前网络状态
+ 表示音频元素的当前网络状态：
    - 0 = NETWORK_EMPTY 音频尚未初始化
    - 1 = NETWORK_IDLE 音频是活动的且已获取资源，但并未使用网络
    - 2 = NETWORK_LOADING 浏览器正在下载数据
    - 3 = NETWORK_NO_SOURSE 未找到音频来源 （在一开始的情况下，不会立即找到资源）
#### 十六、error 事件在音频/视频(audio/video)加载发生错误时触发
+ MediaError对象的code属性返回一个数字值，它表示音频/视频的错误状态：
    - 1 = MEDIA_ERR_ABORTED 取回过程被用户中止
    - 2 = MEDIA_ERR_NETWORK 当下载时发生错误
    - 3 = MEDIA_ERR_DECODE 当解码时发生错误
    - 4 = MEDIA_ERR_SRC_NOT_SUPPORTED 不支持音频/视频
#### 十七、duration
```
<video id='myVideo'></video>
var myVideo = document.get....Id('myVideo');
myVideo.duration  获取视频长度 秒
/60得分 %60得秒
```
#### 十八、currentSrc 返回src资源地址 加载完后能播放的才会有值，不能赋值只能取值
#### 十九、timeupdate 可以监听视频目前的播放状态，当目前的播放位置已更改时触发
`.addEventListener('timeupdate', function(){} ); 可以做播放时间`
#### 二十、
+ 1、seeked 当用户对视频的进度条并且已经完成操作时会触发的事件(较seeking触发频率更低）
`.onseeked/.add = function () {}`
+ 2、seeking 当用户对视频的进度条开始操作时会触发的事件
`.onseeking/.add = function () {}`
+ 3、audio两者触发频率一样
#### 二十一、volumechange 声音发生改变触发，必须用on
#### 二十二、requestFullscreen() 全屏
实验性属性要加前缀，用在事件里，不能直接写
+ videoNode.webkitRequestFullscreen()
+ videoNode.mozRequestFullScreen()
+ 使用audio对象则全屏无效
#### 二十三、canplay() 视频已经加载好 具备开始播放条件的触发事件
#### 二十四、谷歌现在支持把视频第一帧作为加载后的封面而不是空白了
+ video相当于行内块级元素，默认是基线对齐，因此设置完后video元素的底边会和文本行的基线对齐，因此会多出一点空白在video元素下方
+ 想要去除可用font-size: 0;在父级元素设置
+ 在video元素设置vertical-align: bottom
#### 二十五、框架video.js
+ 1、data-setup = '{}' 会使控件发生改变，变成作者给我们写的 和原始不一样
+ 2、class='video-js vjs-big-play-centered' 把播放按钮设置在中间的类
+ 3、videojs('my-video').ready(functiion () {}) 同样不支持autoplay和直接写play()  ready已经可以播放了，类似于canplay
+ 4、myVideo.currentTime() 获取当前时间
    - muVideo.currentTime(100) 设置当前时间
+ 5、myVideo.duration()
+ 6、myVideo.buffered() 已下载多少
+ 7、videojs('my-video').play() 也可以这样子执行方法 my-video是id
+ 8、myVideo.volume(0.5) 获取和设置
+ 9、myVideo.width(860)/height() 获取和设置
+ 10、myVideo.on('ended', function() {})  //事件监听
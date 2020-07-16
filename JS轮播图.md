position: absolute会把提到一个更高的层次，所以绝对定位后的图片会遮盖未绝对定位的按钮
<div class = "wrapper">
     <ul class = "sliderPage">
          <li>
             <img src = "1.jpg"/>
          </li>
          <li>
             <img src = "2.jpg"/>
          </li>
          <li>
             <img src = "3.jpg"/>
          </li>
          <li>
             <img src = "4.jpg"/>
          </li>
          <li>
             <img src = "1.jpg"/>
          </li>
     </ul>
     <div class = "btn leftBtn">&lt;</div>
     <div class = "btn rightBtn">&gt;</div>
     <div class = "sliderIndex">
         <span class = "active"></span>
         <span></span>
         <span></span>
         <span></span>
     </div>
</div>

<script src = "move.js"></script>   //move.js中有getStyle()和startMove(obj, target, callback)
<script>
   var timer = null;
   var sliderPage = document.getElementsByClassName("sliderPage")[0];
   var moveWidth = sliderPage.children[0].offsetWidth;   //获取图片大小
   var num = sliderPage.children.length - 1;  //实际轮播的有几张
   var leftBtn = document.getElementsByClassName("leftBtn")[0];
   var rightBtn = document.getElementsByClassName("rightBtn")[0];
   var oSpanArray = document.getElementsByClassName("sliderIndex")[0].getElementsByTagName("span");  //精准获取作为索引圆点的span
   var lock = true;
   var index = 0;
  
   leftBtn.onclick = function () {
       autoMove("right->left");
   }
   rightBtn.onclick = function () {
       autoMove("left->right");
   }
   
   for(var i = 0; i < oSpanArray.length; i++) {
       (function (myIndex) {
           oSpanArray[i].onclick = function () {
                lock = false;
                clearTimeout(timer);
                index = myIndex;
                startMove(sliderPage, {left: - index * moveWidth}, function () {
                    lock = true;
                    timer = setTimeout(autoMove, 1500);
                });
           }
       })(i);
    }
    
    function autoMove(direction) {
       if(lock) {
           lock = false;    //设置锁，防止在运动过程中点击出现混乱，位置不在图片边界，下次轮播就会判断不了最后一页和第一页的转化
           clearTimeout(timer);
           if(!direction || direction == "left—>right") {
                index++;
                startMove(sliderPage, {left: sliderPage.offsetLeft - moveWidth}, function () {
                     if(sliderPage.offsetLeft == - num * moveWidth) {   //移完后在第5张，即要显示的是第1张
                         index = 0;
                         sliderPage.style.left = "0px";
                     }
                     lock = true;
                     timer = setTimeout(autoMove, 1500);       //第一张显示的1.5s后再调用
                     changeIndex(index);
                });
           } else if(direction == "right->left") {
                if(sliderPage.offsetLeft == 0) {
                     sliderPage.style.left = - num * moveWidth + "px";
                     index = num + 1;
                }
                index--;
                startMove(sliderPage, {left: sliderPage.offsetLeft + moveWidth}, function () {
                     lock = true;
                     timer = setTimeout(autoMove, 1500);
                     changeIndex(index);
                }
           }
      }
   }
   
   function changeIndex(_index) {
       for(var i = 0; i < oSpanArray.length; i++) {
            oSpanArray[i].className = "";
       }
       oSpanArray[index].className = "active";
   }
   
   timer = setTimeout(autoMove, 1500);
</script>
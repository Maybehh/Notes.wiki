一、返回当前元素相对于文档的距离
function getElementPosition(ele) {
   if(ele.offsetParent.nodeName == 'BODY') {
      return {
         l: ele.offsetLeft,
         t: ele.offsetTop
      }
   }else {
      return {
         l: ele.offsetLeft + getElementPosition(ele.offsetParent);
         t: ele.offsetTop + getElementPosition(ele.offsetParent);
      }
   }
}
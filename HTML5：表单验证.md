### 一、常用特性
#### 1、autocomplete 
会自动填充之前填写过的内容  
  
谷歌中去除自动填充的黄色背景：
```
input:-webkit-autofill {
    -webkit-box-shadow: 0 0 0 1000px #2390cc inset;
}
```
#### 2、datalist和list
```
<input type="text" list="tips">
<datalist id="tips">
   <option value="curry"></option>
   <option value="leonard"></option>
   <option value="harden"></option>
</datalist>
```
#### 3、novalidate formnovalidate
```
<form action="" method="post" enctype="multipart/form-data" novalidate>    //当有<input type="file">时得设置enctype="multipart/form-data  novalidate设置在form上在提交时取消验证
    <input type="file">
    <input type="text" pattern="^\d{5}[imooc]$">  //正则验证
    <input type="submit" formnovalidate="">  //formnovalidate设置在input type="submit"上在提交时取消验证
</form>
```
### 二、约束验证API
#### 1、willValidate
#### 2、validity //当前表单元素的属性验证状态
```
var textinput = document.get....Id('textinput')
console.log(textinput.validity);

//改变谷歌input type="search" 的x号
input[type="search"]::-webkit-search-cancel-button {
    -webkit-appearance: none;  //取消x号，功能还在
    height: 15px;   //在x号位置设置样式
    width: 15px;
    background-color: red;
}

//<input type="number" value="0.02" id="numbers" step="0.01">不写step默认是整数，value写小数时按加减会整数部分加step显示；写了step小数就可以加减小数（step是小数才可以 不然同默认）
//取消上下箭头
input[type="number"]::-webkit-inner-spin-button,
input[type="number"]::-webkit-outer-spin-button, {
    -webkit-appearance: none;
    margin: 0;
}

//当设置了required input没有值的时候validity.valueMissing为true
```
#### 3、validationMessage
#### 4、checkValidity() 如果元素没有满足它的所有约束，返回false，其他情况返回true
#### 5、setCustomValidity()
```
var obj = document.get...Id('obj');
if(obj.validity.valueMissing) {
   obj.setCustomValidity('不能为空');
}
```
### 三、验证美化
#### 1、:required和:optional
```
input:required {}
input:optional {}
input:required + label::after {content: '(必填)'}
input:required:focus {}
```
#### 2、:in-range和:out-of-range
#### 3、:valid和:invalid
```
input {
   text-indent: 36px;  //对placeholder有效
   transition: all .3s;
}
input:focus, input:hover {
   text-indent: 2px;
}
input:focus + span.title, input:hover + span.title {
   transform: translateX(-120%);
}
input:valid ~ label::after{content: '你输入的邮箱正确'}
input:invalid ~ label::after{content: '你输入的邮箱错误'}
input:valid {border: 1px solid green}
input:invalid {border: 1px solid red}
```
#### 4、:read-only和:read-write
#### 5、oninput、oninvalid、onchange
```
<input oninput="this.setCustomValidity('')" oninvalid="this.setCustomValidity('请输入正确手机号码')">
```
#### 6、默认提示气泡修改
```
function replaceInvalidityUi(form) {
    //阻止默认
    form.addEventListener('invalid', function (event) {
        event.preventDefault();
    }, true)
    //阻止默认
    form.addEventListener('submit', function (event) {
        if(!this.checkValidity()) {
            event.preventDefault();
        }
    }, true)

    var submitBtn = document.getElementById('thesubmit');
    submitBtn.addEventListener('click', function (event) {
        var inValidityField = form.querySelectorAll(":invalid"),
            errorMessage = form.querySelectorAll('.error-message'),
            parent;
        
        for(var i = 0; i < errorMessage.length; i++) {
            errorMessage[i].parentNode.removeChild(errorMessage[i]);
        }
        for(var i = 0; i < inValidityField.length; i++) {
            parent = inValidityField[i].parentNode;
            parent.insertAdjacentHTML('beforeend', '<div class="error-message">' + inValidityField[i].validationMessage + '</div>';
        }
   
        if(inValidityField.length > 0) {
            inValidityField[[0].focus();
        }
    }
}

var form = document.getElementById('forms'):
replaceInvalidityUi(form);
```
### 一、
```
$width: 300px;
$color: #fff;

.div1 {
    width: $width;
    height: $width;
    background-color: $color;

    .div-inner {
        width: $width;
        height: $width;
        background-color: $color;
        .div-inner-inner {
            border: {
                left: 1px;
                top: 3px;
            }
            background: {
                color: $color;
                image: url('jj.jpg');
            };
        }
        a {
            color: red;
        }
    }
}
结果是
.div1 {
  width: 300px;
  height: 300px;
  background-color: #fff;
}

.div1 .div-inner {
  width: 300px;
  height: 300px;
  background-color: #fff;
}

.div1 .div-inner .div-inner-inner {
  border-left: 1px;
  border-top: 3px;
  background-color: #fff;
  background-image: url("jj.jpg");
}

.div1 .div-inner a {
  color: red;
}
```
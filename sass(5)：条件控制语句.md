### 一、@if
+ @if在选择器内
```
$type: 'tony';

p {
    @if $type == 'bufy' {
        color: red;
    } @else if $type == 'tim' {
        color: blue
    } @else {
        color: gainsboro
    }
}
结果是
p {
  color: gainsboro;
}
```
+ @if在选择器外
```
$type: 'tony';

@if $type == 'bufy' {
    .div {
        color: red;
    }
} @else if $type == 'tim' {
    .div {
        color: blue
    }
} @else {
    .div {
        color: gainsboro
    }
}
结果是
.div {
  color: gainsboro;
}
```
### 二、@for
+ through
```
@for $i from 1 through 3 {
    .item#{$i} {
        width: 1px * $i;
    }
}
结果是
.item1 {
  width: 1px;
}

.item2 {
  width: 2px;
}

.item3 {
  width: 3px;
}
```
+ to
```
@for $i from 1 to 3 {
    .item#{$i} {
        width: 1px * $i;
    }
}
结果是
.item1 {
  width: 1px;
}

.item2 {
  width: 2px;
}
```
+ 数组
```
$list: (1, 2, 3);
@for $i from 1 through length($list) {
    .item#{$i} {
        width: 1px * $i;
    }
}
结果是
.item1 {
  width: 1px;
}

.item2 {
  width: 2px;
}

.item3 {
  width: 3px;
}
```
### 三、@while
```
$i: 6;

@while $i > 0 {
    .item#{$i} {
        width: 1px * $i;
    }
    $i: $i - 2;
}
结果是
.item6 {
  width: 6px;
}

.item4 {
  width: 4px;
}

.item2 {
  width: 2px;
}
```
### 四、@each
```
$map: (top: 1px, left: 2px, bottom: 3px, right: 4px);

.div {
    @each $key, $value in $map {
        #{$key}: $value
    }
}
结果是
.div {
  top: 1px;
  left: 2px;
  bottom: 3px;
  right: 4px;
}
```
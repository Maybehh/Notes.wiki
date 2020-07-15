三种标准模式的写法：
1、<!DOCTYPE html>
2、<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
3、<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml-strict.dtd">
document.compatMode可以查看是怪异模式还是标准模式（CSS1Compat是标准，BackCompat是怪异等）
除了这三条都会被当成怪异模式解析（根据具体浏览器解析，也可能不会怪异）

怪异模式下：盒模型的width判定不同、span可以设置宽高、margin居中可能无效等
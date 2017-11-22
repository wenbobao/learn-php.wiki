# 第一个php程序

```
<?php

phpinfo(); // 函数

?>
```

# 变量

变量要以$开始

$x = 5;

# echo

echo 是在PHP里面最常用的一个输出、显示功能的命令。

```
<?php

$iphone = 6088;

echo $iphone;

?>
```

# 注释

```
<?php

//   表示单行注释

/*
   声明一个爱情变量
   $love 是指爱情
   爱情是一个变量，因为人的爱总是在发生变化
   所以，爱情变量的值为250
*/
$love = 250;

?>
```

# 数据类型

## 整型

```
<?php

// 10进制声明：
$zhengshu = 1000;
echo $zhengshu;

// 8进制声明：以0开始，后面跟0-7的整数
$bajingzhi =  033145;
echo $bajingzhi;

// 16进制声明：以0x开始
$shiliu =  0x6ff;
echo $shiliu;
?>
```

## 布尔类型

```
<?php
//声明一个变量（拼音）为布尔
$buer = true;
//导明一个变量(英文)
$bool = false;
?>
```

## 字符串

## 浮点型

```
<?php
//声明变量fudian的值为12121.3132
$fudian = 12121.3132;
echo $fudian;
//声明变量$fl 的值为0.8873
$fl = 0.8873;
var_dump($fl);
?>
```

`var_dump()` 是一个函数。向括号()中间插入变量。这个函数，会打印出来数据类型


## NULL 类型

以下3种情况会产生null类型：

* 通过变量赋值明确指定为变量的值为NULL
* 一个变量没有给任何值
* 使用函数unset()将变量销毁掉

```
<?php
//声明变量为null
$n = null;
var_dump($n);

//var_dump显示输出变量$meiyou，看看结果是什么？
var_dump($meiyou);

//声明一个变量$iphone的值为字符串的手机
$iphone = '手机';
//unset销毁掉一个变量
unset($iphone);
var_dump($iphone);
?>
```

`empty()`可以向括号中间传入一个变量。这个变量的值如果为false或者为null的话，返回true。

```
<?php

 $apple = null;
 if(empty($apple)){
     echo '执行了真区间，凤姐，我爱你';
 }else{
    echo '执行了假区间，你想凤姐了';
 }
?>
```

`isset()`可以向括号中间传入一个或者多个变量，变量与变量间用逗号分开。只要有一个变量为null，则返回false。否则，则返回true。

```
<?php
$one = 10;
$two = false;
$three = 0;
$four = null;

$result = isset($one , $two , $three , $four);
//执行看看结果，是不是
var_dump($result);

?>
```
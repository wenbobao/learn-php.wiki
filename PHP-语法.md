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
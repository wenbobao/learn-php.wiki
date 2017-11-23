# 常量
常量是单个值的标识符（名称）。在脚本中无法改变该值。
常量在代码中的定义、书写方式：

**define(常量名，常量值, [规定常量名是否对大小写不敏感,默认是false])**

注意：
1. 常量值只能为上一章中我们讲到的标量。
2. 常量名可以小写，但是通常大写
3. 常量名可以不加引号，但是通常加上引号。
4. 在字符串中调用常量的时候，必须在引号外面
5. 常量名建议只用字母和下划线

```
<?php

define('MY_NAME','PHP学院');

echo MY_NAME;
//下面是错误的调用方式
echo '我的名字是MY_NAME';
//正确的调用方式该这么写
echo '我的名字是' . MY_NAME;
?>
```


# 变量

变量要以$开始

$x = 5;

# 变量作用域
PHP有三种不同的变量作用域：
* local (局部)
* global (全局)
* static (静态)
<hr> 

## Local 和Global 作用域

* 函数之外声明的变量拥有Global作用域，只能在函数以外进行访问。
* 函数内部声明的变量拥有Local作用域，只能在函数内部进行访问。

```
<?php
            echo 'hello world!<br />';

            $color="red";
            echo "My car is " . $color . "<br />";

            function myTest() {
                $y = 10;
                echo "<p>测试函数内部的变量:</p>";
                echo "变量color是: $color";
                echo "<br>";
                echo "变量y是: $y";
            }

            myTest();

            echo "<p>测试函数之外的变量：</p>";
            echo "变量color是: $color";
            echo "<br>";
            echo "变量 y 是：$y";
        ?>
```

结果:

![](http://owik45kut.bkt.clouddn.com/php_var_01.png)

## PHP Global 关键词

global 关键词用于访问函数内的全局变量

```
<?php
$x=5;
$y=10;

function myTest() {
  global $x,$y;
  $y=$x+$y;
}

myTest();
echo $y; // 输出 15
?>
```

PHP 同时在名为 $GLOBALS[index] 的数组中存储了所有的全局变量。下标存有变量名。这个数组在函数内也可以访问，并能够用于直接更新全局变量。

```
<?php
$x=5;
$y=10;

function myTest() {
  $GLOBALS['y']=$GLOBALS['x']+$GLOBALS['y'];
} 

myTest();
echo $y; // 输出 15
?>

```

## PHP static 关键词

通常，当函数完成/执行后，会删除所有变量。不过，有时我需要不删除某个局部变量。实现这一点需要更进一步的工作。
要完成这一点，请在您首次声明变量时使用 static 关键词：

```
<?php

function myTest() {
  static $x=0;
  echo $x;
  $x++;
}

myTest();
myTest();
myTest();

?>
```
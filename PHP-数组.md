# 什么是数组

数组是特殊的变量， 它可以同时保存一个以上的值。

# 声明数组

```
<?php
$cars=array("Volvo","BMW","SAAB");
echo "I like " . $cars[0] . ", " . $cars[1] . " and " . $cars[2] . ".";
?>
```
# 遍历数组
1.

```
<?php
$cars=array("Volvo","BMW","SAAB");
$arrlength=count($cars);

for($x=0;$x<$arrlength;$x++) {
  echo $cars[$x];
  echo "<br>";
}
?>
```
2. 

```
<?php 
$colors = array("red","green","blue","yellow"); 

foreach ($colors as $value) {
  echo "$value <br>";
}
?>
```

## 获取数组的长度 - count() 函数

```
<?php
$cars=array("Volvo","BMW","SAAB");
echo count($cars);
?>
```

## if条件结构流程

```
<?php
 //我们定义一个泡到美女的变量($pao)为true，意思为泡到了
 $pao = true;

if($pao){
    echo '我愿意去死';
    echo '林志玲，我爱死你了。';
}else{
    echo '我不愿意去死';
    echo '凤姐，我肯定不会爱你的';
}
 //if...else执行结束，后续代码
?>
```

## switch语句

```
<?php

switch(变量){	//字符串，整型

        case 具体值:
                执行代码;
                break;

        case 具体值2：

                执行代码2;
                break;

        case 具体值3：

                执行代码3;
                break;

        default:

}
?>
```
## 循环语句


### while循环
```
<?php

//定义需要往返的次数，老外喜欢从0开始计数，我们也从0开始计
$count = 0;

//while后面接布尔值判断，为真执行，为假停止
//$count 小于100的时候执行，也就是$count为0至99的时候执行
//如果$count不小于100了，循环停止执行后续的代码

//循环开始处
while($count < 100){

    echo '我是王思总，我是第' . $count .'次出差<br />';
    //每次执行让$count+1，这样的话，就不会产生$count永远小于100的情况了
    $count++;

//循环结束
}

echo '后续代码';
?>
```

### do...while循环

### for循环

```
<?php
for ($i = 1; $i <= 10; $i++) {
    echo '分手后第'.$i.'年，我全都忘了你的样子<br />';
}
?>
```

### goto语法

### declare语法
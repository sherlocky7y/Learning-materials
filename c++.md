# C转C++

>鉴于想打几个算法比赛，学习一手C++

B站上有个up主刚好讲了，感觉不错。

[别喷我id](https://www.bilibili.com/video/BV1UE411j7Ti/?spm_id_from=333.1391.0.0&p=11&vd_source=dcddbd65850f3362db9b155d3738fd07)

这个也不错

[代码随想录](https://programmercarl.com/)

# 算法基础

## 时间复杂度分析

[参考数据结构与算法 -- 时间复杂度](https://blog.csdn.net/qq_29350001/article/details/61192739?ops_request_misc=elastic_search_misc&request_id=ce3cdc5f51bdf11525abc341504bb309&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-2-61192739-null-null.142^v102^pc_search_result_base3&utm_term=时间复杂度定义&spm=1018.2226.3001.4187)

[参考关于时间复杂度，你不知道的都在这里！](https://programmercarl.com/algo/fundamentals/time-complexity.html#究竟什么是时间复杂度)

### 什么是时间复杂度

> 简单来讲就是一个函数，定性描述该算法的运行时间

![image-20260901214543982](https://raw.githubusercontent.com/sherlocky7y/blog-images/main/imgs/image-20260901214543982.png)

### 什么是大O呢

>根据算法导论：**大O用来表示上界**，当用它作算法最坏情况运行时间的上界，就是对任意数据输入的运行时间的上界。

求解时间复杂度具体步骤

- 找出算法中的基本语句

  算法中执行次数最多的那条语句就是基本语句，通常是最内层循环的循环体

- 计算基本语句的执行次数的数量级

  只需计算基本语句执行次数的数量级，这就意味着只要保证基本语句执行次数的函数中的最高次幂正确即可。**可以忽略所有低次幂和最高次幂的系数。**这样能够简化算法分析，并且使注意力集中在最重要的一点上：增长率。

- 用大O记号表示算法的时间性能

  将基本语句执行次数的数量级放入大 O 记号中。

  **大 O 中的 O 的意思就是"order of"（大约是）**，它是种概念，就比如 大型车、小型车和中型车，忽略具体大小尺寸，来描述汽车。

计算方法：

（1）用常数 1 取代运行时间中的所有加法常数。
（2）在修改后的运行次数函数中，只保留最高阶项。
（3）如果最高阶存在且不是 1，则去除与这个项相乘的常数。 最后，得到的最后结果就是时间复杂度。
简单来说，就是保留求出次数的最高次幂，并且把系数去掉，如 $T(n) = 2n^2+n+1 = O(n^2)$

![img](https://raw.githubusercontent.com/sherlocky7y/blog-images/main/imgs/20170301104320745)

复杂度曲线越平越好，越陡越差，常数级复杂度最为理想

### O(logn)中的log是以什么为底？

![时间复杂度1.png](https://raw.githubusercontent.com/sherlocky7y/blog-images/main/imgs/20200728191447349-20230310124032001.png)

>抽象一下就是在时间复杂度的计算过程中，log以i为底n的对数等于log 以j为底n的对数，所以忽略了i，直接说是logn。

## 代码内存消耗

### 不同语言的内存管理

- C/C++这种内存堆空间的申请和释放完全靠自己管理
- Java 依赖JVM来做内存管理，不了解jvm内存管理的机制，很可能会因一些错误的代码写法而导致内存泄漏或内存溢出
- Python内存管理是由私有堆空间管理的，所有的python对象和数据结构都存储在私有堆空间中。程序员没有访问堆的权限，只有解释器才能操作。

![C++内存空间](https://raw.githubusercontent.com/sherlocky7y/blog-images/main/imgs/20210309165950660.png)

> 补充一个内存对齐

主要是两个原因

1. 平台原因：不是所有的硬件平台都能访问任意内存地址上的任意数据，某些硬件平台只能在某些地址处取某些特定类型的数据，否则抛出硬件异常。为了同一个程序可以在多平台运行，需要内存对齐。
2. 硬件原因：经过内存对齐后，CPU访问内存的速度大大提升。

# 数组

## 二分法

> 主要问题：区分左闭右开/左闭右闭的定义函数是否取等

## 移除元素

> 暴力破解，两层for循环

![27.移除元素-暴力解法](https://raw.githubusercontent.com/sherlocky7y/blog-images/main/imgs/27.移除元素-暴力解法.gif)

![image-20260906115736446](https://raw.githubusercontent.com/sherlocky7y/blog-images/main/imgs/image-20260906115736446.png)

可以看出本质上就是对删除元素位置的元素进行覆盖

> 双指针思路：一层for循环

双指针法（快慢指针法）： **通过一个快指针和慢指针在一个for循环下完成两个for循环的工作。**

定义快慢指针

- 快指针：寻找新数组的元素 ，新数组就是不含有目标元素的数组
- 慢指针：指向更新 新数组下标的位置

## 有序数组的平方

> 暴力破解：

遍历一遍然后平方跟新数组，C++可以用sort函数排序

> 双指针：

定义两个指针分别从数组两端开始遍历，结束条件为指针相等。

定义一个新数组，从大到小插入平方后的数组元素，数组地址也是从大到小。

## 长度最小的子数组

> 暴力破解：

双层for循环第一层确定初始指针，第二层确定终止指针，然后通过大小关系修改子序列长度。

> 滑动窗口：双指针

![209.长度最小的子数组](https://raw.githubusercontent.com/sherlocky7y/blog-images/main/imgs/209.长度最小的子数组.gif)

只用一层for循环就可以解决问题。

先遍历终止指针，直到满足对应条件大小，再更新初始指针的位置。
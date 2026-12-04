跨平台性：

![屏幕截图 2026-12-04 003659](https://raw.githubusercontent.com/sherlocky7y/blog-images/main/imgs/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202026-12-04%20003659.png)

在不同的系统平台上都可以运行。

**原理：**

先安装一个Java虚拟机(JVM Java Virtual Machine)即可。

由JVM来负责Java程序在该系统中的运行

```java
class Hello{
    public static void main(String []args){
        System.out.println("Helloworld");
    }
    
}
```

> 程序解析
>
> 在命令行模式中输入 javac -encoding UTF-8 <类名>.java
>
> 完成编译
>
> java <类名>
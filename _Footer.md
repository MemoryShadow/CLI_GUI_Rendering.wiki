它看起来像极了[C\+\+中的new语法](#参考资料\:C\+\+中的new语法 "点击查看")对吗,是的,这就是沿用了C++的语法,但是这个工具目标是在C下运行的,所以千万不要忽略了new后面的下划线

<details>
<summary>参考资料:C++中的new语法</summary>

###### 参考资料\:C\+\+中的new语法

上面所提到的,沿用了C++的语法,此处是参考,对于尚未接触面向对象语言,或者接触过但是尚未接触C++语言的开发者,可能这部分资料会对你有一些帮助.

```C++
Window_layer *main_layer = new Window_layer(20, 15);
```

这段代码将会调用类型Window_layer的构造器`Window_layer::Window_layer(unsigned,unsigned)`新增一个Window_layer类型的实例,这个实例的指针会被`Window_layer的构造器`返回
并且放到`Window_layer *main_layer`所声明的Window_layer类型指针main_layer中去.

如果想要了解更多,请参阅C++文档

</details>
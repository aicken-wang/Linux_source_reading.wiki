# 查看进程
```shell
ps -aux
```
`ps`命令参数含义：

- `a`：打印所有进程
- `u`：以用户为主打印进程
- `x`：显示所有进程
# linux 2.6.20 
curl -O https://mirrors.edge.kernel.org/pub/linux/kernel/v2.6/linux-2.6.0.tar.bz2
- tar   -jxvf    linux-2.6.0.tar.bz2
- cd linux-2.6.0

- <font color="red">slab分配器算法</font>
  - slab缓存分配器的优点
    - 因为内核通常依赖对小对象的分配，它们会在系统声明周期内进行无数次分配，slab缓存分配器通过对类似大小的对象进行缓存而提供这种功能，从而避免了常见的碎片问题
    - slab 分配器还支持通用对象的初始化，从而避免为同一个目的而对一个对象重复进行初始化，slab分配器还可以支持硬件缓存对齐和着色；允许不同缓存中的对象占用相同的缓存行，从而提高缓存的利用率并获得更好的性能。
- <font color="red">RCU (Read Copy Update)</font>
  - 写时先拷贝一个副本，对副本进行修改，最后使用回调机制在适当的时机把指向原来数据的指针重新指向新的被修改的数据，而这个时机就是所有引用该数据的CPU都退出对共享数据的操作
1. 什么是list？
1.     list就是一种集合对象，将所有对象集中到一起储存。list里面可以存放对象，也可以直接放值
1. 数组和list的区别？
1.     数组的长度固定   list的长度不固定
1. list数组主要实现类包括？
1.   1.ArrayList():代表长度可以改变的数组，可以对元素进行随机访问，向ArrayList中插入与删除元素的速度慢，
1.    2.LinkedList():在实现中采用链表数据结构，插入和删除速度快，访问速度快
1. list知识点?及步骤
1.     如何定义list？          ArrayList list=new ArrayList（）;
1.     如何设置值？            add向数组里添加值
1.     如何向list里存放值？   list.add（i );
1.     如何遍历集合list？  循环i的值小于list.size（）;for（int i=0；i<list.size();i++）
1.     如何从集合里面取值？           int value=（int）list.get(i);
1.     泛型的应用？           Arraylist<定义的类型>list=new Arraylist<定义的类型>();
1.     如何获得list的长度        list.size();
1.什么是list？<br>
list就是一种集合对象，将所有对象集中到一起储存。list里面可以存放对象，也可以直接放值<br>
2.数组和list的区别？<br>
数组的长度固定   list的长度不固定<br>
3.list数组主要实现类包括？<br>
ArrayList():代表长度可以改变的数组，可以对元素进行随机访问，向ArrayList中插入与删除元素的速度慢，<br>
LinkedList():在实现中采用链表数据结构，插入和删除速度快，访问速度快<br>
4.如何定义list？<br>          
ArrayList list=new ArrayList（）;<br>
5.如何向list里存放值？<br>   
list.add（i );<br>
6.如何获取list的长度？<br>
list.size();<br>
7.如何遍历集合list？ <br>
for（int i=0；i<list.size();i++）<br>
8.如何从集合里面取值？<br>           
int value=（int）list.get(i);<br>
9.泛型的应用？<br>           
Arraylist<定义的类型>list=new Arraylist<定义的类型>();
1.如何插入JS？<br>
<script>标签要成对出现，并把JavaScript代码写在<script type="text/javascript"> </script>之间。text表示是文本类型，,javascript是为了告诉浏览器里面的文本是属于JavaScript语言。<br>
2.引入外部的JS文件：  <script src="hello.js"></script><br>
3.JS在页面中的位置？<br>
放在head部分，最常用的方式是在页面中head部分放置<script>元素，浏览器解析head部分就会执行这个代码，然后才解析页面的其余部分。<br>
放在body部分，JavaScript代码在网页读取到该语句的时候就会执行。<br>
4.JS的单行注释：//     JS的多行注释：/*   */<br>
5.定义一个变量：  var  变量名;<br>
6.JS的判断语句？<br>
if(条件)<br>
{ 条件成立时执行的代码 }<br>
else<br>
{ 条件不成立时执行的代码 }<br>
7.定义一个函数：funaction context（）{     }<br>
8.document.write() 可用于直接向 HTML 输出流写内容。简单的说就是直接在网页中输出内容。<br>
9.alert：我们在访问网站的时候，有时会突然弹出一个小窗口，上面写着一段提示信息文字。如果你不点击“确定”，就不能对网页做任何操作，这个小窗口就是使用alert实现的。  语法：alert(字符串或者变量)<br>
10.confirm 消息对话框用于允许用户做选择的动作，如：“你对吗？”等。弹出对话框(包括一个确定按钮和一个取消按钮)。语法：confirm（str）。
str：str：在消息对话框中要显示的文本。返回值: Boolean值<br>
11.prompt弹出消息对话框,通常用于询问一些需要与用户交互的信息。弹出消息对话框（包含一个确定按钮、取消按钮与一个文本输入框）。语法：prompt(str1, str2);  <br>
12.打开窗口：语法：window.open([URL], [窗口名称], [参数字符串])<br>
13.关闭窗口：window.close();  <窗口对象>.close(); 在打开新窗口的同时，关闭该窗口，看不到被打开的窗口。<br>
14.通过ID获取元素: 语法: document.getElementById(“id”)。ID的值是唯一的。<br>
15.innerHTML 属性用于获取或替换 HTML 元素的内容。语法：Object.innerHTML<br>
16.HTML DOM 允许 JavaScript 改变 HTML 元素的样式。  语法：Object.style.property=new style;  Object.style.color=“red”;<br>
17.display属性：网页中经常会看到显示和隐藏的效果，可通过display属性来设置。语法：Object.style.display = value（none  block）<br>
18.className 属性：object.className = classname 作用：获取元素的class 属性，为网页内的某个元素指定一个css样式来更改该元素的外观




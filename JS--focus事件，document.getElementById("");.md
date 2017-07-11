1.元素指的是：input body  div  li  p<br>
2.var ID = document.ElementgetById(" ").value;<br>
   if（ID == ""）{<br>
     alert("请输入id");<br>
     document.ElementgetById(" ").focus（）;<br>
     return;<br>
}<br>
document:文档对象。。。Element:元素。。。document.ElementgetById(" ")：获取元素。。 .value:元素里面value的值<br>
document.ElementgetById(" ")取出元素，value 的值赋值给ID，如果value等于 25，ID等于25，ID是一个字符串。如果ID没有值，则提示请输入id 的值，因为ID是字符串，不能触发focus()事件，一定是 “元素” 才能触发focus()事件，所以，还要document.ElementgetById(" ")重新取出元素（输入框）触发 focus() 事件。<br>
=========================================================================================<br>
3.var Id =  document.getElementById("Id");<br>
   if (Id.value == "") {	<br>
       alert("请输入id");<br>
       Id.focus();<br>
       return;<br>
}<br>
document.getElementById("Id");取出元素，把取出来的元素赋值给ID，ID 就是一个元素，Id.value(元素中value的值)等于空，弹出请输出....,因为ID是元素，所以，直接调用focus();ID.focus();<br>
4.焦点事件：元素.focus()。一定是 “元素” 才能触发focus()事件。

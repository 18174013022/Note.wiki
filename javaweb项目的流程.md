1. 页面向后台传值的方式？<br>
在页面name的属性上加上属性的名字，然后向后台传递。<br>
2. 后台接收参数的方式？<br>
字符类型String加上变量接收。request.getParameter("变量名");<br>
3. 对参数空对象的判断？（判断对象是否为空）<br>
if（变量名==null  ||  " " . equals(变量名)）   （变量名是空的  或者   变量名是空字符串）<br>
3. 如何提前返回页面。<br>
传进来参数为空，不执行其它操作，返回页面  request.getRequestDispatcher(   );      return  返回<br>
4. 如何想页面传递参数？<br>
request.setAttribute("向前台传递的变量名"，传递值)；<br>
5. 页面如何接收后台返回来的参数？<br>
变量接收  request.getAttribute("前台传过来的变量名")；<br>
6. 页面如何显示接收到的参数？<br>
把接收变量的值 赋值给 value；<br>
<%out.print(value)；%>  <%=value%>
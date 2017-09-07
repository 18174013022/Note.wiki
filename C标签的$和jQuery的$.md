1.C标签的$后面跟的是大括号：${"数据库的值"}。jQuery后面跟的是小括号jQuery("页面的元素")<br>
2.c标签在 .jsp 文件里执行。jQuery在 .js 文件里执行，或者jsp页面里的<script></scpipt>标签里面执行。<br>
3.<c:set var="ctxPath" value="${pageContext.request.contextPath}"/> : ${pageContext.request.contextPath}是获取工程名 <br> 
4.<c:forEach items="${list}" var="Opinion"> : 获取到的list对象定义为Opinion，然后获取到此对象的值<br> 
5.${ }叫做EL表达式<br> 
6.<c:forEach>标签，需要与el表达式联合使用<br>
7.<c:forEach>循环遍历对象的值

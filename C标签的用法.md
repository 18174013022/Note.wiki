1.<c:set var="ctxPath" value="${pageContext.request.contextPath}"/> : ${pageContext.request.contextPath}是获取工程名 <br> 
2.<c:forEach items="${list}" var="Opinion"> : 获取到的list对象定义为Opinion，然后获取此对象的值<br> 
3.${ }叫做EL表达式<br> 
4.<c:forEach>标签，需要与el表达式联合使用<br>
5.<c:forEach>循环遍历对象的值<br>

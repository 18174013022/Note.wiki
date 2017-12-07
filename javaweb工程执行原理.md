1.客户端向web服务器发送一个HTTP请求。<br>
2.HTTP请求被web服务器接受，如果是静态页面，则由web服务器负责处理。如果请求的是Java Web组件（Servlet或者JSP），则移交给Web容器。<br>
3.web容器根据浏览器请求的地址和spring配置文件找到相对应的方法去执行。<br>
4.找到相对应的service类的方法，dao类的方法，找到操作数据库的配置文件。<br>
5.SQL语句处理完数据库的结果返回给页面。<br>
1.WebService就是一个接口，<br>
2.与普通接口的区别就是：普通接口只能本地调用；WebService可以远程调用<br>
3.WebService的原理是通过http请求将你想要访问的服务名称以及参数传递到服务器这边，服务器这边根据你传递的参数进行相应的处理，并将结果返回给你。<br>
4.WebService是一种跨编程语言和跨操作系统平台的远程调用技术。<br>
5.@webservice注解写在类上，@WebMethod注解声明了这个方法是要发布出去的方法。<br>
6.WebService的实现有很多方案，如使用xml作为参数传递格式的ws-xmlrpc等。


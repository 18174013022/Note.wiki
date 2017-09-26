1. 过滤器是一个服务器端的组件，它可以截取用户端的请求与响应信息，并对这些信息进行过滤。
1. 浏览器发请求—— filter（大门） ----  进屋（servlet里面的操作）chain.doFilter(request, response); —— filter（出门 ）—— 浏览器<br>
1.filter生命周期？<br>
实列化：启动服务器时加载过滤器实例<br>
初始化：调用  init() 方法初始化实例<br>
执行过滤：DoFilter：这个方法完成了实际的过滤操作，是过滤器的核心方法<br>
销毁：服务器关闭时调用 destory()  方法进行销毁<br>
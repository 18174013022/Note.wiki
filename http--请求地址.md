1. http://localhost:8080/xinxi/deleteservlet
1. http://  — 通信协议。
1. localhost— 服务的ip地址。  baidu   guge    shuhu
1. 8080 —服务的端口              本机Tomcat端口号
1. xinxi— 工程名，可在tmocat里面配置。
1. /deleteservlet  在web.xml 里面进行匹配。
1. 一个Tomcat里面可以存放多个工程，修改运行，在浏览器输入工程名字即可。jsp页面并没有在web.xml里面进行配置，Tomcat运行项目的时候，首页去web.xml去寻找路径，如果没有路径，然后去去webContent里寻找jsp页面。
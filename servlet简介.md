1.什么是servlet？<br>
servlet是运行在服务器上的程序，一个servlet就是一个java类<br>
2.servlet生命周期？<br>
初始化阶段，调用init()方法<br>
响应客户请求阶段，根据客户提交方式选择doGet()或者doPost()方法。<br>
服务器关闭，调用destory()方法
1.from和Ajax都可以向后台传递数据，提交表单。<br>
2.form传递数据，给元素加上name属性，在form元素上加上action属性，输入要提交数据的地址。<br>
3.Ajax向后台传递数据：通过JavaScript的xmlhttprequest对象与服务器交互，在data对象里把表单的value值取出来，在后台controller类方法里面接收参数的值，在提交元素上加一个id属性，把id属性绑定一个click事件，提交表单。返回跳转到ajax的一个success方法里面，根据 window.location.href='想要跳转到的页面';跳转地址
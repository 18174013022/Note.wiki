1.ajax向后台提交数据的属性：type：“get/post”，默认为get <br>
2.ajax向后台请求地址的属性：URL：“${ctxPath}/classify/getClassifyById.kexin?categoryid=${categoryid}”，<br>
3.ajax向后台传递参数的属性：data:{categoryId:$("#categoryid").val(),category:$("#categor").val()},<br>
4.ajax返回的数据类型属性：dataType:"json",<br>
5.ajax异步调用成功时，会调用success函数：function(data){window.location.href='请求页面或者方法';}，<br>
data是后台返回来的查询的数据，可能返回的是数组，也可能返回的json串或者json对象，如果返回的是json串，需要用。$.parseJSON(data)方法，将JSON字符串转换为JSON对象，然后用each循环遍历data，从数组或者对象中取出值。<br>
6.ajax异步调用出错时，会调用error函数：error：function(data){“ajax异步调用失败”}，<br>
7.后台返回数据，方法上面必须加上@ResponseBody注解<br>
8.
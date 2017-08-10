1.使用load()方法通过Ajax请求加载服务器中的数据，并把返回的数据放置到指定的元素中，它的调用格式为:load(url,[data],[callback])。<br>
url(必须，请求html 文件的url 地址，参数类型为String)<br>
data(可选，发送的key/value 数据，参数类型为Object)<br>
callback(可选，成功或失败的回调函数，参数类型为函数Function(data, status, jqXHR))<br>
data: data是请求成功后返回的数据  <br>
status：打印出：success，如果请求成功后返回的状态值就是success 。如果请求失败返回的状态值是error  <br>
jqXHR.status ：打印出：200 ，打印出当前请求的Http状态码，例如：200,403,405,505等等。 200表示服务器成功的返回了数据  <br>
2.load 请求的url，返回不能是json，应该是jsp页面。<br>
3.load请求，就是访问一个返回JSP页面的地址，返回一个JSP页面到本页面，根据指定的元素，把原来的内容替换成新载入JSP页面的内容。





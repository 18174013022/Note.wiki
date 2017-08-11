1.使用load()方法通过Ajax请求加载服务器中的数据，并把返回的数据放置到指定的元素中，它的调用格式为:load(url,function(data, status, jqXHR))。<br>
url(必须，请求html 文件的url 地址，参数类型为String)<br>
callback(可选，成功或失败的回调函数，参数类型为函数Function(data, status, jqXHR))<br>
data: data是请求成功后返回的数据  <br>
status：打印出：success，如果请求成功后返回的状态值就是success 。如果请求失败返回的状态值是error  <br>
jqXHR.status ：打印出：200 ，打印出当前请求的Http状态码，例如：200,403,405,505等等。 200表示服务器成功的返回了数据  <br>
2.load 请求的url，返回不能是json，应该是jsp页面。<br>
3.load请求，就是访问一个返回JSP页面的地址，返回一个JSP页面到本页面，根据指定的元素，把原来的内容替换成新载入JSP页面的内容。<br>
================================================<br>
1.使用get()方法时，采用GET方式从服务器请求数据，并通过方法中回调函数的参数返回请求的数据，这是一个简单的 GET 请求功能以取代复杂 $.ajax 。请求成功时可调用回调函数。如果需要在出错时执行函数，使用 $.ajax。<br>
它的调用格式 ： $(selector).get(url,function(data));<br>
url：必需。规定将请求发送的哪个 URL。<br>
function(data):data是返回来查询的数据<br>
GET - 从指定的资源请求数据<br>
================================================<br>
1.$.post() 方法通过 HTTP POST 请求从服务器上请求数据。<br>
语法：$.post(URL,data,callback);<br>
必需的 URL 参数规定您希望请求的 URL。<br>
可选的 data 参数规定连同请求发送的数据。<br>
可选的 callback 参数是请求成功后所执行的函数名<br>
POST - 向指定的资源提交要处理的数据




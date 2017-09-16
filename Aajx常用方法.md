1.使用load()方法通过Ajax请求加载服务器中的数据，并把返回的数据放置到指定的元素中。<br>
它的调用格式为:load(url,function(data, status, jqXHR))。<br>
url(必须，请求html 文件的url 地址，参数类型为String)<br>
load 请求的url，返回不能是json，应该是jsp页面。<br>
load请求，就是访问一个返回JSP页面的地址，返回一个JSP页面到本页面，根据指定的元素，把原来的内容替换成新载入JSP页面的内容。<br>
================================================<br>
1.使用get()方法时，采用GET方式从服务器请求数据，并通过方法中回调函数的参数返回请求的数据，这是一个简单的 GET 请求功能以取代复杂 $.ajax 。请求成功时可调用回调函数。如果需要在出错时执行函数，使用 $.ajax。<br>
它的调用格式 ： $(selector).get(url,function(data));<br>
url：必需。规定将请求发送的哪个 URL。<br>
function(data):data是返回来查询的数据<br>
GET - 从指定的资源请求数据<br>
================================================<br>
1.post()方法多用于以POST方式向服务器发送数据。<br>
语法：$.post(URL,data,callback);<br>
必需的 URL 参数规定您希望请求的 URL。<br>
可选的 data 参数规定连同请求发送的数据。<br>
可选的 callback 参数是请求成功后所执行的函数名<br>
POST - 向指定的资源提交要处理的数据<br>
 


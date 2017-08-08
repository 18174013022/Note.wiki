1.使用load()方法通过Ajax请求加载服务器中的数据，并把返回的数据放置到指定的元素中，它的调用格式为:load(url,[data],[callback])<br>
2.getJSON()方法异步加载JSON格式数据 ：通过Ajax异步请求的方式，获取服务器中的数据，并对获取的数据进行解析，显示在页面中，<br>
它的调用格式为：$.getJSON(url,[data],[callback])<br>
url参数为请求加载json格式文件的服务器地址，可选项data参数为请求时发送的数据，callback参数为数据请求成功后，执行的回调函数。<br>
3.使用getScript()方法异步加载并执行js文件:$.getScript(url,[callback])<br>
4.使用get()方法以GET方式从服务器获取数据:使用get()方法时，采用GET方式向服务器请求数据，并通过方法中回调函数的参数返回请求的数据，<br>
它的调用格式如下：$.get(url,[callback])<br>
5.使用post()方法以POST方式从服务器发送数据:<br>
与get()方法相比，post()方法多用于以POST方式向服务器发送数据，服务器接收到数据之后，进行处理，并将处理结果返回页面，<br>
调用格式如下：$.post(url,[data],[callback])<br>
参数url为服务器请求地址，可选项data为向服务器请求时发送的数据，可选项callback参数为请求成功后执行的回调函数。<br>
6.使用serialize()方法序列化表单元素值:将表单中有name属性的元素值进行序列化，生成标准URL编码文本字符串，<br>
它的调用格式如下：$(selector).serialize()<br>
其中selector参数是一个或多个表单中的元素或表单元素本身。<br>
7.使用ajax()方法加载服务器数据 : <br>
使用ajax()方法是最底层、功能最强大的请求服务器数据的方法，它不仅可以获取服务器返回的数据，还能向服务器发送请求并传递数值，<br>
它的调用格式如下：$.ajax([settings])<br>
其中参数settings为发送ajax请求时的配置对象，在该对象中，url表示服务器请求的路径，data为请求时传递的数据，dataType为服务器返回的数据类型，success为请求成功的执行的回调函数，type为发送数据请求的方式，默认为get。<br>
8.使用ajaxSetup()方法设置全局Ajax默认选项<br>
使用ajaxSetup()方法可以设置Ajax请求的一些全局性选项值，设置完成后，后面的Ajax请求将不需要再添加这些选项值，<br>
它的调用格式为：$.ajaxSetup([options])<br>
9.使用ajaxStart()和ajaxStop()方法:<br>
ajaxStart()和ajaxStop()方法是绑定Ajax事件。ajaxStart()方法用于在Ajax请求发出前触发函数，ajaxStop()方法用于在Ajax请求完成后触发函数。<br>
它们的调用格式为：$(selector).ajaxStart(function())和$(selector).ajaxStop(function())







1.jQuery的属性与样式之.attr()与.removeAttr()：<br>
attr()方法：来获取和设置元素属性,attr是attribute（属性）的缩写，在jQuery DOM操作中会经常用到attr('value','可心')；<br>
removeAttr()删除方法 (属性)：.removeAttr( 'value' ) : 为匹配的元素集合中的每个元素中移除一个属性（attribute）<br>
优点：attr、removeAttr都是jQuery为了属性操作封装的，直接在一个 jQuery 对象上调用该方法，很容易对属性进行操作<br>
2.jQuery的属性与样式之html()及.text()：读取、修改元素的html结构或者元素的文本内容是常见的DOM操作。<br>
.html()方法 ：.html()是整个html文档结构<br>
.text()方法 ：.text()是文本内容的合集<br>
3.jQuery的属性与样式之.val() : .val()方法主要是用于处理表单元素的值，比如 input, select 和 textarea。<br>
4.jQuery的属性与样式之增加样式.addClass() ： <br>
addClass( className ) : 为每个匹配元素所要增加的一个或多个样式名<br>
.addClass()方法不会替换一个样式类名。它只是简单的添加一个样式类名到元素上,设置样式<br>
5.jQuery的属性与样式之删除样式.removeClass()<br>
jQuery通过.addClass()方法可以很便捷的增加样式。提供一个很方便的.removeClass()，它的作用是从匹配的元素中删除全部或者指定的class<br>
6.jQuery的属性与样式之切换样式.toggleClass()<br>
.toggleClass( )方法：在匹配的元素集合中的每个元素上添加或删除一个或多个样式类,取决于这个样式类是否存在或值切换属性。<br>
7.jQuery的属性与样式之样式操作.css()<br>
.css() 方法：获取元素样式属性的计算值或者设置元素的CSS属性<br>
8.jQuery的属性与样式之.css()与.addClass()设置样式的区别

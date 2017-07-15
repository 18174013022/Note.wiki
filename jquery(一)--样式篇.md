1.jQuery对象与DOM对象是不一样的<br>
2. p id=”imooc”  jQuery的处理：<br>
    var $p = $('#imooc');<br>
    $p.html('您好！通过慕课网学习jQuery才是最佳的途径').css('color','red');<br>
通过$('#imooc')方法会得到一个$p的jQuery对象，$p是一个类数组对象。这个对象里面包含了DOM对象的信息<br>
3.jQuery是一个类数组对象，而DOM对象就是一个单独的DOM元素。<br>
4.通过jQuery方法包装后的对象，是一个类数组对象。它与DOM对象完全不同，唯一相似的是它们都能操作DOM。<br>
5.如何把jQuery对象转成DOM对象？   利用数组下标的方式读取到jQuery中的DOM对象<br>
因为jQuery对象也是一个数组结构，可以通过数组下标索引找到第一个div元素。数组的索引是从0开始的，也就是第一个元素下标是0<br>
jQuery对象自身提供一个.get() 方法允许我们直接访问jQuery对象中相关的DOM节点，get方法中提供一个元素的索引：<br>
var $div = $('div') //jQuery对象          var div = $div.get(0) //通过get方法，转化成DOM对象<br>
6.DOM对象转化成jQuery对象<br>
通过$(dom)方法将普通的dom对象加工成jQuery对象之后，我们就可以调用jQuery的方法了   var $div = $(div); //jQuery对象<br>
7.id选择器：一个用来查找的ID，即元素的id属性。id是唯一的，每个id值在一个页面中只能使用一次。语法：$( "#id" )。<br>
8.类选择器:通过class样式类名来获取节点。语法：$( ".class" )<br>
9.元素选择器：根据给定（html）标记名称选择所有的元素。语法：$( "element" )<br>
10.全选择器（*选择器）:语法：$( "通配符" )<br>
11.层级选择器:<br>
层级选择器都有一个参考节点<br>
后代选择器包含子选择器的选择的内容<br>
一般兄弟选择器包含相邻兄弟选择的内容<br>
相邻兄弟选择器和一般兄弟选择器所选择到的元素，必须在同一个父元素下<br>
12.基本筛选选择器::eq(), :lt(), :gt(), :even, :odd 用来筛选他们前面的匹配表达式的集合元素，根据之前匹配的元素在进一步筛选，注意jQuery合集都是从0开始索引<br>
13.内容筛选选择器：<br>
$(".div:contains(':文本元素')"):选择所有包含指定文本的元素。<br>
$(".div:hsa(span)"):选择元素中至少包含指定选择器的元素。<br>
$("a:parent")：选择所有含有子元素或者文本元素<br>
$("a:empty")：选择所有没有子元素的元素（包含文本节点）。<br>
14.可见性筛选选择器：元素有显示状态与隐藏状态，jQuery根据元素的状态扩展了可见性筛选选择器  :visible 与  :hidden<br>
$(":visible"):选择所有显示的元素     show$("#div1:visible")<br>
$(":hidden"):选择所有隐藏的元素<br>
15.属性筛选选择器：可以基于属性来定位一个元素。可以只指定该元素的某个属性，这样所有使用该属性而不管它的值，这个元素都将被定位，<br>
16.表单元素选择器：<br>
$(":input"):选择所有input, textarea, select 和 button 元素<br>
$("input：text"):匹配所有文本框<br>
$("input：password"):匹配所有密码框<br>
$("input：radio"):匹配所有单选框<br>
$("input：CheckBox"):匹配所有复选框<br>
$("input：submit"):匹配所有提交按钮<br>
$("input：image"):匹配所有图像域<br>
17.表单对象属性筛选选择器：<br>
$('input:enabled')：选取可用的表单元素<br>
$('input:disabled')：选取不可用的表单元素<br>
$('input:checked')：选取被选中的<input>元素<br>
$('option:selected'):选取被选中的<option>元素









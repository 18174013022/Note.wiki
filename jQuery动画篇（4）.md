1.jQuery中隐藏元素的hide方法：动画隐藏元素。<br>
元素的隐藏 ： $elem.hide()<br>
提供参数 ：.hide( options ) ; 当提供hide方法一个参数时，.hide()就会成为一个动画方法。.hide()方法将会匹配元素的宽度，高度，以及不透明度，同时进行动画操作<br>
快捷参数 ：.hide(3000，function（{  }）;) ：元素会执行3000毫秒的动画后再隐藏<br>
2.jQuery中显示元素的show方法：让元素从隐藏到显示<br>
$('elem').hide(3000).show(3000) ： 元素执行3秒的隐藏动画，然后执行3秒的显示动画。<br>
3.jQuery中显示与隐藏切换toggle方法 : 用于切换显示或隐藏匹配元素<br>
如果元素是最初显示，它会被隐藏<br>
如果隐藏的，它会显示出来<br>
toggle方法就是show与hide的相互切换的一个快捷方法，<br>
==========================================================================<br>
4.jQuery中下拉动画slideDown : .slideDown()：用滑动动画显示一个匹配元素<br>
5.jQuery中上卷动画slideUp : 采用一个上滑动画让元素一直滑到隐藏，<br>
6.jQuery中上卷下拉切换slideToggle : jQuery提供了一个便捷方法slideToggle用滑动动画显示或隐藏一个匹配元素<br>
7.jQuery中淡出动画fadeOut ： fadeOut()函数用于隐藏所有匹配的元素，并带有淡出的过渡动画效果。<br>
8.jQuery中淡入动画fadeIn ： 用于显示所有匹配的元素，并带有淡入的过渡动画效果。<br>
9.jQuery中淡入效果fadeTo : callback:0-1 之间，改变字体的颜色。<br>
10.jQuery中动画animate(上) : animate方法更加灵活了，可以精确的控制样式属性从而执行动画<br>
11.jQuery中停止动画stop : 动画在执行过程中是允许被暂停的，当一个元素调用.stop()方法，当前正在运行的动画（如果有的话）立即停止<br>
12.jQuery中each方法的应用 : jQuery中有个很重要的核心方法each，大部分jQuery方法在内部都会调用each，其主要的原因的就是jQuery的实例是一个元素合集<br>
jQuery方法可以很方便的遍历一个数据，不需要考虑这个数据是对象还是数组<br>






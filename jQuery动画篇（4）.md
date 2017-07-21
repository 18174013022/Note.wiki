1.jQuery中隐藏元素的hide方法：动画隐藏元素。<br>
元素的隐藏 ： $elem.hide()<br>
快捷参数 ：.hide(3000，function（{  }）;) ：元素会执行3000毫秒的动画后再隐藏<br>
2.jQuery中显示元素的show方法：让元素从隐藏到显示<br>
$('elem').hide(3000).show(3000) ： 元素执行3秒的隐藏动画，然后执行3秒的显示动画。<br>
3.jQuery中显示与隐藏切换toggle方法 : 用于切换显示或隐藏匹配元素<br>
如果元素是最初显示，它会被隐藏<br>
如果隐藏的，它会显示出来<br>
toggle方法就是show与hide的相互切换的一个快捷方法，<br>
==============================================================<br>
4.jQuery中下拉动画slideDown : 用于向下滑动元素到显示。<br>
5.jQuery中上卷动画slideUp : 用上滑动画让元素一直滑到隐藏，<br>
6.jQuery中上卷下拉切换slideToggle :可以在 slideDown() 与 slideUp() 方法之间进行切换。<br>
7.jQuery中淡出动画fadeOut ： 用于淡出可见元素。（没有）<br>
8.jQuery中淡入动画fadeIn ：  用于淡入已隐藏的元素。（出来了）<br>
9.jQuery中淡入效果fadeTo : callback:0-1 之间，改变深浅。<br>
10.jQuery中动画animate(上) : animate方法更加灵活了，可以精确的控制样式属性从而执行动画<br>
11.jQuery中停止动画stop : stop() 方法用于停止动画或效果，在它们完成之前。<br>
12.jQuery中each方法的应用 : 用来处理对象和数组的遍历<br>
jQuery方法可以很方便的遍历一个数据，不需要考虑这个数据是对象还是数组<br>
回调函数中传入的两个参数，如果遍历的是数组，第一个参数是索引值，第二个参数是数组的值；如果遍历是对象，第一个参数是属性名，第二个参数是属性值。<br>
each可以用for循环代替，因为each就是for循环方法的一个包装，内部就是通过for遍历数组与对象，






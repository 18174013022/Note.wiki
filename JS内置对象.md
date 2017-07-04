1.JavaScript 中的所有事物都是对象，如:字符串、数值、数组、函数等，每个对象带有属性和方法。<br>
2.JavaScript 提供多个内建对象，比如 String、Date、Array 等等，使用对象前先定义<br>
3.var objectName =new Array();使用new关键字定义对象   或者  var objectName =[];<br>
4.访问对象属性的: objectName.propertyName        访问对象的方法：objectName.methodName()<br>
5.定义一个时间对象 :var Udate=new Date(); 使用关键字new，Date()的首字母必须大写。使 Udate 成为日期对象，并且已有初始值：当前时间(当前电脑系统时间)。<br>
6.返回年份方法 ： 对象.getFullYear()<br>
7.返回星期方法 : getDay() 返回星期，返回的是0-6的数字，0 表示星期天<br>
8.返回/设置时间方法 ： get/setTime() 返回/设置时间，单位毫秒数，计算从 1970 年 1 月 1 日零时到日期对象所指的日期的毫秒数。<br>
9.String 字符串对象：访问字符串对象的属性length: stringObject.length; 返回该字符串的长度。使用 String 对象的 toUpperCase() 方法来将字符串小写字母转换为大写：<br>
10.返回指定位置的字符：charAt() 方法可返回指定位置的字符。返回的字符是长度为 1 的字符串。语法:stringObject.charAt(index)。index表示字符串中的下标。从0开始。如果参数 index 不在 0 与 string.length-1（最后一个字符）之间，该方法将返回一个空字符串。<br>
11.返回指定的字符串首次出现的位置：indexOf() 方法可返回某个指定的字符串值在字符串中首次出现的位置。<br>
语法 stringObject.indexOf(substring, startpos);<br>
12.字符串分割split():方法将字符串分割为字符串数组，并返回此数组。将字符串分割为字符：语法：对象.split(“ ”,3)；<br>
13.提取字符串substring()：substring() 方法用于提取字符串中介于两个指定下标之间的字符。语法:对象.substring(startPos,stopPos)<br>
14.提取指定数目的字符substr():方法从字符串中提取从 startPos位置开始的指定数目的字符串。语法:对象.substr(startPos,length)<br>
15.向上取整ceil():ceil() 方法可对一个数进行向上取整。语法:Math.ceil(x)<br>
16.向下取整floor()：floor() 方法可对一个数进行向下取整。语法:Math.floor(x)<br>
17.四舍五入round()：round() 方法可把一个数字四舍五入为最接近的整数；  语法:Math.round(x)<br>
18.随机数 random()：方法可返回介于 0 ~ 1（大于或等于 0 但小于 1 )之间的一个随机数。因为是随机数，所以每次运行结果不一样。<br>
19.数组连接concat():用于连接两个或多个数组。此方法返回一个新数组，不改变原来的数组。语法arrayObject.concat(ar1,ar2,..,arN)<br>
20.指定分隔符连接数组元素join()：用于把数组中的所有元素放入一个字符串。元素是通过指定的分隔符进行分隔的。语法：array.join(分隔符)<br>
21.颠倒数组元素顺序reverse()：用于颠倒数组中元素的顺序。语法：arrayObject.reverse()<br>
22.选定元素slice():可从已有的数组中返回选定的元素。语法：array.slice(start,end)<br>
23.数组排序sort()：sort()方法使数组中的元素按照一定的顺序排列。语法:array.sort(方法函数)<br>
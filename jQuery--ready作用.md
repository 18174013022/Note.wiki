1.$().ready作用于所有html的dom元素加载完毕之后，尤其是动态的html，在不确定html文档是否加载完成的情况下，需要使用，如果不使用，可能会出现，dom元素未加载完成，如果直接使用$("div")防止获取的dom为null，所以建议必须写上<br>
2.建议jquery的代码写在$().ready中，这是一个jquery的环境，也就是说在他中的代码可以被jquery识别，为了防止jquery库出现错误。<br>
3.$(document).ready(function(){  alert($("div").html());  })<br>
$(function(){   alert($("div").html())  })
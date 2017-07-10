1.第一种方法？<br>
function checkUser(){}<br>
form id="formid"  name= "myform" method = 'post'  action = '/user/adduser.kexin' onsubmit = "checkUser();" ><br>
input type="submit" value="提交" class="btn2" /><br>
2.第二种方法？<br>
JS代码写法：document.getElementById("formid").submit();<br>
form表格的写法，需要写id：form id="formid" method = 'post'  action = 'user_login_submit.action'><br>
button按钮的写法如下：input type="button" value="" class="btn2" onclick = "checkUser();"/><br>

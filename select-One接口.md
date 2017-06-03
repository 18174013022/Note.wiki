selectone 是一个查询接口。<br>
需要两个参数：第一个：mapper里面。namespace+id（对应每个sql）。namespace是包名+映射文件的名。<br>
第二个： 传入的参数。<br>
selectone要求结果是只返回一行的！如果返回多行，就会爆错。
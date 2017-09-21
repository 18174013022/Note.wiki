1.什么是UUID?<br>
UUID含义是通用唯一识别码 (Universally Unique Identifier)，这 是一个软件建构的标准。<br>
2.UUID的生成？<br>
把UUID类型的值转换成String类型，并且把 - 去掉<br>
String uuid = UUID.randomUUID().toString().replaceAll("-", "")<br>
3.UUID的作用？<br>
可以作为数据库的主键，因为它每次生成的值都是不一样的
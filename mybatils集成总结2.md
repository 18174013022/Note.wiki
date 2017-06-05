浏览器发请求。
初始化加载spring和mybatils继承的配置文件。扫描包。加载数据库驱动，扫描sql配置文件。jdbc.properties文件。
进入过滤器，在过滤器的URL-pattern下寻找地址，然后再去<filter-class>类里面。如果是定义校验的地址或者用户名不为空，则可以进入程序。
进入<servlet-mapping>下<url-pattern>匹配地址，如果匹配成功，进入<servlet-class>。DispatcherServlet分发请求，
进入到controller类里下面的@RequestMapping()去匹配地址，如果匹配成功，进入requestmapping下面的方法。定义成员变量，调用service类。
方法里面接收前台传过来的参数，向service类，dao类传递。帮助增，删，改，查，书写sql语句的参数。
实列化service类，在service类定义成员变量，调用dao类的方法。
实列化dao类，在dao类里面定义成员变量： private SqlSessionTemplate sqlSessionTemplate; 在dao类里面定义方法，向mapper配置文件里面传递要写SQL语句的参数，可以以多种方式传递，如果是单个参数，int类型或者String类型，如果有多个不同类型的参数，可以用map传递，或者实体类传递，sqlSessionTemplate有多个方法，如果是查询语句，调用select方法，如果是删除语句，调用delete方法，如果是修改方法，调用update方法，如果是新增方法，调用的是insert语句。方法有两个参数，一个是
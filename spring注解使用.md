1. @Repository(value = "blacklistDao")   实例化（类）的注解。value是对象的值。（它用于将数据访问层 (DAO 层 ) 的类标识为 Spring Bean）
1. @Autowired      自动注入的注解。（@Autowired标注可以放在成员变量上，也可以放在成员变量的set方法上）
1. @RequestMapping("/commodity")      在controller类方法上面使用 
1. @Controller用于标注控制层组件   （如springMVC中的action） 在类上面使用
1. @Service注解，将自动注册到Spring容器    （在service层使用）
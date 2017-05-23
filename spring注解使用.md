1.  @Repository(value = "对象")   实例化（本类）的注解。value是对象的值。（它通常用于注解数据访问层 (DAO 层 )）。在扫描包时，遇到这个注解的类，spring 就帮忙实例化。
1.  @Autowired  自动注入的注解。（@Autowired标注可以放在成员变量上，也可以放在成员变量的set方法上）。依赖注入已经实例化的对象赋值给变量。加上@Autowired注解，就不用在设置set方法了。
1.  @RequestMapping("/commodity") 对于/commodity的请求，通过注解标签下面的方法进行响应  1.  在controller类方法上面使用 
1.  @Controller 用于标注控制层组件（是一个控制器类）  （在springMVC中使用） 在controller类上面使用
1.  @Controller 负责处理由DispatcherServlet 分发的请求
1.  @Service注解，将自动注册到Spring容器    （在service层使用）
1.  @component是一个通用的注解，可以用于任何bean
1.  @SessionAttributes("name")保存信息，相当于session，在类上使用，向jsp页面和controller类里面传值，在方法里面定义Model model, model.addAttribute("name", username);相当于session.setAttribute("name",value);
1.  @ModelAttribute("name")和@SessionAttributes("name")配合使用，在方法里定义，接收值，相当于session.getAttribute("key");
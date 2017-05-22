1. 该注解有两个属性： value、required；
1. value是页面传过来的参数。可以与string设置变量名不一样。
1. required：是否必须。默认为 true, 表示请求参数中必须包含对应的参数，若不存在，将抛出异常
1. 如何使用@RequestParam？<br>
  public String updateSupplier(@RequestParam(value="supplierID",required=false) String supplierid）<br>
  public String updateSupplier(@RequestParam String supplierID,String supplierName,HttpServletRequest request)
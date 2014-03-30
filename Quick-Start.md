####核心包介绍
s_framework使用了标准的三层架构规范，开发者的二次开发，会一直围绕下面三个包展开:
```
com.hg.ecommerce.action    //Spring MVC Controller 
com.hg.ecommerce.dao.impl    //Data Access Object Implementation
com.hg.ecommerce.service.impl    //Service Implementation
```
`com.hg.ecommerce.action`主要存放Spring MVC的控制器，在控制器中开发者规定路由规则与响应形式，并调用适当的服务类完成主要业务逻辑。
`com.hg.ecommerce.dao.impl`主要存放DAO类，DAO类一般无需二次开发，使用框架提供的API来进行数据库访问操作。
`com.hg.ecommerce.service.impl`主要存放Service类，即服务类。服务类通过DAO类进行数据库访问操作，并在原始数据的基础上，进行加工处理，使得数据适合返回前端框架，服务类将主要被

  
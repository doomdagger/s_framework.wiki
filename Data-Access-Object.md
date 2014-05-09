## **Step1：配置Dao**
1. 创建一个Dao并继承BaseDaoImpl\<T\> T:是对应实体类；
2. 给该Dao添加类注解@Repository("") 参数习惯为该Dao类名，首字母小写；
3. 添加JdbcTemplate实例，并添加注解@Autowired，同时重写getJdbcTemplate方法，添加setJdbcTemplate方法；
4.在该Dao类可以调用getSQL("add")获得SQL文，参数add为SQL文类中的静态常量；
5.在Dao类中调用BaseDaoImpl类中的方法对数据库进行操作。
```java
com.*.*.dao.impl 
@Repository("sysSettingDao")
public class SysSettingDao extends BaseDaoImpl<SysSetting>{
        super("");//参数为SQL文的类名，如果没有SQL文，此处为""即可。
	@Autowired
	private JdbcTemplate jdbcTemplate;
	@Override
	public JdbcTemplate getJdbcTemplate() {
		return jdbcTemplate;
	}
	protected void setJdbcTemplate(JdbcTemplate jdbcTemplate) {
		this.jdbcTemplate = jdbcTemplate;
	}
}
```

## **Step2：service层使用Dao**
1. 给service的实现类(com.*.*.service.impl)添加类注解@Component("")参数依然为类名(首字母小写)
2. 添加你想要的Dao实例，如下面的SysSettingDao，并添加注解@Autowired，无须提供实例的get和set方法
3. 接下来就能在该service实现类中使用这个注入的Dao实例
```java
@Component("sysSettingService")
public class SysSettingServiceImpl implements SysSettingService {

	@Autowired
	private  SysSettingDao sysSettingDao;
	
}
```

# **Dao的用法**
重要的类：BaseDaoImpl  SQLWrapper  ProjectedWrapper
> **BaseDaoImpl** 这里面的方法都是dao直接对单表进行操作的方法



> **SQLWrapper** 作为BaseDaoImpl中的大部分方法的参数，该类主要是生成一个sql语句的转换类，目前只支持对单表进行操作,大致使用方法如下

```java
SQLWrapper.instance().insert().fields().values();
SQLWrapper.instance().delete().where().eq("ID", "1");
SQLWrapper.instance().select().fields("ID").fields("name").where().eq("name", "joe").gt("height", "180");
SQLWrapper.instance().update().set("name", "lihe").set("height", "180");
```

> **ProjectedWrapper** 聚合函数查询工具类，只能结合SQLWrapper中的selectByProjectedWrapper(projectedWrapper)一起使用，如下

```java
SQLWrapper.instance().select(ProjectedWrapper.instance().SUM("money", "t_money")).where().eq("name","joe");
ProjectedWrapper.instance().AVG(field, alias);
ProjectedWrapper.instance().COUNT(field, alias);
...
```
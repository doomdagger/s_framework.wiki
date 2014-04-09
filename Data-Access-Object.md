# **数据库操作对象**
## **Step1：配置Dao**
1. 创建一个Dao并继承BaseDaoImpl\<T\> T:是对应实体类；
2. 给该Dao添加类注解@Repository("") 参数习惯为该Dao类名，首字母小写；
3. 添加JdbcTemplate实例，并添加注解@Autowired，同时重写getJdbcTemplate方法，添加setJdbcTemplate方法
```
com.*.*.dao.impl 
@Repository("sysSettingDao")
public class SysSettingDao extends BaseDaoImpl<SysSetting>{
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
```
@Component("sysSettingService")
public class SysSettingServiceImpl implements SysSettingService {

	@Autowired
	private  SysSettingDao sysSettingDao;
	
}
```

# **Dao的用法**
1. 重要的类：
1. BaseDaoImpl
2. SQLWrapper
3. Projections

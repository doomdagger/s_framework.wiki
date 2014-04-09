# **数据库操作对象**
## **步骤1**
继承BaseDaoImpl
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
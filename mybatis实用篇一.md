Welcome to the GuPao_Static wiki!
1. Mapper在spring管理下其实是单例，为什么可以是一个单例？
    mapper如指的是实体映射xml文件，交由spring管理的组件是bean，scope默认情况下是singleton。
    <bean  id = “accountService”  class = “com.foo.DefaultAccountService”  scope = “singleton” />
2. MyBatis在Spring集成下没有mapper的xml文件会不会报错，为什么？
3. TypeHandler手写
`public interface BaseTypeHandler<T> {

    void setParameter(PreparedStatement V1, int v2, String v3, JDBCType type) throws SQLException;

    T getResult(ResultSet v1, String v2)throws SQLException;

    T getResult(CallableStatement v1,int v2)throws SQLException;
}`
`public class MyTypeHandler implements  BaseTypeHandler {
    @Override
    public void setParameter(PreparedStatement v1, int v2, String parameter, JDBCType type) throws SQLException {
        v1.setString(v2,parameter);
    }

    @Override
    public Object getResult(ResultSet v1, String columnName) throws SQLException {
        return v1.getString(columnName);
    }

    @Override
    public Object getResult(CallableStatement v1, int columnIndex) throws SQLException {
        return v1.getString(columnIndex);
    }
}`
4. 手写Plugin,多个interceptor到底谁先执行？顺序由谁决定的？
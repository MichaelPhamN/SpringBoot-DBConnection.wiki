# Spring Boot Data

## 1. Spring JDBC
### i. What is Spring JDBC?
> JDBC stands for "Java Database Connectivity". It is an API for all Java programs to connect to databases. The JDBC APT is available in two packages:
> core API and standard extension to JDBC API javax.sql which supports connection pooling, transactions, etc.
### ii. What is JdbcTemplate?
> JdbcTemplate is a utility class that simplifies JDBC code, especially code that deals with opening and closing connections, executing statements, and handling resultsets. JdbcTemplate is thread-safe once configured, so multiple threads can access it concurrently without having to worry about data corruption or other thread-safety issues.
### iii. Steps to connect/retrieve/insert/update to the database using JDBC
** **Load the driver** - the driver is loaded with the help of a static method
> Class.forName(drivername)

| Database name             |Driver name                |
|---------------------------|---------------------------|
| Oracle| oracle.jdbc.driver.OracleDriver|
| SQL | com.microsoft.sqlserver.jdbc.SQLServerDriver|
| MySQL| com.mysql.cj.jdbc.Driver|

** **Establish connection**
> Connection con = DriverManager.getConnection(databaseUrl)
> - The DriverManager class is a class for managing JDBC drivers.
> - A connection to the database is established using the static method getConnection(databaseUrl) of the DriverManager class.
> - The database URL takes the following shape jdbc:subprotocol:subname.
> - If any problem occurs during accessing the database, an SQLException is generated, else a Connection object is returned which refers to a connection to a database.

| Database name             |Database Url                |
|---------------------------|---------------------------|
| Oracle| jdbc:oracle:thin:@&lt;HOST&gt;:&lt;PORT&gt;:&lt;SID&gt;|
| SQL | jdbc:microsoft:sqlserver://&lt;HOST&gt;:&lt;PORT&gt;[;DatabaseName=&lt;DB&gt;]|
| MySQL| jdbc:mysql://&lt;HOST&gt;:&lt;PORT&gt;/&lt;DB&gt;|

** **Create statements**
> The connection is used to send SQL statements to the database. Three interfaces are used for sending SQL statements to databases: Statement, PreparedStatement, and CallableStatement.

** **Execute a query and obtain the result**
> - Statement: boolean execute(sql), int executeUpdate(sql), ResultSet executeQuery(sql)
> - PreparedStatement: boolean execute(), int executeUpdate(), ResultSet executeQuery()
> - CallableStatement: boolean execute(), int executeUpdate(), ResultSet executeQuery()
> _**Note:**_ execute is used for CREATE, ALTER, or DROP statements. executeUpdate is used for INSERT, UPDATE, or DELETE statements. executeQuery is used for SELECT statement.

** **Iterate through the results**
| SQL Type             | Java class                | ResultSet method                |   
|---------------------------|---------------------------|---------------------------|
| bit| Boolean | getBoolean() |
| char | String| getString() |
| varchar| String | getString() |
| double| Double| getDouble() |
| float| Double| getDouble() |
| integer| Integer| getInt() |
| real| Double| getFloat() |
| date| java.sql.Date| getDate() |
| time| java.sql.Time| getTime() |
| timestamp| java.sql.TimeStamp| getTimestamp() |

** **Close connection**

---------------------------- Statement Example
```java
@Repository
public class CategoryDaoImpl implements CategoryDao {
    @Autowired
    private DBConfig dbConfig;

    @Override
    public void createCategoryTable() {
        try {
            String sql = "CREATE TABLE IF NOT EXISTS Category(" +
                            "catId INT AUTO_INCREMENT PRIMARY KEY," +
                            "catName VARCHAR(255) NOT NULL" +
                        ")ENGINE=INNODB";
            Statement statement = dbConfig.getConnection().createStatement();
            statement.execute(sql);
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void dropCategoryTable() {
        try {
            String sql = "DROP TABLE IF EXISTS Category";
            Statement statement = dbConfig.getConnection().createStatement();
            statement.execute(sql);
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public int add(String catName) {
        int executedRow = 0;
        try {
            String sql = "INSERT INTO Category(catName) VALUES ('" + catName + "')";
            Statement statement = dbConfig.getConnection().createStatement();
            executedRow = statement.executeUpdate(sql);
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return executedRow;
    }

    @Override
    public int edit(Category category) {
        int executedRow = 0;
        try {
            String sql = "UPDATE Category SET catName = '" + category.getCatName() + "' WHERE catId = " + category.getCatId();
            Statement statement = dbConfig.getConnection().createStatement();
            executedRow = statement.executeUpdate(sql);
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return executedRow;
    }

    @Override
    public Category findById(int id) {
        Category category = null;
        try {
            String sql = "SELECT catId, catName FROM Category WHERE catId = " + id;
            Statement statement = dbConfig.getConnection().createStatement();
            ResultSet rs = statement.executeQuery(sql);
            while (rs.next()) {
                category = new Category();
                category.setCatId(rs.getInt("catId"));
                category.setCatName(rs.getString("catName"));
            }
            rs.close();
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return category;
    }

    @Override
    public List<Category> findAll() {
        List<Category> categories = new ArrayList<>();
        try {
            String sql = "SELECT catId, catName FROM Category";
            Statement statement = dbConfig.getConnection().createStatement();
            ResultSet rs = statement.executeQuery(sql);
            while (rs.next()) {
                Category category = new Category();
                category.setCatId(rs.getInt("catId"));
                category.setCatName(rs.getString("catName"));
                categories.add(category);
            }
            rs.close();
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return categories;
    }

    @Override
    public int delete(int id) {
        int executedRow = 0;
        try {
            String sql = "DELETE FROM Category WHERE catId = " + id;
            Statement statement = dbConfig.getConnection().createStatement();
            executedRow = statement.executeUpdate(sql);
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return executedRow;
    }
}
```
---------------------------- PreparedStatement
```java
@Repository
public class CategoryDaoImpl implements CategoryDao {
    @Autowired
    private DBConfig dbConfig;

    @Override
    public void createCategoryTable() {
        try {
            String sql = "CREATE TABLE IF NOT EXISTS Category(" +
                            "catId INT AUTO_INCREMENT PRIMARY KEY," +
                            "catName VARCHAR(255) NOT NULL" +
                        ")ENGINE=INNODB";
            PreparedStatement preparedStatement = dbConfig.getConnection().prepareStatement(sql);
            preparedStatement.execute();
            preparedStatement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void dropCategoryTable() {
        try {
            String sql = "DROP TABLE IF EXISTS Category";
            PreparedStatement preparedStatement = dbConfig.getConnection().prepareStatement(sql);
            preparedStatement.execute();
            preparedStatement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public int add(String catName) {
        int executedRow = 0;
        try {
            String sql = "INSERT INTO Category(catName) VALUES (?)";
            PreparedStatement preparedStatement = dbConfig.getConnection().prepareStatement(sql);
            preparedStatement.setString(1, catName);
            executedRow = preparedStatement.executeUpdate();
            preparedStatement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return executedRow;
    }

    @Override
    public int edit(Category category) {
        int executedRow = 0;
        try {
            String sql = "UPDATE Category SET catName = ? WHERE catId = ?";
            PreparedStatement preparedStatement = dbConfig.getConnection().prepareStatement(sql);
            preparedStatement.setString(1, category.getCatName());
            preparedStatement.setInt(2, category.getCatId());
            executedRow = preparedStatement.executeUpdate();
            preparedStatement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return executedRow;
    }

    @Override
    public Category findById(int id) {
        Category category = null;
        try {
            String sql = "SELECT catId, catName FROM Category WHERE catId = ?";
            PreparedStatement preparedStatement = dbConfig.getConnection().prepareStatement(sql);
            preparedStatement.setInt(1, id);
            ResultSet rs = preparedStatement.executeQuery();
            while (rs.next()) {
                category = new Category();
                category.setCatId(rs.getInt("catId"));
                category.setCatName(rs.getString("catName"));
            }
            rs.close();
            preparedStatement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return category;
    }

    @Override
    public List<Category> findAll() {
        List<Category> categories = new ArrayList<>();
        try {
            String sql = "SELECT catId, catName FROM Category";
            PreparedStatement preparedStatement = dbConfig.getConnection().prepareStatement(sql);
            ResultSet rs = preparedStatement.executeQuery();
            while (rs.next()) {
                Category category = new Category();
                category.setCatId(rs.getInt("catId"));
                category.setCatName(rs.getString("catName"));
                categories.add(category);
            }
            rs.close();
            preparedStatement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return categories;
    }

    @Override
    public int delete(int id) {
        int executedRow = 0;
        try {
            String sql = "DELETE FROM Category WHERE catId = ?";
            PreparedStatement preparedStatement = dbConfig.getConnection().prepareStatement(sql);
            preparedStatement.setInt(1, id);
            executedRow = preparedStatement.executeUpdate();
            preparedStatement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return executedRow;
    }
}
```
---------------------------- CallableStatement
```java
@Repository
public class CategoryDaoImpl implements CategoryDao {
    @Autowired
    private DBConfig dbConfig;

    @Override
    public void createCategoryTable() {
        try {
            String sql = "CREATE TABLE IF NOT EXISTS Category(" +
                            "catId INT AUTO_INCREMENT PRIMARY KEY," +
                            "catName VARCHAR(255) NOT NULL" +
                        ")ENGINE=INNODB";
            Statement statement = dbConfig.getConnection().createStatement();
            statement.execute(sql);
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void dropCategoryTable() {
        try {
            String sql = "DROP TABLE IF EXISTS Category";
            Statement statement = dbConfig.getConnection().createStatement();
            statement.execute(sql);
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void createAddCategoryProcedure() {
        try {
            String sql = "CREATE PROCEDURE addCategory(" +
                    "IN name VARCHAR(255), OUT result INTEGER)" +
                    "BEGIN " +
                    "DECLARE EXIT HANDLER FOR SQLEXCEPTION SET result = -1;" +
                    "INSERT INTO Category(catName) VALUES (name);" +
                    "SELECT LAST_INSERT_ID() INTO result;" +
                    "END";
            Statement statement = dbConfig.getConnection().createStatement();
            statement.execute(sql);
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public int add(String catName) {
        int executedRow = -1;
        try {
            CallableStatement callableStatement = dbConfig.getConnection().prepareCall("{call addCategory(?,?)}");
            callableStatement.setString(1, catName);
            callableStatement.registerOutParameter(2, Types.INTEGER);
            callableStatement.executeUpdate();
            executedRow = callableStatement.getInt(2);
            callableStatement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return executedRow;
    }

    @Override
    public void createEditCategoryProcedure() {
        try {
            String sql = "CREATE PROCEDURE editCategory(" +
                    "IN id INTEGER, IN name VARCHAR(255), OUT result INTEGER)" +
                    "BEGIN " +
                    "DECLARE EXIT HANDLER FOR SQLEXCEPTION SET result = 0;" +
                    "UPDATE Category SET catName = name WHERE catId = id; " +
                    "SELECT ROW_COUNT() INTO result;" +
                    "END";
            Statement statement = dbConfig.getConnection().createStatement();
            statement.execute(sql);
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public int edit(Category category) {
        int executedRow = 0;
        try {
            CallableStatement callableStatement = dbConfig.getConnection().prepareCall("{call editCategory(?,?,?)}");
            callableStatement.setInt(1, category.getCatId());
            callableStatement.setString(2, category.getCatName());
            callableStatement.registerOutParameter(3, Types.INTEGER);
            callableStatement.executeUpdate();
            executedRow = callableStatement.getInt(3);
            callableStatement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return executedRow;
    }

    @Override
    public void createFindByIdCategoryProcedure() {
        try {
            String sql = "CREATE PROCEDURE findByIdCategory(" +
                    "IN id INTEGER, OUT cat_id INTEGER, OUT cat_name VARCHAR(255))" +
                    "BEGIN " +
                    "SELECT catId, catName INTO cat_id, cat_name FROM Category WHERE catId = id;" +
                    "END";
            Statement statement = dbConfig.getConnection().createStatement();
            statement.execute(sql);
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public Category findById(int id) {
        Category category = null;
        try {
            CallableStatement callableStatement = dbConfig.getConnection().prepareCall("{call findByIdCategory(?,?,?)}");
            callableStatement.setInt(1, id);
            callableStatement.registerOutParameter(2, Types.INTEGER);
            callableStatement.registerOutParameter(3, Types.VARCHAR);
            callableStatement.executeQuery();
            if(callableStatement.getInt(2) != 0 && callableStatement.getString(3) != null) {
                category = new Category(callableStatement.getInt(2), callableStatement.getString(3));
            }
            callableStatement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return category;
    }

    @Override
    public void createFindAllCategoriesProcedure() {
        try {
            String sql = "CREATE PROCEDURE findAllCategories()" +
                    "BEGIN " +
                    "SELECT catId, catName FROM Category;" +
                    "END";
            Statement statement = dbConfig.getConnection().createStatement();
            statement.execute(sql);
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public List<Category> findAll() {
        List<Category> categories = new ArrayList<>();
        try {
            CallableStatement callableStatement = dbConfig.getConnection().prepareCall("{call findAllCategories()}");
            ResultSet result = callableStatement.executeQuery();
            while(result.next()) {
                Category category = new Category();
                category.setCatId(result.getInt(1));
                category.setCatName(result.getString(2));
                categories.add(category);
            }
            result.close();
            callableStatement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return categories;
    }

    @Override
    public void createDeleteCategoryProcedure() {
        try {
            String sql = "CREATE PROCEDURE deleteCategory(" +
                    "IN id INTEGER, OUT result INTEGER)" +
                    "BEGIN " +
                    "DECLARE EXIT HANDLER FOR SQLEXCEPTION SET result = 0;" +
                    "DELETE FROM Category WHERE catId = id; " +
                    "SELECT ROW_COUNT() INTO result;" +
                    "END";
            Statement statement = dbConfig.getConnection().createStatement();
            statement.execute(sql);
            statement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public int delete(int id) {
        int executedRow = 0;
        try {
            CallableStatement callableStatement = dbConfig.getConnection().prepareCall("{call deleteCategory(?)}");
            callableStatement.setInt(1, id);
            executedRow = callableStatement.executeUpdate();
            callableStatement.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return executedRow;
    }
}
```
### v. Spring JDBC JdbcTemplate
## 2. Spring Hibernate
## 3. Spring JPA

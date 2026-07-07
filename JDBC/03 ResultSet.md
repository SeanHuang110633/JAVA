# 基本介紹
![[Pasted image 20240210210040.png]]
# 基本操作
```java
public class Jdbc01 {  
public static void main(String[] args) throws IOException {  
	Properties properties = new Properties();  
	properties.load(new FileInputStream("src\\properties.properties"));  
	String url = properties.getProperty("url");  
	String username = properties.getProperty("username");  
	String password = properties.getProperty("password");  
	  
	try (Connection conn = DriverManager.getConnection(url, username, password);  
	Statement stmt = conn.createStatement()) {  
		//query語句
		String sql = "SELECT * FROM Teacher ";  
		ResultSet resultSet = stmt.executeQuery(sql);  
		while (resultSet.next()){
		// 類似迭代器  
		String t_id = resultSet.getString(1);  
		String t_name = resultSet.getString(2);  
		System.out.println(t_id + "\t" + t_name);  
			}  
			
		System.out.println("finish");  
	  
		} catch (SQLException e) {  
		e.printStackTrace();  
		}  
	}  
}
```
# 底層結構
![[Pasted image 20240210215608.png]]
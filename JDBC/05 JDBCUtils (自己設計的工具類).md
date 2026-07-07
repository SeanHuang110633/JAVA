# 為何要用：減少代碼冗餘
![[Pasted image 20240210231317.png]]
![[Pasted image 20240210231329.png]]
**如何設計**
1. ![[Pasted image 20240210235237.png]]
2. ![[Pasted image 20240211000548.png]]
3. ![[Pasted image 20240211000827.png]]
4. ![[Pasted image 20240211000845.png]]
	```java
	public static void close(ResultSet resultSet, Statement statement, Connection conn){  
		try {  
			if(resultSet != null){  
				resultSet.close();  
			}  
		  
			if(statement != null){  
				statement.close();  
			}  
			  
			if(conn != null){  
				conn.close();  
			}  
		}catch (Exception e){  
			throw new RuntimeException(e);  
		}
	}
	```
# 實際運用
```java
public class JdbcUtils_use {  
	public static void main(String[] args) {  
		Connection connection = null;  
		PreparedStatement preparedStatement = null;  
		ResultSet resultSet = null;  
		String sql = "SELECT * FROM Teacher WHERE t_id = ?";  
		try {  
			connection = JdbcUtils.connection();  
			preparedStatement = connection.prepareStatement(sql);  
			preparedStatement.setString(1, "08");  
			resultSet = preparedStatement.executeQuery();  
			while (resultSet.next()) {  
			String t_id = resultSet.getString(1);  
			String t_name = resultSet.getString(2);  
			System.out.println(t_id + "\t" + t_name);  
			}  
		} catch (SQLException e) {  
			throw new RuntimeException(e);  
		} finally {  
			JdbcUtils.close(resultSet, preparedStatement, connection);  
		}  
	}  
}
```
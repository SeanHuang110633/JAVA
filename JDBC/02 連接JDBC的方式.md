# 我自己的
剛好老韓後面有講到
![[Pasted image 20240210154918.png]]
chatGPT也建議
```java
try {
    Class.forName("com.mysql.cj.jdbc.Driver");
} catch (ClassNotFoundException e) {
    e.printStackTrace();
    return;
}
```

```java
import java.sql.Connection;  
import java.sql.DriverManager;  
import java.sql.SQLException;  
import java.sql.Statement;  
  
public class Jdbc01 {  
public static void main(String[] args) {  
	String url = "jdbc:mysql://localhost:3306/practice";  
	String username = "root"; // 替換成你的 MySQL 用戶名  
	String password = "Sean+110633"; // 替換成你的 MySQL 密碼  
  
	try (Connection conn = DriverManager.getConnection(url, username, password);  
	Statement stmt = conn.createStatement()) {  
	String sql = "INSERT INTO Teacher VALUES ('04', '黃六')";  
	int rows = stmt.executeUpdate(sql);  
	System.out.println(rows > 0 ? "success" : "failed");  
  
	} catch (SQLException e) {  
		e.printStackTrace();  
		}  
	}  
}
```
# 韓老師的五種
1. 不太靈活
	![[Pasted image 20240210152928.png]]
2. 使用反射:增加靈活性，未來如果需要替換forname中的內容，可以用配置文件替換。
	![[Pasted image 20240210153154.png]]
3. 使用DriverManager
	![[Pasted image 20240210154152.png]]
4. 推薦：最簡潔，底層優化在加載driver類時直接註冊!
	![[Pasted image 20240210154543.png]]
	 **Driver類有以下靜態代碼**
	![[Pasted image 20240210154603.png]]
	+ 小知識
	![[Pasted image 20240929154231.png]]
1. 通過配置文件更靈活
	![[Pasted image 20240210155226.png]]

# Driver和DriverManager的區別
在 JDBC 中，使用 `Driver` 類和 `DriverManager` 類來連接到 MySQL 數據庫的方法有一些關鍵差異，這些差異主要與它們如何管理驅動和連接有關。
### 1. 直接使用 `Driver` 類
當直接使用 `Driver` 類來建立數據庫連接時，你會實例化特定的數據庫驅動（如 MySQL 的 `com.mysql.jdbc.Driver`），然後直接通過這個實例來建立連接。
```java
Driver driver = new com.mysql.jdbc.Driver();
Properties properties = new Properties();
properties.put("user", "username");
properties.put("password", "password");
Connection connection = driver.connect("jdbc:mysql://localhost:3306/mydb", properties);
```
這種方法需要你明確指定使用哪個驅動類，這在某些情況下可能會限制代碼的泛用性和可移植性。

### 2. 使用 `DriverManager` 類

另一方面，使用 `DriverManager` 類來建立連接是 JDBC 中更常見的做法。這種方法不需要直接實例化驅動類，而是通過驅動管理器來自動選擇合適的驅動。

```java
Connection connection = DriverManager.getConnection("jdbc:mysql://localhost:3306/mydb", "username", "password");
```

在這種情況下，JDBC 服務提供者接口（SPI）會自動加載可用的驅動類。這意味著只要驅動的 JAR 文件在類路徑上，就不需要在代碼中明確指定使用哪個驅動。

### 主要區別

- **可移植性**：使用 `DriverManager` 更具可移植性，因為它可以與多種驅動一起使用，而不需要更改代碼。
- **簡潔性**：`DriverManager` 的方法通常更簡潔，因為它減少了代碼中的啟動設置。
- **自動驅動加載**：自從 JDBC 4.0 以來，驅動會自動被加載，這使得使用 `DriverManager` 變得更加方便。

### 哪個更好？

通常情況下，推薦使用 `DriverManager`，因為它提供了更簡潔、更可移植的代碼。直接使用 `Driver` 類的方法在現代 JDBC 程式設計中比較少見，主要用於需要對驅動進行更細粒度控制的特殊情況。

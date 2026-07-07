# 問題
![[Pasted image 20240929195928.png]]

# 示意圖
![[Pasted image 20240211205213.png]]
這樣就可以把連階斷開了，等於表資料封裝到ArrayList<>中
![[Pasted image 20240211205247.png]]
# 手動封裝：
+ 建立一個Actor類
+ 建立一個ArrayList存放Actor對象
+ 然後手動封裝如下，之後斷開連結就可以繼續用了![[Pasted image 20240211211133.png]]

# Apache  Commons DbUtils
Apache Commons DbUtils 是 Apache 軟件基金會提供的一個 JDBC 助手庫，目的是簡化 JDBC 的使用，並減少寫 JDBC 代碼時的常見錯誤。它是一個輕量級的、不依賴於其他庫的工具，被廣泛用於處理數據庫查詢和更新操作。
1. **簡化錯誤處理**：自動處理 JDBC 資源的開啟和關閉，減少錯誤和泄漏的可能性。在使用 DbUtils 時，你不需要手動關閉連接、語句和結果集。
2. **ResultSet 處理**：提供 `ResultSetHandler` 接口和多個實現，用於將 `ResultSet` 轉換成不同類型的對象，例如 List、Map 或 JavaBean。這使得從數據庫讀取數據並將其轉換成應用程序數據結構變得更加容易。
3. **查詢執行**：DbUtils 提供了 `QueryRunner` 類，它簡化了 SQL 查詢的執行。你可以使用它來執行查詢、更新或插入操作，並且可以方便地處理查詢結果。
4. **參數化查詢**：支持參數化查詢，這有助於防止 SQL 注入攻擊。
5. **不依賴於數據庫**：DbUtils 不依賴於特定的數據庫或 JDBC 驅動，所以你可以在不同的數據庫環境中使用它。
![[Pasted image 20240211215237.png]]
### **實際操作**
+ BeanListHandler<>()是使用反射機制取得Actor對象的結構，這樣才知道Actor的結構，才能封裝resultSet
![[Pasted image 20240211215211.png]]
也可以在底層源碼看到，沒有很複雜
![[Pasted image 20240929203352.png]]
```java
public class DbUtilsExample {

    public static void main(String[] args) {
        // 數據庫連接設置
        String url = "jdbc:mysql://localhost:3306/yourdatabase";
        String username = "yourusername";
        String password = "yourpassword";

        try {
            // 建立數據庫連接
            Connection connection = DriverManager.getConnection(url, username, password);

            // 創建 QueryRunner
            QueryRunner runner = new QueryRunner();

            // 執行 SQL 查詢並獲取結果
            List<User> users = runner.query(connection, "SELECT * FROM users", new BeanListHandler<>(User.class));

            // 輸出查詢結果
            for (User user : users) {
                System.out.println(user);
            }

            // 關閉連接
            connection.close();

        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    // 假設 User 是一個符合 JavaBean 標準的類，與 users 表的結構對應
    public static class User {
        private int id;
        private String name;
        private String email;

        // Getter 和 Setter 方法
        // toString 方法用於輸出顯示
        // 省略具體實現...
    }
}
```
**查詢單行多列數據**
+ BeanListHandler ->BeanHandler，後面那個4就是填入佔位符的；舉例：登入一個使用者，只返回一個使用者
![[Pasted image 20240211222007.png]]
**查詢單行單列數據**
![[Pasted image 20240211222335.png]]
**操作INSERT、UPDATE、DELETE**
![[Pasted image 20240211222759.png]]
### **底層源碼**
![[Pasted image 20240211221519.png]]
+ 這邊就是關閉，不用我們自己關
![[Pasted image 20240211221558.png]]
### **SQL和JAVA數據類型的的對映關係**
![[Pasted image 20240211223138.png]]
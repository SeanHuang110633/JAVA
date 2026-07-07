# 為甚麼要用DAO
![[Pasted image 20240211225226.png]]
+ Basic DAO（Data Access Object）是一種設計模式，用於抽象和封裝對數據庫的所有訪問操作。
+ DAO 為應用程序提供了一個簡單、一致的接口來訪問數據庫資源，無需應用程序直接處理 SQL 語句或數據庫連接的細節。
+ Basic DAO 的核心思想是將數據庫操作（如查詢、插入、更新、刪除）從應用程序的業務邏輯中分離出來。
1. **解耦**：將數據庫訪問代碼與業務邏輯分離，提高代碼的可維護性和可重用性。
2. **易於更改數據庫實現**：如果未來需要更改數據庫實現或切換到不同的數據庫系統，只需修改 DAO 實現，而無需更改業務邏輯代碼。
3. **簡化數據庫操作**：DAO 提供了一個簡單的接口，使得開發者可以更容易地進行數據庫操作，而不需要了解複雜的 SQL 語句。
一個基本的 DAO 通常包含以下部分：
- **接口（Interface）**：定義了數據庫操作的標準方法，例如 `add`、`delete`、`update` 和 `find`。
- **實現類（Implementation Class）**：實現了 DAO 接口的具體方法。這個類包含了實際的 JDBC 代碼，用於與數據庫交互。
- **模型類（Model Class）**：代表數據庫中的數據結構，通常是一個符合 JavaBean 標準的類，其屬性與數據庫表的列相對應。
- **數據源（DataSource）**：DAO 使用數據源來獲取數據庫連接。在一些情況下，可以使用連接池來優化性能。
    
以下是一個簡單的 DAO 接口示例：
```java
public interface UserDAO {
    void addUser(User user);
    void deleteUser(int userId);
    User getUser(int userId);
    void updateUser(User user);
    List<User> getAllUsers();
}
```
在這個示例中，`User` 是一個模型類，而 `UserDAO` 是一個接口，定義了與用戶相關的數據庫操作。DAO 的實現類則會具體實現這些方法。
總之，Basic DAO 是一種常用的設計模式，用於將數據庫操作邏輯從應用程序的其他部分中分離出來，從而提高代碼的結構性和維護性。
# DAO 示意圖
根據想要操作的表使用對應的DAO進行增刪改查，每個表會有對應的Bean，就是Domain，每個DAO會有一些更用的項目，提出來當作BasicDAO
![[Pasted image 20240211231151.png]]
![[Pasted image 20240211230728.png]]
![[Pasted image 20240211230744.png]]
# 建構DAO
1. BasicDAO
	建立UPDAT功能(其他INSERT、DELETE就一樣)
	![[Pasted image 20240211232345.png]]
	建立查詢功能(其他單行單列查詢就類推)
	![[Pasted image 20240211232559.png]]
	![[Pasted image 20240211232656.png]]
2. **子DAO**
	![[Pasted image 20240211233553.png]]
	![[Pasted image 20240211233619.png]]
	![[Pasted image 20240211233646.png]]
	
	
當然可以。InetAddress 類是 Java 網絡編程中用於表示 IP 地址的類。它提供了許多有用的方法來處理主機名和 IP 地址。以下是一些常用方法及相關程式碼：

1. 獲取本地主機的 InetAddress 對象：

```java
InetAddress localHost = InetAddress.getLocalHost();
System.out.println("本地主機名：" + localHost.getHostName());
System.out.println("本地 IP 地址：" + localHost.getHostAddress());
```

2. 通過主機名獲取 InetAddress 對象：

```java
InetAddress address = InetAddress.getByName("www.example.com");
System.out.println("IP 地址：" + address.getHostAddress());
```

3. 獲取所有相關的 IP 地址：

```java
InetAddress[] addresses = InetAddress.getAllByName("www.google.com");
for (InetAddress addr : addresses) {
    System.out.println("IP 地址：" + addr.getHostAddress());
}
```

4. 檢查是否可達：

```java
InetAddress address = InetAddress.getByName("www.example.com");
boolean reachable = address.isReachable(5000); // 超時設置為 5 秒
System.out.println("是否可達：" + reachable);
```

5. 檢查是否是環回地址：

```java
InetAddress address = InetAddress.getByName("127.0.0.1");
System.out.println("是否是環回地址：" + address.isLoopbackAddress());
```

關於 InetAddress 類在實際開發中的使用頻率：

1. 網絡應用開發：
   在開發需要網絡通信的應用時，InetAddress 類是非常有用的。例如，在建立 Socket 連接、進行 DNS 查詢或者處理 IP 地址時，都會用到這個類。

2. 系統工具開發：
   如果你正在開發網絡診斷工具、監控工具或者需要處理網絡配置的應用，InetAddress 類會經常被使用。

3. 服務器應用：
   在開發服務器應用時，可能需要獲取客戶端的 IP 地址或者處理多個網絡接口，這時 InetAddress 類就會派上用場。

4. 一般應用開發：
   對於不涉及複雜網絡操作的一般應用開發，InetAddress 類的使用可能相對較少。

5. 雲計算和分佈式系統：
   在開發雲服務或分佈式系統時，可能需要處理大量的 IP 地址和主機名，InetAddress 類在這種場景下會被頻繁使用。

總的來說，InetAddress 類在網絡編程和需要處理 IP 地址的場景中是非常常用的。但對於不直接涉及網絡操作的應用開發，其使用頻率可能較低。無論如何，了解和掌握 InetAddress 類的使用對於 Java 開發者來說都是很有價值的，因為它是 Java 網絡編程的基礎之一。
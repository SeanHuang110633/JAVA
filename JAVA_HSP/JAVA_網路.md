---
aliases: Java,HSP,Internet
---

# ==基本概念==
## 網路通訊
![[Pasted image 20231231130051.png]]
![[Pasted image 20231231130308.png]]
## IP地址
![[Pasted image 20231231131358.png]]
![[Pasted image 20231231132206.png]]
## 域名
![[Pasted image 20231231132516.png]]

## 端口
![[Pasted image 20231231133632.png]]
+ 2的16次方個端口已經很夠用，不會一台主機跑6萬多個服務，會掛掉。
+ 坦克大戰這種單機程序不用端口
![[Pasted image 20231231133618.png]]
## 通訊協定
![[Pasted image 20231231140659.png]]
![[Pasted image 20231231140554.png]]
![[Pasted image 20231231140615.png]]
![[Pasted image 20231231141211.png]]
+ OSI模型只是理論，不用理他
+ 傳輸層雖然叫TCP層但裡面不只包含TCP。EX:川菜有很多，因為回鍋肉有名所以拿出來當店名
### TCP & UDP
![[Pasted image 20231231142042.png]]
#### TCP（傳輸控制協議）
1. **連接導向**：TCP 是基於連接的協議。這意味著在數據傳輸開始之前，必須先建立一個連接（通過三次握手過程）。
2. **可靠性**：TCP 提供可靠的數據傳輸。它確保數據包的順序，並且會對丟失或損壞的包進行重傳。
3. **流量控制和擁塞控制**：TCP 通過流量控制（使用窗口大小）和擁塞控制機制來避免網絡擁塞。
4. **點對點通信**：TCP 提供兩個終端之間的點對點通信。
5. **較高開銷**：由於可靠性、連接管理和控制機制，TCP 在頭部開銷和資源消耗方面相對較高。
6. **應用場景**：適用於要求高可靠性的應用，如網頁瀏覽、文件傳輸、電子郵件等。
	```java
	//server
	public static void main(String[] args) throws IOException {  
	ServerSocket server = new ServerSocket(9999);  
	System.out.println("listening....");  
	Socket socket = server.accept();  
	System.out.println("get request");  
	  
	InputStream inputStream = socket.getInputStream();  
	BufferedReader br = new BufferedReader(new InputStreamReader(inputStream));  
	String line = br.readLine();  
	System.out.println(line);  
	System.out.println("succeed");  
	  
	System.out.println("server is outputting");  
	OutputStream outputStream = socket.getOutputStream();  
	BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(outputStream));  
	bw.write("我是server,我很好?");  
	bw.newLine();  
	bw.flush();  
	  
	bw.close();  
	br.close();  
	socket.close();  
	server.close();  
	}
//client
public static void main(String[] args) throws IOException {  
	Socket socket = new Socket(InetAddress.getLocalHost(), 9999);  
	OutputStream outputStream = socket.getOutputStream();  
	BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(outputStream));  
	bw.write("你好嗎?");  
	bw.newLine();  
	bw.flush();  
	System.out.println("sent a message");  
	  
	InputStream inputStream = socket.getInputStream();  
	BufferedReader br = new BufferedReader(new InputStreamReader(inputStream));  
	String line = br.readLine();  
	System.out.println(line);  
	  
	  
	bw.close();  
	br.close();  
	socket.close();  
	System.out.println("close all the shits");  
}
```
#### UDP（用戶數據報協議）
1. **無連接**：UDP 是無連接的協議。數據包可以在沒有先前設置連接的情況下發送。
2. **不可靠性**：UDP 不保證數據包的順序、完整性或重傳。丟失的包不會被重新傳輸。
3. **低開銷**：UDP 頭部開銷小，處理速度快。它不進行流量控制或擁塞控制。
4. **一對一、一對多、多對一和多對多通信**：UDP 支持廣播和多播傳輸。
5. **應用場景**：適用於對傳輸速度要求高、容忍丟包的應用，如視頻會議、在線遊戲和語音傳輸。
	![[Pasted image 20240103210024.png]]
	![[Pasted image 20240103210147.png]]
	![[Pasted image 20240103214428.png]]
	![[Pasted image 20240103223805.png]]
#### 差異總結

- **連接**：TCP 是連接導向的；UDP 是無連接的。
- **可靠性**：TCP 提供可靠傳輸；UDP 則不保證。
- **頭部開銷**：TCP 頭部開銷較大；UDP 頭部開銷小。
- **速度**：TCP 相對較慢（由於建立連接和確認過程）；UDP 傳輸速度快。
- **數據流**：TCP 確保順序和完整性；UDP 傳輸的數據可以是不連續的或不完整的。
- **用途**：TCP 適用於要求高可靠性的應用；UDP 適用於要求高速且可以容忍一定丟包
# InetAddress
```JAVA
public static void main(String[] args) throws Exception {  
InetAddress localhost = InetAddress.getLocalHost();  
System.out.println(localhost); // LAPTOP-MUO66KK7/172.20.10.2  
  
InetAddress name = InetAddress.getByName("LAPTOP-MUO66KK7");  
System.out.println(name); // LAPTOP-MUO66KK7/172.20.10.2  
  
InetAddress google = InetAddress.getByName("www.google.com");  
System.out.println(google); // www.google.com/172.217.160.100  
  
String hostAddress = localhost.getHostAddress();  
System.out.println(hostAddress); // 172.20.10.2  
  
String googleName = google.getHostName();  
System.out.println(googleName); // www.google.com  
}
```
# Socket
### 基本概念
在網路通訊中，Socket 扮演著極其關鍵的角色。它是應用層與傳輸層之間的一個抽象層，使應用程式可以透過標準的方式交換數據。具體來說，Socket 的功能包括以下幾點：
1. **數據交換的端點**：Socket 是網路上運行的兩個程式之間通訊的端點。每個 Socket 都有對應的 IP 地址和端口號，確保數據準確地從一個特定的源傳輸到特定的目的地。
2. **通訊的橋樑**：Socket 提供了一種機制，使得不同主機上運行的程式可以通過網絡進行數據交換。它作為應用程式和網絡協議棧之間的中間層，協助處理網絡通訊的細節。
3. **支持不同的協議**：Sockets 可以支持不同的傳輸協議，最常見的是 TCP (傳輸控制協議) 和 UDP (用戶數據報協議)。TCP Socket 提供可靠的、面向連接的通訊，而 UDP Socket 提供快速的、無連接的服務。
4. **雙向通訊**：Sockets 允許雙向通訊，也就是說，數據可以在同一連接中同時進行發送和接收。
5. **多種形式的通訊**：Sockets 支持一對一的通訊（點對點）、一對多通訊（廣播）和多對多通訊（多播）。
6. **程序間的接口**：在應用層，Sockets 作為程序間通訊的接口。開發者不需要深入了解下層網絡協議的細節，只需透過 Socket API 就能實現網絡通訊。
總的來說，Socket 是實現網絡通訊的基礎，允許不同設備上的應用程式透過網絡進行數據交換。透過使用 Sockets，開發者可以輕鬆實現網絡應用程序，如網頁服務器、聊天應用等。
![[Pasted image 20231231145952.png]]
![[Pasted image 20231231150740.png]]
==Socket的連接數是有限的，用完一定要關閉 close()。==
### 實作案例_1
+ 編寫一個服務端如下，執行時，程序會停在serverSocket.accept()，如果沒有請求過來就不會繼續；ServerSocket可以返回多個Socket。
	![[Pasted image 20231231153801.png]]
+ 編寫一個客戶端，執行後服務端會accept到，然後就會往下執行
	![[Pasted image 20231231153952.png]]
+ 連接到服務段後就可以輸出數據了
	![[Pasted image 20231231154146.png]]
+ 服務端獲取數據 
	![[Pasted image 20231231154255.png]]
### 實作案例_2
+ server端代碼
```java
public class Server02 {  
	public static void main(String[] args) throws IOException {  
		ServerSocket server = new ServerSocket(9999);  
		System.out.println("listening....");  
		Socket socket = server.accept();  
		System.out.println("get request");  
  
		InputStream inputStream = socket.getInputStream();  
		byte[] buf =new byte[1024];  
		int readLen;  
		while((readLen=inputStream.read(buf)) != -1 ){  
			System.out.println(new String(buf,0,readLen));  
		};  
		  
		OutputStream outputStream = socket.getOutputStream();  
		outputStream.write("我很好".getBytes(StandardCharsets.UTF_8));  
		socket.shutdownOutput();  //這個一定要寫，不然接收方不知道結束沒會一直等待
		  
		outputStream.close();  
		inputStream.close();  
		socket.close();  
		server.close();  
	}  
}
```
+ client端代碼
```java
public class Client02 {  
	public static void main(String[] args) throws IOException {  
		Socket socket = new Socket(InetAddress.getLocalHost(), 9999);  
		OutputStream outputStream = socket.getOutputStream();  
		outputStream.write("你好嗎".getBytes(StandardCharsets.UTF_8));  
		System.out.println("送出數據");  
		socket.shutdownOutput();  //這個一定要寫，不然接收方不知道結束沒會一直等待
	  
		InputStream inputStream = socket.getInputStream();  
		byte[] buf = new byte[1024];  
		int readLen ;  
		while ((readLen = inputStream.read(buf)) != -1){  
			System.out.println(new String(buf,0,readLen));  
		}  
	  
		outputStream.close();  
		inputStream.close();  
		socket.close();  
		System.out.println("close all the shits");  
	}  
}
```
# Intstat 指令
`netstat`（網絡統計）是一個非常有用的網絡工具，它可以在Unix、Linux、MacOS以及Windows等作業系統上運行。這個指令主要用於顯示網絡連接、路由表、接口統計、masquerade連接以及多播成員資訊。
在開發實務中，`netstat`可以用於以下幾個方面：
1. **檢查開放的端口**：可以用來查看系統上哪些端口是開放的，幫助開發者了解哪些應用程序正在監聽或等待網絡連接。
2. **監控網絡連接**：透過`netstat`，開發者可以查看到當前的網絡連接狀態，包括連接的遠程地址和狀態（例如，ESTABLISHED、LISTENING等）。
3. **網絡故障排查**：當網絡連接或應用程序出現問題時，`netstat`可以用來快速確定問題所在，例如某個端口被占用或者連接數量過多。
4. **安全檢查**：透過檢查開放的端口和當前的連接，開發者可以識別不尋常的網絡活動，進而發現可能的安全漏洞或未經授權的連接。
5. **性能監測**：`netstat`可以用來監測網絡的性能，例如監測某個服務的連接數量，幫助確定是否需要調整配置以應對高負載情況。
    

總結來說，`netstat`是一個強大的工具，可以幫助開發者監控和診斷網絡相關的問題。在Java開發中，雖然`netstat`不是直接用於寫代碼，但它在設置和調試網絡應用程序時非常有用。

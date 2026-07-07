補充知識
+ [[反射影響性能但為何框架愛用&setAccessible(true)的影響]]
---
# 需求引入
如果在配置文件中給一個classfullpath=com.hspedu.cat
要怎麼創建這個對象
![[Pasted image 20240313223349.png]]
答案是傳統方法除直接去new一個cat，不然沒辦法，上面的代碼已顯示無法。以下提供反射的實踐
![[Pasted image 20240313225552.png]]
![[Pasted image 20240313225633.png]]
可以改個配置文件就使用不同功能
# 基本介紹
Java 中的反射機制（Reflection）主要是用來在運行時動態地存取、修改和調用類別、方法、屬性等資訊。它能夠讓程式在運行時檢查或修改其行為。具體來說，反射機制解決了以下幾類問題：
1. **動態創建對象**：通過反射，可以在運行時動態地創建任何類的對象，即使在編譯時不知道類的具體類型。
2. **獲取和設置屬性**：反射允許程式動態地存取和修改一個對象的屬性，即使這些屬性在編譯時是未知的。
3. **調用方法**：可以使用反射來動態地調用對象的任何方法，而不需要在編譯時確定方法。
4. **動態代理**：反射常被用於實現動態代理（Dynamic Proxy），從而在運行時創建代理類和代理實例，用於各種用途，如攔截調用、修改行為等。
5. **框架開發**：許多流行的Java框架（如Spring和Hibernate）廣泛使用反射來實現依賴注入（Dependency Injection）、面向切面編程（AOP）等功能。
6. **插件和擴展性**：反射允許應用程序在運行時加載、探測和使用第三方擴展或插件，從而提高了應用程序的擴展性和靈活性。
然而，使用反射也有一些**缺點，如性能開銷較大、安全風險和可維護性問題。因此，在需要動態特性時才推薦使用反射，並且要謹慎使用**。
![[Pasted image 20240313230046.png]]
![[Pasted image 20240929111810.png]]
# 原理圖
+ 第二個和第三個都 是堆(heap)，字節碼文件透過類加載器加載到heap
+ 面試很喜歡問類加載器
+ 下圖中的兩個紅圈只是說明一者為JVM的底層機制，一者是工作中會用到的東西。
![[Pasted image 20240313230429.png]]
相關知識點：物件創建過程流程圖
# 相關的類
![[Pasted image 20240127162617.png]]
演示Field和Constructor
+ getField不能得到私有屬性
![[Pasted image 20240127163405.png]]
```java
public class Cat {  
	// 如果是private就不能獲得
	public String name = "SEE";  
	  
	public Cat() {  
	}  
	  
	public Cat(String name) {  
	this.name = name;  
	}  
	  
	public void Sprint(){  
	System.out.println("I am a sprinter");  
	}  
}

// ============================

public class Test {  
public static void main(String[] args) throws Exception {  
	//System.out.println(Test.class.getName());  
	Properties prop = new Properties();  
	FileInputStream fis = new FileInputStream("src\\Properties.properties");  
	prop.load(fis);  
	String c = prop.get("Class").toString();  
	String m = prop.get("Method").toString();  
	System.out.println(c);  
	System.out.println(m);  
	Class cat = Class.forName(c);  
	Object o = cat.newInstance();  
	Method method = cat.getMethod(m);  
	method.invoke(o); //I am a sprinter  
	Field name = cat.getField("name");  
	System.out.println(name.get(o)); //SEE  
	Constructor constructor = cat.getConstructor(String.class);  
	System.out.println(constructor); //public Cat(java.lang.String)  
	Constructor constructor1 = cat.getConstructor();  
	System.out.println(constructor1); //public Cat()  
	}  
}

=========================================================
//properties (不要用分號區隔)
Class=Cat  
Method=Sprint
```
# 優缺點
![[Pasted image 20240127164432.png]]
![[Pasted image 20240127165011.png]]
![[Pasted image 20240929112726.png]]
![[Pasted image 20240127165044.png]]
### ==**反射機制的優點**==
1. **靈活性和擴展性**：反射提供了一種機制，使得程序可以在運行時動態地創建對象、調用方法和訪問/修改屬性，這增加了程序的靈活性和擴展性。
2. **減少代碼硬編碼**：使用反射可以在不直接引用類名的情況下實例化對象，這對於寫出可配置和低耦合的代碼非常有用。
3. **框架開發**：反射是許多流行框架（如Spring和Hibernate）的基石，它們使用反射來實現功能如依賴注入和面向切面編程。
4. **便於進行通用編程**：反射允許開發者編寫更通用的代碼，可以在多種類型和對象上操作。
5. **動態代理**：反射支持動態代理的創建，這在某些高級編程模式中非常有用，如攔截方法調用或動態接口實現。
### ==**反射機制的缺點**==
1. **性能問題**：反射操作通常比直接的Java方法調用要慢，因為反射涉及到動態解析，而不是靜態編譯。
2. **安全風險**：反射可以用來訪問和修改類的私有成員，這可能破壞封裝並導致安全漏洞。
3. **可維護性問題**：過度使用反射可能導致代碼難以理解和維護，因為類型檢查和方法解析發生在運行時。
4. **編譯時類型檢查的缺失**：由於反射的操作是在運行時執行的，因此編譯器無法對反射代碼進行類型檢查，這可能導致運行時錯誤。
5. **增加代碼的複雜性**：反射的使用可能增加代碼的複雜性，特別是對於那些不熟悉Java反射API的開發者。

總的來說，反射是一個強大但複雜的特性，它應該在需要動態行為、高度靈活性或框架開發時謹慎使用。在其他情況下，應該優先考慮更簡單、更高效的替代方案。
# Class 類
### ==**基本介紹**==
![[Pasted image 20240127170441.png]]
跟一般的類其實沒有大區別，只是功能比較特殊
![[Pasted image 20240127171554.png]]
+ new之後馬上去調用loadClass
![[Pasted image 20240929113745.png]]
+ 這裡必須先註銷new Cat()，因為類資訊只會加載一次。
![[Pasted image 20240929114024.png]]
+ 這個部分要看一下JVM會比較清楚
![[Pasted image 20240929114457.png]]
### ==**常用方法**==
![[Pasted image 20240127171638.png]]
+ `Class<?>`的?可以不寫 => Class，主要是一種宣告這裡可以式任何類，比較符合規範 
![[Pasted image 20240127172218.png]]
![[Pasted image 20240929114943.png]]
![[Pasted image 20240127172419.png]]
==**獲得Class類的方法**==
+ 不同階段用不同方法獲得
+ 另外還可以透過類加載器得到
![[Pasted image 20240129224831.png]]
+ 1.框架中很常見，例如XML中配的一堆文件
![[Pasted image 20240313232136.png]]
![[Pasted image 20240129225002.png]]
![[Pasted image 20240129225140.png]]
![[Pasted image 20240127175002.png]]
![[Pasted image 20240127180327.png]]![[Pasted image 20240127180633.png]]
integerClass和type1會是同一個東西。
### ==**有Class對象的類**==
![[Pasted image 20240127215026.png]]
![[Pasted image 20240127215354.png]]
### ==**加載機制**==
![[Pasted image 20240129224132.png]]
+ 加載及連接都是JVM控制的，初始化才是我們可以控制的，但是指控制靜態成員。
![[Pasted image 20240929142041.png]]
![[Pasted image 20240127224146.png]]
進入Case "2" 才會加載Person類，不同於Dog類必須先寫好才能通過編譯，Person類可以在還沒寫好前就通過編譯，但如果沒有寫的話在動態加載時還是會報錯
![[Pasted image 20240127223656.png]]
+ 加載時機
	![[Pasted image 20240127225304.png]]
+ 加載過程
	1. 字節流加載到內存的方法區，Class類會依照該字節流的訊息生成。
	![[Pasted image 20240129172547.png]]
	2. 
	![[Pasted image 20240129173014.png]]
	3. 只是默認初始化，只給預設值而已，除了常量。
	![[Pasted image 20240129173158.png]]
	![[Pasted image 20240313233454.png]]
	+ 常量在準備階段就是30了
	![[Pasted image 20240129173255.png]]
	1. 都是由虛擬機完成，大概知道就好(把相對關係轉為絕對關係)
	2. 編譯的時候會先用符號的方式註明AB的關係 
	3. 到了內存就會真正的分配實際的內存地址(把相對關係轉為絕對關係)
	![[Pasted image 20240129173457.png]]
	5. 初始化：是類加載的初始化(還在類階段喔，實例還沒)，其中第3點保證了同一個Class只會被加載一次(假如多個線程同時創建同個類，也只有第一次會進行類加載)
	![[Pasted image 20240129174003.png]]
	源碼中有個加了鎖的地方，保證多個線程同時創建同個類，也只有第一次會進行類加載
	![[Pasted image 20240929143914.png]]
### ==**常用API**==
只要可以拿到某個類的Class對象，幾乎可以取得其所有結構訊息，以下是相關的取得方法，知道就好，別背(以下常用)
![[Pasted image 20240929144113.png]]
![[Pasted image 20240129175232.png]]
![[Pasted image 20240129175324.png]]
更正：getConstructors指返回本類的構造器
![[Pasted image 20240129175459.png]]
java.lang.reflect.Field類的API
![[Pasted image 20240129204554.png]]
java.lang.reflect.Method類的API
![[Pasted image 20240129205020.png]]
java.lang.reflect.Constructor類的API
![[Pasted image 20240129205043.png]]
# 通過反射創建對象
![[Pasted image 20240129205532.png]]
![[Pasted image 20240129213217.png]]
+ 因為有個屬性是私有的，所以需要先setAccessible，就是所謂的暴破(訪問私有)
![[Pasted image 20240129213509.png]]
# 通過反射訪問屬性
![[Pasted image 20240129213638.png]]
![[Pasted image 20240129213824.png]]
![[Pasted image 20240129220031.png]]
# 通過反射調用方法
![[Pasted image 20240129220441.png]]![[Pasted image 20240129220653.png]]
![[Pasted image 20240129220752.png]]
![[Pasted image 20240129220914.png]]
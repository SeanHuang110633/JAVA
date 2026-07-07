---
aliases:
  - Java,obj,HSP
tags:
  - java
  - HSP
  - IO
---
==**本章重點及難點：要知道在什麼情況下用甚麼流**==
# 基本概念

![[Pasted image 20231218224315.png]]
在Java中，IO流（Input/Output Stream）是用於==**數據輸入和輸出的一種機制**==  。這裡的「流」是指數據在數據源（例如文件、記憶體、網絡等）和程序之間的傳輸通道。IO流的基本概念可以分為以下幾個要點：

1. **數據流向**：
    - 輸入流（Input Stream）：用於從數據源讀取數據進入到程序中。
    - 輸出流（Output Stream）：用於將數據從程序寫出到目的地（例如文件、網絡等）。
2. **數據類型**：
    - 字節流（Byte Streams）：以字節（8位）為單位，用於讀寫二進制數據，例如文件和圖像等。Java中的`InputStream`和`OutputStream`是所有字節流類的超類。
    - 字符流（Character Streams）：以字符為單位，用於處理文本數據。Java中的`Reader`和`Writer`是所有字符流類的超類。
3. **緩衝技術**：
    - Java IO流提供了緩衝技術（例如`BufferedReader`和`BufferedWriter`），可以提高IO操作的效率。緩衝流先將數據讀入到緩衝區，然後一次性進行實際的讀寫操作，減少與數據源的直接交互次數。
4. **裝飾器模式**：
    - Java的IO流廣泛使用裝飾器模式，可以在運行時動態地擴展一個對象的功能。例如，可以給一個基本的文件輸出流添加緩衝功能、將數據壓縮或加密等。
5. **異常處理**：
    - 在處理IO流時，需要適當地處理異常（如`IOException`），並確保資源在使用後被正確關閉（通常在finally塊或使用try-with-resources語句）。
![[IO.png]]
![[IO2.png]]


# 字節流與字符流
1. **數據處理單位**：
    - **字節流（Byte Streams）**：以字節（8位二進制數據）為單位處理數據。它們主要用於處理原始二進制數據，如圖像、音頻、視頻文件等。在Java中，字節流的代表類是 **`InputStream`** 和 **`OutputStream`** 及其子類。
    - **字符流（Character Streams）**：以字符為單位處理數據。字符流在讀寫數據時會自動處理字符編碼問題（如UTF-8, UTF-16等），適合處理文本數據。在Java中，字符流的代表類是 **`Reader`** 和 **`Writer`** 及其子類。
2. **使用場景**：
    - **字節流**：當處理的數據不是文本，或者不需要關注字符編碼時，應使用字節流。例如，從文件中讀取或寫入圖像數據。
    - **字符流**：當處理文本數據，並且字符編碼是一個關注點時，應使用字符流。例如，讀取或寫入文件中的文本。
3. **編碼轉換**：
    - **字節流**：不會進行編碼轉換。它們直接處理原始的二進制數據。
    - **字符流**：會進行編碼轉換。它們會根據系統默認的編碼，或者指定的編碼方式來讀取或寫入字符。
4. **性能考量**：
    - **字節流**：由於直接與原始數據交互，對於非文本數據來說，可能會有更高的效率。
    - **字符流**：對於文本數據，由於自動處理了字符編碼的轉換，使用起來更加方便，但可能會有額外的性能開銷（雖然通常這種開銷不大）。
# ByteStream -- InputStream & OutputStream
![[Pasted image 20231227205058.png]]
![[Pasted image 20231227205336.png]]
### ==FileInputStream==
### 常見構造器
1. **透過文件路徑字串建立**:
    - `FileInputStream(String name)`
        - 這個構造器接受一個表示文件路徑的字串。如果指定的文件不存在，它會拋出 `FileNotFoundException`。
        - 例子：`FileInputStream fis = new FileInputStream("example.txt");`
2. **透過 `File` 對象建立**:
    - `FileInputStream(File file)`
        - 這個構造器接受一個 `File` 對象。這種方式可以更靈活地處理文件路徑和文件系統的問題。
        - 例子：`FileInputStream fis = new FileInputStream(new File("example.txt"));`
### 常見方法
1. **read() 方法**:
    - `int read() throws IOException`
        - 讀取文件的下一個字節，並返回該字節的值（0 到 255）。如果已到達文件末尾，則返回 `-1`。
2. **read(byte[] b) 方法**:
    - `int read(byte[] b) throws IOException`
        - 讀取最多 `b.length` 個字節到字節陣列 `b` 中，並返回實際讀取的字節數。如果沒有更多數據可讀，則返回 `-1`。
3. **read(byte[] b, int off, int len) 方法**:
    - `int read(byte[] b, int off, int len) throws IOException`
        - 從文件中讀取最多 `len` 個字節到字節陣列 `b`，從偏移量 `off` 開始。返回實際讀取的字節數，如果沒有更多數據可讀，則返回 `-1`。
### ==FileOutputStream==
### 常見構造器

1. **通過文件名創建 FileOutputStream**:
    - `FileOutputStream(String name)`
        - 使用指定的文件名創建一個文件輸出流。如果文件不存在，則會被創建。
2. **通過文件名創建 FileOutputStream，並指定是否追加**:
    - `FileOutputStream(String name, boolean append)`
        - 使用指定的文件名創建一個文件輸出流，`append` 為 `true` 時，將數據寫入文件末尾而不是開始。
3. **通過 File 對象創建 FileOutputStream**:
    - `FileOutputStream(File file)`
        - 使用指定的 `File` 對象創建一個新的文件輸出流。
4. **通過 File 對象創建 FileOutputStream，並指定是否追加**:
    - `FileOutputStream(File file, boolean append)`
        - 使用指定的 `File` 對象創建一個新的文件輸出流，`append` 為 `true` 時，將數據寫入文件末尾。
### 常見方法
1. **write(int b) 方法**:
    - `void write(int b) throws IOException`
        - 將指定的字節寫入此文件輸出流。
2. **write(byte[] b) 方法**:
    - `void write(byte[] b) throws IOException`
        - 將 `b.length` 字節從指定的字節數組寫入此文件輸出流。
        ![[Pasted image 20231227211457.png]]
1. **write(byte[] b, int off, int len) 方法**:
    - `void write(byte[] b, int off, int len) throws IOException`
        - 從指定的字節數組寫入 `len` 字節，從偏移量 `off` 開始到此文件輸出流。
```java
public class Test {  
    public static void main(String[] args) {  
        // Define the source and destination file paths
        String path1 = "C:\\Users\\wl110\\Desktop\\photos\\11.jpg";  
        String path2 = "C:\\Users\\wl110\\Desktop\\112.jpg";  

        // Create a byte array to hold the file data
        byte[] fileByte = new byte[(int)new File(path1).length()];  

        // Declare FileInputStream and FileOutputStream objects
        FileInputStream fis = null;  
        FileOutputStream fos = null;  

        try {  
            // Initialize FileInputStream for reading the source file
            fis = new FileInputStream(path1);  

            // Initialize FileOutputStream for writing to the destination file
            fos = new FileOutputStream(path2);  

            // Read the file data into the byte array
            fis.read(fileByte);  

            // Write the byte array data to the destination file
            fos.write(fileByte);  
        } catch (Exception e) {  
            // In case of any exception, wrap and rethrow it as a RuntimeException
            throw new RuntimeException(e);  
        } finally {  
            // Close the FileInputStream and FileOutputStream in the finally block
            try {  
                if(fis != null){  
                    fis.close();  
                }  
                if(fos != null){  
                    fos.close();  
                }  
            } catch (IOException e) {  
                // In case of IOException during closing streams, wrap and rethrow it as a RuntimeException
                throw new RuntimeException(e);  
            }  
        }  
    }  
}

```
# CharStream -- FileWriter & FileReader
## ==FileReader== 
### 常用構造器
1. **透過文件名創建 FileReader**:
    - `FileReader(String fileName)`
        - 使用指定的文件名創建一個新的 `FileReader`。
2. **透過 File 對象創建 FileReader**:
    - `FileReader(File file)`
        - 使用指定的 `File` 對象創建一個新的 `FileReader`
### 常用方法
1. **read() 方法**:
    - `int read()`
        - 讀取單個字符。返回字符的整數形式，或者在文件結束時返回 -1。
2. **read(char[] cbuf, int off, int len) 方法**:
    - `int read(char[] cbuf, int off, int len)`
        - 讀取字符到陣列中。返回實際讀取的字符數，或者在文件結束時返回 -1。
    ![[Pasted image 20231227213346.png]]
1. **close() 方法**:
    - `void close()`
        - 關閉該流並釋放與之關聯的所有資源。

## ==FileWriter==
![[Pasted image 20231227212848.png]]
![[Pasted image 20231227212954.png]]
### 常用構造器
1. **透過文件名創建 FileWriter**:
    - `FileWriter(String fileName)`
        - 使用指定的文件名創建一個新的 `FileWriter`。
2. **透過文件名創建 FileWriter，並指定是否追加**:
    - `FileWriter(String fileName, boolean append)`
        - 使用指定的文件名創建一個新的 `FileWriter`，並指定是否追加到文件末尾。
3. **透過 File 對象創建 FileWriter**:
    - `FileWriter(File file)`
        - 使用指定的 `File` 對象創建一個新的 `FileWriter`。
4. **透過 File 對象創建 FileWriter，並指定是否追加**:
    - `FileWriter(File file, boolean append)`
        - 使用指定的 `File` 對象創建一個新的 `FileWriter`，並指定是否追加到文件末尾。
### 常用方法
1. **write(int c) 方法**:
    - `void write(int c)`
        - 寫入單個字符。
2. **write(char[] cbuf) 方法**:
    - `void write(char[] cbuf)`
        - 寫入一個字符陣列。
3. **write(String str) 方法**:
    - `void write(String str)`
        - 寫入一個字符串。
4. **write(String str, int off, int len) 方法**:
    - `void write(String str, int off, int len)`
        - 寫入字符串的一部分。
5. **flush() 方法**:
    - `void flush()`
        - 刷新該流的緩衝。
6. **close() 方法**:
    - `void close()`
        - 關閉該流，但在關閉之前先刷新它。
### 基本用法
1. **導入套件**：首先，需要導入 `java.io` 套件中的 `FileReader` 類別。
    javaCopy code
    `import java.io.FileReader;`
2. **創建 FileReader 實例**：使用檔案的路徑作為參數來創建一個 `FileReader` 對象。
    javaCopy code
    ```java
    FileReader reader = new FileReader("path/to/your/file.txt");
    ```
3. **讀取數據**：可以使用多種方式讀取數據，例如一次讀取一個字符或一次讀取多個字符到字符陣列中。
    javaCopy code
```java
int i; while ((i = reader.read()) != -1) { System.out.print((char) i); }
```
4. **關閉 FileReader**：讀取完畢後，應該關閉 `FileReader` 以釋放系統資源。 
    javaCopy code
```java
reader.close();
```
### 使用細節和注意事項

- **異常處理**：由於文件操作可能會拋出異常（如 `FileNotFoundException` 或 `IOException`），因此應該使用 `try-catch` 塊來處理這些異常。
- **文件路徑**：應確保提供的文件路徑是正確的，並且該文件在檔案系統中存在。
- **字符編碼**：`FileReader` 使用平台的預設字符編碼來讀取文件。如果文件使用的編碼與平台預設編碼不同，可能會導致讀取錯誤。
- **資源管理**：Java 7 以上版本可以使用 try-with-resources 語句自動管理資源，這樣可以確保 `FileReader` 在使用完畢後自動關閉。
```Java
try (FileReader reader = new FileReader("path/to/your/file.txt")) { 
} catch (IOException e) { 
	e.printStackTrace(); 
}
```
以上就是 `FileReader` 的基本用法和一些使用上的細節。當操作文件時，正確的異常處理和資源管理是非常重要的，以確保你的應用程序的穩定性和效率。
# 節點流與處理流(包裝流)
### 基本介紹

![[Pasted image 20231217142228.png]]
![[Pasted image 20231217145220.png]]
**節點流**![[Pasted image 20231217142826.png]]
**處理流**
![[Pasted image 20231217144216.png]]
![[Pasted image 20231217144700.png]]
### 注意事項
![[Pasted image 20231218223456.png]]
### 差異比較
- **節點流**（Node Stream）
	1. **定義**：節點流直接從特定的數據源（如文件、陣列、字符串等）讀寫數據。
	2. **特點**：它們直接與數據源相連，是處理數據的基本流。
	3. **例子**：`FileInputStream`、`FileOutputStream`、`FileReader` 和 `FileWriter` 都是節點流。它們分別從文件中讀取或寫入數據。
- **處理流**（Processing Stream）
	1. **定義**：處理流不直接連接到數據源，而是“包裝”了其他流（節點流或另一個處理流）。它們提供了額外的功能和數據處理能力，例如緩存、字符轉換、數據壓縮等。
	2. **特點**：處理流用於提高性能或數據操作的便利性，並且總是連接到另一個流。
	3. **例子**：`BufferedReader`、`BufferedWriter`、`ObjectInputStream`、`ObjectOutputStream`、`InputStreamReader` 和 `OutputStreamWriter` 都是處理流。
- **比較**
	1. **連接對象**：節點流直接與數據源連接，而處理流則包裝在其他流（節點流或處理流）之上。
	2. **功能**：節點流提供基本的讀寫功能。處理流則提供進階的處理功能，如緩存、過濾、轉換等。
	3. **使用場景**：當需要直接從數據源讀取或寫入數據時使用節點流。當需要額外的數據處理功能（例如提高效率或數據轉換）時，則在節點流之上使用處理流。
# BufferedReader & BufferedWriter(處理流)
### 繼承關係圖
![[Pasted image 20231217164034.png]]
## BufferedRead 
```java
public class BufferRead {  
	public static void main(String[] args) throws Exception {  
	String path = "C:\\Users\\wl110\\Desktop\\test.txt";  
	BufferedReader bufferedReader = new BufferedReader(new FileReader(path));  
	String line;  
	while ((line =bufferedReader.readLine()) != null){  
		System.out.println(line);  
	}  
		bufferedReader.close();  
	}  
}
```
## BufferedWrite
```java
public class BufferWriter_ {  
	public static void main(String[] args) throws IOException {  
		String path = "C:\\Users\\wl110\\Desktop\\test.txt";  
		BufferedWriter bufferedWriter = new BufferedWriter(new FileWriter(path));  
		bufferedWriter.write("ji3j3iji3ji3ji3ji3ji3j3i");  
		bufferedWriter.newLine();  
		bufferedWriter.write("ji3j3iji3ji3ji3ji3ji3j3i");  
		bufferedWriter.newLine();  
		bufferedWriter.write("ji3j3iji3ji3ji3ji3ji3j3i");  
		System.out.println("Done");  
		bufferedWriter.close();  
	}  
}
```
# ObjectInputStream &ObjectOutputStream(處理流) 
![[Pasted image 20231218213622.png]]
![[Pasted image 20231218213641.png]]
![[Pasted image 20231218214249.png]]
![[Pasted image 20231218214633.png]]
```java
public class ObjOutputStream_ {  
	public static void main(String[] args) throws Exception {  
		String path = "C:\\Users\\wl110\\Desktop\\data.txt";  
  
		ObjectOutputStream objectOutputStream = new ObjectOutputStream(new FileOutputStream(path));  
		objectOutputStream.writeInt(100);  
		objectOutputStream.writeUTF("Sean");  
		objectOutputStream.writeObject(new Dog("Lucky",10));  
		System.out.println("Done");  
	}  
}

=============================================================================

public class ObjInputStream {  
	public static void main(String[] args) throws Exception {  
		String path = "C:\\Users\\wl110\\Desktop\\data.txt";  
  
		ObjectInputStream objectInputStream = new ObjectInputStream(new FileInputStream(path));  
		System.out.println(objectInputStream.readInt());  
		System.out.println(objectInputStream.readUTF());  
		System.out.println(objectInputStream.readObject());  
		System.out.println("Done");  
	}  
}

//Dog 必須implement Serialibale接口，必須可以被Output Input的class訪問
```
![[Pasted image 20231227223954.png]]
# 標準輸出流(螢幕) & 標準輸入流(鍵盤)
![[Pasted image 20231218230836.png]]
# 轉換流：字節流轉換成字符流
![[Pasted image 20231219231022.png]]
![[Pasted image 20231219231216.png]]
![[Pasted image 20231227224717.png]]
![[Pasted image 20231227225007.png]]
![[Pasted image 20231219233657.png]]
# 打印流
### PrintStream
![[Pasted image 20231225121548.png]]
![[Pasted image 20231227225233.png]]
### PrinterWriter
![[Pasted image 20231225121718.png]]
![[Pasted image 20231227225641.png]]
`PrintStream` 和 `PrintWriter` 都是 Java I/O 中用於產生格式化輸出的類別，它們有相似的功能，但主要差異在於處理數據的方式和使用的字符編碼。

1. **PrintStream**:
    - `PrintStream` 是處理字節流（byte streams）的。它主要用於寫入字節數據（例如，寫入到文件或輸出到控制台）。
    - 它是基於字節的輸出流，主要用於處理原始字節數據，如圖像和二進制文件。
    - `PrintStream` 使用平台的默認字符編碼來將字符轉換為字節，因此可能會因為平台的不同而有所差異。
    - 最常見的 `PrintStream` 實例是 `System.out`。
2. **PrintWriter**:
    - `PrintWriter` 是處理字符流（character streams）的。它主要用於寫入字符數據。
    - 它是基於字符的輸出流，適合處理文本數據。
    - `PrintWriter` 允許指定字符編碼，這使得在處理需要特定編碼的文本（如 UTF-8 或 Unicode）時更為方便和精確。
    - `PrintWriter` 提供了與 `PrintStream` 相似的列印方法，但它更適合國際化的應用程序，因為它支持字符編碼的轉換。
總結來說，**當你需要寫入文本數據並且需要考慮到字符編碼時，應該使用 `PrintWriter`。如果你在處理字節數據或者不需要關注字符編碼時，可以使用 `PrintStream`。两者在API和功能上非常相似，例如都提供了 `print()`、`println()` 和 `printf()` 等方法。**

`FileWriter`和`PrintWriter`在Java中都是用於輸出文本數據的，但它們提供了不同的功能和便利性，因此適用於不同的使用場景。

### FileWriter

- **直接寫入文件**：`FileWriter`是直接對文件進行字符寫入的基本類。它繼承自`OutputStreamWriter`，是將字符流轉換為字節流的橋樑。
- **簡單寫入**：主要用於簡單的文件寫入操作，如寫入純文本。
- **功能較少**：`FileWriter`相對基礎，功能較少。它不提供格式化的輸出或打印不同數據類型的便捷方法。

### PrintWriter

- **格式化輸出**：`PrintWriter`提供了格式化輸出的方法，如`print`、`println`和`printf`。這些方法可以方便地打印不同類型的數據，並自動轉換為字符串。
- **靈活性**：它可以接受多種類型的輸出目的地，包括`File`對象、`OutputStream`對象，甚至是`String`。
- **自動刷新**：`PrintWriter`提供自動刷新的功能（透過在構造函數中啟用），這在寫入行結束時自動刷新緩衝區特別有用。
- **錯誤處理**：它不拋出`IOException`，而是提供了`checkError`方法來檢查錯誤。這使得它在處理IO錯誤方面更加靈活。

### 使用選擇

- 當您需要直接對文件進行基本的字符寫入時，使用`FileWriter`是合適的。
- 如果您需要更豐富的功能，如格式化輸出、自動刷新或寫入不同類型的數據（如整數、浮點數、對象等），則`PrintWriter`是更好的選擇。

總結來說，`PrintWriter`在功能上更為強大和靈活，適用於需要格式化輸出或更高級特性的情況。而`FileWriter`則適用於直接且簡單的文本寫入。
# Properties類
![[Pasted image 20231227231859.png]]
### 常見方法
![[Pasted image 20231227231923.png]]
![[Pasted image 20231227232014.png]]
![[Pasted image 20231227232118.png]]

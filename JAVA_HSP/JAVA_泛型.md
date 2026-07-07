
---
aliases: [Java,obj,HSP ]
---

### 功能與用途

1. **類型安全**：泛型提供編譯時的類型檢查，這意味著你只能將正確類型的對象放入集合中。這減少了執行時出現`ClassCastException`的風險。
3. **消除類型轉換**：由於泛型提供了類型檢查，所以在取出數據時不需要進行類型轉換。
3. **代碼重用**：可以為不同的類型使用同一塊代碼，增加了代碼的重用性。
### 使用方式

1. **泛型類**：在類定義中使用泛型。例如，`ArrayList<E>`中的`E`就是一個泛型類型。
```java
public class Box<T> {
    private T t;

    public void set(T t) {
        this.t = t;
    }

    public T get() {
        return t;
    }
}

```
3. **泛型方法**：在方法定義中使用泛型。泛型方法可以屬於泛型類或非泛型類。
```java
public <T> void printArray(T[] inputArray) {
    for(T element : inputArray) {
        System.out.printf("%s ", element);
    }
    System.out.println();
}
```
5. **泛型介面**：和泛型類類似，但用於介面。
```java
public interface Pair<K, V> {
    public K getKey();
    public V getValue();
}
```
### 使用細節

1. **類型擦除**：泛型信息只存在於編譯階段，在運行時，泛型類型會被擦除，並替換為它們的邊界（如果有的話）或Object。
    
2. **限制**：不能使用基本數據類型（如int, long）作為泛型類型。必須使用它們的包裝類（如Integer, Long）。
    
3. **通配符**：`?` 表示未知類型。泛型的通配符有助於提高代碼的靈活性。例如，`List<?>`可以表示任何類型的列表。
    
4. **類型參數命名慣例**：通常使用單個大寫字母來命名類型參數，例如 `T` 表示一般類型，`E` 表示元素，`K` 和 `V` 分別表示鍵和值。
    

通過理解並恰當地使用泛型，你可以提高[[JAVA_物件導向概念|Java]]代碼的靈活性和安全性。
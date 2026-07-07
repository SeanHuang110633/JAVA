---
tags:
  - java
  - HSP
---
# 基本概念
## 程序
![[Pasted image 20240122172126.png]]
## 進程
![[Pasted image 20240122172525.png]]
# 線程
![[Pasted image 20240122173408.png]]
![[Pasted image 20240123203820.png]]
### **創建及啟動線程**
兩種常見的方式來創建和啟動新的線程（Thread）：繼承`Thread`類和實現`Runnable`接口。這兩種方法的主要差異在於它們如何定義和啟動線程。
1. **繼承`Thread`類：**
- 當你的類繼承自`Thread`類，你需要覆寫`run`方法來定義線程的操作。
- 啟動線程時，你會創建這個自定義的`Thread`子類的實例，然後調用該實例的`start`方法。
```java
	class MyThread extends Thread {
	    public void run() {
	        // 線程要執行的代碼
	    }
	}
	
	MyThread t = new MyThread();
	t.start(); // 啟動線程
```
2. **實現`Runnable`接口：**
- 當你的類實現`Runnable`接口，你同樣需要實現`run`方法來定義線程的操作。
- 但是，為了啟動線程，你需要創建你的`Runnable`實現類的實例，並將其作為參數傳遞給`Thread`類的構造器。然後，你調用這個`Thread`實例的`start`方法。
```java
	class MyRunnable implements Runnable {
	    public void run() {
        // 線程要執行的代碼
	    }
	}
	MyRunnable r = new MyRunnable();
	Thread t = new Thread(r);
	t.start(); // 啟動線程
```
3. **差異**
- **擴展性和靈活性：** 使用`Runnable`接口比繼承`Thread`類更具彈性。由於Java不支援多重繼承，如果你的類已經繼承了另一個類，你就不能再繼承`Thread`類。但你可以實現`Runnable`接口，不論你的類是否已有其他父類。
- **資源共享：** 如果多個線程需要訪問同一資源，使用實現`Runnable`接口的方式更加方便，因為它們可以輕易地共享同一個`Runnable`實例的變數。
### **單線程 & 多線程 
![[Pasted image 20240122173539.png]]
併發 & 併行
![[Pasted image 20240122173715.png]]
# 線程中止
![[Pasted image 20240123223318.png]]
```java
public class ThreadExit {
    public static void main(String[] args) throws InterruptedException {
        T t = new T();
        new Thread(t).start();

        Thread.sleep(5000);
        t.setLoop(false);
    }
}

class T extends Thread {
    private boolean loop = true;

    public void setLoop(boolean loop) {
        this.loop = loop;
    }

    @Override
    public void run() {
        while (loop) {
            System.out.println(".......working.........");
            try {
                Thread.sleep(50);
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
        }
    }
}
```
# 線程常用方法
1. `setName`：給線程設置一個名稱，有助於在調試時識別不同的線程。
2. `getName`：獲取線程的名稱，可以用來在日誌或調試過程中跟蹤線程的執行。
3. `start`：啟動線程，使其開始執行`run`方法中定義的代碼。
4. `run`：是線程執行的入口點，在這個方法中定義線程需要完成的任務。
5. `setPriority`：設置線程的優先級，優先級越高的線程獲得的處理器資源可能越多，但具體取決於操作系統的調度策略。
6. `getPriority`：獲取線程的優先級，可以用於調整線程執行的相對順序。
7. `sleep`：可以在不需要線程持續運行時釋放CPU資源，使線程暫停執行指定的時間，常用於模擬延遲或等待某些條件成立。
8. `interrupt`：可以用來安全地停止線程的執行，請求中斷線程並非關閉，這會設置線程的中斷狀態，並且如果線程正在睡眠或等待，會拋出`InterruptedException，此時可以在catch中寫西相應的邏輯。

```java
public class ThreadExample {
    public static void main(String[] args) {
        // 創建一個線程
        Thread thread = new Thread(() -> {
            try {
                for (int i = 0; i < 5; i++) {
                    System.out.println("線程執行中: " + i);
                    // 使線程睡眠一秒
                    Thread.sleep(1000);
                }
            } catch (InterruptedException e) {
                System.out.println("線程被中斷");
            }
        });

        // 設置線程名稱
        thread.setName("MyThread");
        // 獲取線程名稱
        System.out.println("線程名稱: " + thread.getName());
        // 啟動線程
        thread.start();
        // 設置線程優先級
        thread.setPriority(Thread.MAX_PRIORITY);
        // 獲取線程優先級
        System.out.println("線程優先級: " + thread.getPriority());

        // 主線程繼續執行其他任務
        for (int i = 0; i < 5; i++) {
            System.out.println("主線程執行中: " + i);
            if (i == 2) {
                // 中斷子線程
                thread.interrupt();
            }
        }
    }
}
```
9. yield & join 
	在Java中，`yield`和`join`是兩種用於控制線程行為的方法，它們在多線程編程中用於不同的情景。
	**`yield` 方法：**
	- yield 是一個靜態方法，當一個線程調用`yield`時，它給出了對當前執行的處理器資源的控制，從而允許其他具有相同優先級的線程獲得執行機會。然而，執行`yield`的線程仍可能獲得處理器時間，`yield`不會造成鎖定，也不保證任何強制性的線程執行順序變化。
	- 使用yield時，你不能指定哪個其他線程將獲得執行機會，並且實際的行為可能依賴於具體的平台實現。
	- yield常用於調試或測試目的，或當你想讓你的線程更加“友好”時，即不完全佔用CPU。
	**join 方法：**
	- join是一個實例方法，當在一個線程上調用`join`時，調用它的線程將被阻塞，直到目標線程結束執行。你也可以為`join`方法指定一個時間限制，這樣調用線程會阻塞直到目標線程結束或者經過了指定的時間。
	- join用於情況，當一個線程需要等待另一個線程完成一些工作之後，才能繼續執行。
	**差異：**
	- yield是一種給其他線程執行機會的優雅方式，但不會阻塞當前線程，它只是將當前線程從運行狀態轉移到可運行狀態。
	- join會導致當前線程等待，直到目標線程的結束，它是一種確保
```java
public class ThreadControl {
    public static void main(String[] args) throws InterruptedException {
        Thread thread1 = new Thread(() -> {
            for (int i = 0; i < 3; i++) {
                System.out.println("Thread 1: " + i);
                Thread.yield();
            }
        });

        Thread thread2 = new Thread(() -> {
            for (int i = 0; i < 3; i++) {
                System.out.println("Thread 2: " + i);
                if (i == 1) {
                    try {
                        thread1.join();
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }
            }
        });

        thread1.start();
        thread2.start();
    }
}
```
在這個程式碼中，`thread1` 在每次迭代後使用`yield`，給出對CPU的控制。這意味著它暗示調度器可以讓其他相同優先級的線程執行。然而，這並不保證`thread2`會立即執行。
`thread2` 在它的迭代中使用`join`，特別是當`i`等於1時，它會等待`thread1`結束執行。這保證了在`thread2`繼續之前，`thread1`必須完成它的執行。
# 用戶線程 & 守護線程
在Java中，線程分為兩種類型：用戶線程（User Thread）和守護線程（Daemon Thread）。
**用戶線程（User Thread）：**
- 用戶線程是Java程序的工作線程，用於執行程序中的主要工作流程。當我們在應用程序中創建一個新的線程時，默認情況下，它是用戶線程。
- 用戶線程不會被JVM自動終止，JVM會等待所有用戶線程完成執行才會關閉。
- 當主線程（即程序進入點，通常是`main`方法）結束後，如果還有其他用戶線程運行，JVM會繼續運行直到所有用戶線程都執行完畢。
**守護線程（Daemon Thread）：**
- 守護線程通常被用來執行一些後台任務，比如垃圾回收器（Garbage Collector）和最終化器（Finalizer）線程。
- 守護線程的特點是它不會阻止JVM的關閉。當所有用戶線程都結束時，即使守護線程的代碼還沒有執行完畢，JVM也會終止。
- 可以通過調用線程的`setDaemon(true)`方法將用戶線程轉換為守護線程，但是需要在該線程啟動前設置。
- 在實際應用中，守護線程適用於那些不影響程序結果的後台任務，例如日誌記錄、監控、性能統計等。而用戶線程則用於確保應用程序的主要
``` java
public class ThreadExample {
    public static void main(String[] args) {
        Thread userThread = new Thread(() -> {
            for (int i = 0; i < 10; i++) {
                System.out.println("用戶線程運行中: " + i);
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
            System.out.println("用戶線程結束");
        });

        Thread daemonThread = new Thread(() -> {
            for (;;) {
                System.out.println("守護線程運行中...");
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        });

        // 將daemonThread設置為守護線程
        daemonThread.setDaemon(true);

        // 啟動線程
        userThread.start();
        daemonThread.start();

        System.out.println("主線程結束");
    }
}
```
在這個範例中，`userThread` 是一個用戶線程，它會運行10次迭代，每次迭代暫停1秒。`daemonThread` 被設置為守護線程，並進入了一個無窮迴圈，每秒打印一次消息。一旦`main`方法中的代碼執行完畢，即使守護線程`daemonThread`還在運行，JVM也可能終止，因為只剩下守護線程在運行。而用戶線程`userThread`必須完成它的迭代，JVM才會考慮關閉。
# 線程生命週期
runnable狀態內的ready & running是由內核來決定，也是yield不一定成功的理由(取決於內核)
![[Pasted image 20240123231804.png]]
# 線程同步
![[Pasted image 20240123232536.png]]
![[Pasted image 20240123232721.png]]

# 互斥鎖
![[Pasted image 20240124212032.png]]
![[Pasted image 20240124212700.png]]
優先選同步代碼塊
![[Pasted image 20240124212424.png]]
如果用object，那必須是所有線程都用同一個obj
![[Pasted image 20240124212623.png]]
# 死鎖
```java
public class DeadLock_ {
    public static void main(String[] args) {
        Dead d1 = new Dead(true);
        Dead d2 = new Dead(false);
        d1.setName("thread 1");
        d2.setName("thread 2");
        d1.start();
        d2.start();
    }
}

class Dead extends Thread {
    static Object o1 = new Object();
    static Object o2 = new Object();
    boolean flag = true;

    public Dead(boolean flag) {
        this.flag = flag;
    }

    @Override
    public void run() {
        if (flag) {
            synchronized (o1) {
                System.out.println(Thread.currentThread().getName() + ": get o1");
                synchronized (o2) {
                    System.out.println(Thread.currentThread().getName() + ": get o2");
                }
            }
        } else {
            synchronized (o2) {
                System.out.println(Thread.currentThread().getName() + ": get o2");
                synchronized (o1) {
                    System.out.println(Thread.currentThread().getName() + ": get o1");
                }
            }
        }
    }
}
```
# 釋放鎖
==釋放鎖的情形==
![[Pasted image 20240124220002.png]]
==不會釋放鎖的情形==
![[Pasted image 20240124220031.png]]

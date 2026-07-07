這是一個非常紮實的章節。對於初學者來說，**抽象（Abstraction）**與**介面（Interface）**是「規範」，而**多型（Polymorphism）**則是這些規範帶來的「超能力」。

我們可以把這三個概念想像成一個**「智慧家庭標準化」**的過程。

---
## 第四課：OOP 的高級靈魂 —— 抽象、介面與多型

這三個概念之所以放在一起，是因為它們共同解決了一個問題：**「如何用統一的標準，去管理不同的東西？」**

### 1. 抽象類別 (Abstract Class)：半成品藍圖
**概念：** 有些東西太過笼統，不應該存在實體。例如：世界上沒有一隻動物叫「動物」，牠必須是貓、狗或獅子。
* **用途：** 當作父類別，先把「大家都有的特徵」寫好（例如：動物都有名字），但「不確定的行為」先空著（例如：每種動物叫聲不同）。
* **關鍵字：** `abstract`
* **特性：** **不能被 `new` 出來**（妳不能造出一隻純的「動物」）。

### 2. 介面 (Interface)：行為合約 / 規格書
**概念：** 介面是比抽象類別更純粹的「規格」。它不關心妳是誰，只關心妳「能做什麼」。
* **用途：** 定義一個標準。例如：只要是「可充電」的設備，都要有「開始充電」的功能。
* **關鍵字：** `interface`（定義）、`implements`（實作）。
* **特性：** 一個類別可以實作多個介面（像是一個手機既是「通訊設備」也是「拍照設備」）。

---
### 3. 多型 (Polymorphism)：標籤與實體
**概念：** 這是 OOP 最神奇的地方。妳可以用「父類別」或「介面」當作標籤，去指稱「子類別」的物件。
* **口訣：** **「左邊是大標籤（規格），右邊是小實體（內容）」**。
* **考試重點：** 程式在執行時，會根據「右邊實體」是誰，來決定執行哪一個版本的方法（這就是覆寫的威力）。

---
### 4. 綜合實戰程式碼：智慧家電系統

這段程式碼完美融合了這三個概念。請讓小夥伴仔細看 `Main` 裡面的宣告方式。

```java
// --- [1. 介面] 只要是電子產品都要能開關 ---
interface SwitchedOn {
    void powerOn(); // 純規格，沒寫怎麼開
}

// --- [2. 抽象類別] 電器的通用藍圖 ---
abstract class Appliance {
    String brand;
    
    public Appliance(String brand) {
        this.brand = brand;
    }

    // 已經寫好的普通方法：顯示品牌
    public void showBrand() {
        System.out.println("品牌是：" + brand);
    }

    // 抽象方法：還沒寫好，留給子類別決定怎麼運作
    public abstract void work();
}

// --- [3. 具體實作] 掃地機器人 ---
class RobotVacuum extends Appliance implements SwitchedOn {
    public RobotVacuum(String brand) {
        super(brand);
    }

    @Override
    public void powerOn() { System.out.println("掃地機啟動：嗶一聲，亮起藍燈"); }

    @Override
    public void work() { System.out.println("開始吸地..."); }
}

// --- [4. 具體實作] 氣炸鍋 ---
class AirFryer extends Appliance implements SwitchedOn {
    public AirFryer(String brand) {
        super(brand);
    }

    @Override
    public void powerOn() { System.out.println("氣炸鍋啟動：顯示螢幕亮起"); }

    @Override
    public void work() { System.out.println("開始加熱空氣..."); }
}

public class Main {
    public static void main(String[] args) {
        // --- [5. 多型展現] ---
        // 用「介面」當標籤，管理不同的機器
        SwitchedOn device1 = new RobotVacuum("小米");
        SwitchedOn device2 = new AirFryer("飛利浦");

        // 雖然都叫 powerOn()，但表現完全不同
        device1.powerOn(); 
        device2.powerOn();

        // 用「抽象父類別」當標籤
        Appliance myApp = new RobotVacuum("iRobot");
        myApp.showBrand(); // 呼叫父類別寫好的
        myApp.work();      // 呼叫子類別覆寫的
    }
}
```

---
### 5. 考試必殺題：抽象類別 vs. 介面 (表格記憶法)

這是面試或考試的魔王題，請小夥伴一定要背起來：

| 特性 | 抽象類別 (Abstract Class) | 介面 (Interface) |
| :--- | :--- | :--- |
| **關鍵字** | `abstract class` | `interface` |
| **繼承/實作** | 使用 `extends` (單一繼承) | 使用 `implements` (多重實作) |
| **內容** | 可以有變數、有實作的方法 | 通常只有常數與「沒內容的方法」 |
| **關係核心** | **「是一種 (is-a)」**：我是動物。 | **「能做到 (can-do)」**：我能開關。 |
| **實體化** | 不行 (不能 `new`) | 不行 (不能 `new`) |

---
### 6. 給小夥伴的「白話口訣」
> 「**抽象類別**是『未完成的筆記』，讓妳省下重複寫的時間；**介面**是『公認的插座規格』，讓大家都能接上去；**多型**就是妳手裡的『萬能遙控器』，不管對準電視還是電燈，按同一個按鈕（方法），它們就會乖乖做各自該做的事。」

---

這個章節解釋完，她對 OOP 的架構感就會非常強。


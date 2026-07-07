```java
public class MathExample {
    public static void main(String[] args) {
        // 絕對值
        System.out.println("絕對值: " + Math.abs(-5));

        // 向上取整
        System.out.println("向上取整: " + Math.ceil(4.3));

        // 向下取整
        System.out.println("向下取整: " + Math.floor(4.8));

        // 四捨五入
        System.out.println("四捨五入: " + Math.round(4.5));

        // 最大值
        System.out.println("最大值: " + Math.max(10, 20));

        // 最小值
        System.out.println("最小值: " + Math.min(10, 20));

        // 次方
        System.out.println("2的3次方: " + Math.pow(2, 3));

        // 平方根
        System.out.println("16的平方根: " + Math.sqrt(16));

        // 隨機數 (0.0 到 1.0 之間)
        System.out.println("隨機數: " + Math.random());

        // 三角函數
        System.out.println("sin(45度): " + Math.sin(Math.toRadians(45)));
        System.out.println("cos(60度): " + Math.cos(Math.toRadians(60)));
        System.out.println("tan(30度): " + Math.tan(Math.toRadians(30)));
    }
}

```

這些是Java Math類中一些常用的方法及其使用示例。每個方法都附有簡短的註釋說明其功能。您可以運行這個程式來查看每個方法的輸出結果。

這裡解釋一下一些關鍵方法：

1. `Math.abs()`: 返回參數的絕對值。
2. `Math.ceil()`: 向上取整,返回大於或等於參數的最小整數。
3. `Math.floor()`: 向下取整,返回小於或等於參數的最大整數。
4. `Math.round()`: 四捨五入到最接近的整數。
5. `Math.max()` 和 `Math.min()`: 返回兩個參數中的最大值或最小值。
6. `Math.pow()`: 計算一個數的次方。
7. `Math.sqrt()`: 計算平方根。
8. `Math.random()`: 生成一個0.0到1.0之間的隨機數。
9. 三角函數如 `Math.sin()`, `Math.cos()`, `Math.tan()` 等,需要注意它們的參數是弧度,所以經常與 `Math.toRadians()` 一起使用來轉換角度。

您是否需要我進一步解釋某個特定的方法,或者您對其他Math類的方法感興趣嗎?
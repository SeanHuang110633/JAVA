
Java中的FileReader和FileWriter確實是字元流，但它們的底層實現確實使用了位元組流。以下是詳細解釋：

1. 字元流vs位元組流：
   - FileReader和FileWriter屬於字元流（Character Stream）
   - 底層使用的是位元組流（Byte Stream）

2. 實現原理：
   - FileReader和FileWriter實際上是InputStreamReader和OutputStreamWriter的子類
   - 這些類在位元組流和字元流之間起到了橋樑的作用

3. 工作流程：
   - 讀取時，FileReader先通過底層的FileInputStream讀取位元組
   - 然後通過InputStreamReader將位元組轉換為字元
   - 寫入時，過程相反，FileWriter將字元轉換為位元組，然後通過FileOutputStream寫入

4. 編碼轉換：
   - 位元組到字元的轉換涉及編碼（如UTF-8、Big5等）
   - FileReader/FileWriter預設使用系統的預設編碼
   - 如果需要指定編碼，可以直接使用InputStreamReader/OutputStreamWriter

5. 優缺點：
   - 優點：對開發者友善，處理文字更方便
   - 缺點：相比直接使用位元組流，可能會有輕微的效能損失

如果您需要更多關於Java I/O流的資訊或者程式碼範例，我很樂意為您提供。
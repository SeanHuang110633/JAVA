+ 補充 : [[newProxyInstance方法的第一個參數]]
# 講解
## 準備
1. 被代理的對象(接口實現類) : 寫了好幾個專案的service -> serviceImp，終於有點知道為甚麼要分類了
![[Pasted image 20240929214505.png]]
2. 接口
![[Pasted image 20240929214310.png]]
## 實現
![[Pasted image 20240929213546.png]]
+ 返回值是代理，但代理也是實現star接口的一個實例(代理對象)
![[Pasted image 20240929214932.png]]
+ 這裡的需求就是實際上調用代理時的程式碼邏輯
+ 當代理對象調用其代理的方法時會指向invoke
![[Pasted image 20240929215235.png]]
+ invoke的參數一通常不太用
![[Pasted image 20240929215437.png]]
+ 測試類
![[Pasted image 20240929215600.png]]
![[Pasted image 20240929215645.png]]
![[Pasted image 20240929215716.png]]
![[Pasted image 20240929215728.png]]
![[Pasted image 20240929215757.png]]
# 實例 : myRPC
# 基本介紹
![[Pasted image 20240211151853.png]]
# 運作方式
![[Pasted image 20240211152904.png]]
+ 把自動提交設定成false，相當於開啟了事務
![[Pasted image 20240211152712.png]]
+ rollback()可以傳入一個savepoint對象，如果沒有默認回到開閉自動提交的地方
---
aliases:
  - Java,Obj,HSP
tags:
  - java
  - HSP
  - project
---
# 第二部分-新增功能
![[Pasted image 20231230132633.png]]
### 我的思路
1.當敵人坦克XY座標範圍有任何重疊時，就讓他停止移動，等待自動轉向
2.在Tank類裡面寫一個stopMove方法，回傳boolean，調用move前要確認stopMove值為false
==大失敗==

------------
![[Pasted image 20231230182302.png]]
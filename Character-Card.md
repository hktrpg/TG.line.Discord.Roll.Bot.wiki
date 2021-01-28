# HKTRPG角色卡
## 新角色卡範例

.char add name[Sad]~

state[HP:15/15;MP:8/8;SAN:25/99;護甲:1;DB:1d3;]~  

roll[投擲:cc 80 投擲;鬥毆: cc 50;魔法:1D4+[[1+{HP}]];小刀:1D4+{db}]~  

notes[筆記:這是測試,請試試在群組輸入 .char use sad;心靈支柱: 無]~  


## 群組使用範例 
.char use sad  
.ch 鬥毆  
.ch HP +3 MP 6 san -10 筆記  
.ch set 護甲 3  
.ch set 護甲  
dr .ch 魔法  

## 指令
### .char
.char Show - 可以顯示角色卡列表  
.char Show0 - 可以顯示0號角色卡內容 0可以用其他數字取代  
.char edit name[角色卡名字]~ - 可以以add的格式修改指定角色卡  
.char use 角色卡名字 - 可以在該群組中使用指定角色卡  
.char nonuse - 可以在該群組中取消使用角色卡  
.char delete 角色卡名字 - 可以刪除指定角色卡  
###   .ch 功能
在群組中使用.char use 指定角色卡後, 就可以啟動角色卡功能  
.ch set 項目名稱 新內容  直接更改內容  
.ch show - 顯示角色卡的state 和roll 內容  
.ch showall - 顯示角色卡的所有內容  
.ch 項目名稱 (+-數) - 可以立即對如HP進行加減運算  
.ch 項目名稱 項目名稱 - 沒有加減的話, 會單純顯示數據 
## 運算式 
state 是用來儲存浮動數據, 進行運算 如: .ch HP +3  
roll 是用來儲存擲骰指令, 快速使用 如 .ch 空手鬥毆  
注意項目名稱請不要有空格  
 {}符號可以用來指定state 的參數, 如{db} 就會變成 1d3  
 [[ ]] 可以進行簡單運算 如[[1+{HP}]] 就會變成 1+15 -> 16  
notes 是用來儲存數據, 以後可以查看 如 .ch 筆記  

## 群組使用範例  
.ch set 護甲 3  
.ch set 護甲  
.ch HP +3 MP 6 san -10 筆記  
.ch HP +3d6
.ch hp *3/2 
.ch 鬥毆  
dr .ch 魔法  
-----範例-----
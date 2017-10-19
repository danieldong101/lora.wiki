### Lora传输中数据波特率计算   
对应波特率计算手册的第28页有相应说明，列出的计算公式如下：   
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/cal1.png)   
但是根据上下文判断该公式并不正确，如下图所示手册里的表格里的数据，如果按照上面公式计算是不正确的。   
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/cal2.png)      
根据华普公司提供的一份文件https://github.com/danieldong101/lora/blob/master/LORA%20Symbol%20Rate.pdf   
按照这份文件里的计算公式计算的值跟手册上面表格里的数值能对应上，其正确公式为：  
``` 
DR=BW/(2^SF)/(overhead ratio) *SF  或者如下表示
DR = SF*(BW/2^SF)*CR 
```
比如：带宽是125K，SF=12，Error Coding=4/5,则速率Rs 计算公式为：   
125000/(4096\*1.25)\*12=292.97 和公式中的293 基本一致。   
再比如：带宽是125K，SF=6，Error Coding=4/5,则速率Rs 计算公式为：   
125000/(64\*1.25)\*6=9375 和公式中的9380 基本一致   




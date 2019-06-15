### Lora载波频率计算
通过下面两个公式计算载波频率
- 公式1   
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/lora4.png)   
Fstep - 表示频率计算步进值   
Fxosc - 使用的晶振频率

- 公式2    
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/lora5.png)     
FRF - 需要得到的载波频率值   
Frf(23,0) - 三个寄存器（RegFrfMsb，RegFrfMib，RegFrfLsb）表示的24位二进制数值   

例如：使用的晶振频率为32MHz，Frf(23,0)三个寄存器的值设置为（0x75, 0x80, 0x00）, 通过上面两个计算公式可以计算出载波频率为470MHz

$p(x^2) = 1$
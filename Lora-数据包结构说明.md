### 数据包格式
Lora模式下的数据包格式如下图所示，其中包含三个部分：**前导字节，报头（可选），数据域**。   
根据是否包含报头又分为两种格式：显示报头（有报头），隐式报头（无报头）    

![](https://raw.githubusercontent.com/wiki/danieldong101/lora/lora1.png)  
### 前导字节
1. 前导字节使收发两端数据同步，默认长度为12个符号位（symbol），通过寄存器PreambleLength可以设置其长度，寄存器设置数值范围为6\~65535，所以可设置的前导字节长度范围为10\~65539（在寄存器设置值的基础上+4）   
2. 通常情况下接收端和发送端的前导码长度应该相同，但是如果前导码长度未知或可能发生变化，则接收端的前导码长度应该设置为最大值。
### 报头
可通过寄存器RegModemConfig1的ImplicitHeaderModeOn位来设置其为显式报头或隐式报头
1. 显式报头（默认模式）包含如下信息：
- 数据域长度   
- 前向纠错编码率（最小为4/8）
- 可选的CRC校验（此处是报头字节的CRC校验还是数据域部分的CRC校验？）  

2. 隐式报头，在该种模式下需要手动设置收发两端的数据长度、编码率、CRC校验信息，另外需要注意的是当SF=6时，隐式报头为唯一可选模式
### 数据域部分CRC校验
数据域部分后面的CRC校验（payload CRC）是通过寄存器RegModemConfig2的RxPayloadCrcOn来设置使能和禁用的。而在显式和隐式两种格式下的使用是有所区别的：  
 
**显式模式下**，只需要设置发送端的RxPayloadCrcOn位，接收端当接收的数据域时，通过检测寄存器RegHopChannel的CrcOnPayload位来判断接收到的数据是否有CRC校验。    
例如当接收端接收到数据域时，接收端需要读取寄存器RegHopChannel的CrcOnPayload位，假如该位为“1”，说明发送来的数据有CRC校验，进而接收端需要检查PayloadCrcError标识来判断CRC校验是否正确；假如该位为“0”，说明发送来的数据没有CRC校验，接收端就不需要检查PayloadCrcError标识，这种情况下也就无法判断接收的数据是否正确。 
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/lora2.png)   
  
**隐式模式下**，需要在发送端和接收端同时设置RxPayloadCrcOn位。
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/lora3.png)     
在这两种模式下，无论通过哪种方式知道数据域部分存在CRC校验，都要通过检查PayloadCrcError标识来判断CRC校验是否正确。（**这句在手册里没有看到，是否可以这样理解？**）

### 数据域长度PayloadLength
在显示模式下，数据域长度保存在报头里面；隐式模式下数据域长度保存在寄存器REG_LR_PAYLOADLENGTH中，所以在隐式模式下，需要在发送端和接收端设置一直。     
在显示模式下，REG_LR_PAYLOADLENGTH设置需要发送的数据域长度，例如需要发送26个字节的数据长度，则需要先将REG_LR_PAYLOADLENGTH的值设置为26.

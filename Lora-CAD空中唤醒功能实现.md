1. 看一下手册里的page42

2. 通常情况下接收端和发送端的前导码长度应该相同，但是如果前导码长度未知或可能发生变化，则接收端的前导码长度应该设置为最大值。

3. 当出现上面提到的特殊情况时（但是如果前导码长度未知或可能发生变化，则接收端的前导码长度应该设置为最大值。），接收端前导码中断是在什么情况下产生的   

http://blog.csdn.net/zhufeng88/article/details/70555953    

4. 在CAD功能中使用前导码来唤醒终端，前导码在空中的时间计算如下：
```
公式1：Rs = BW/2^sf
公式2：Ts = 1/Rs
公式3：Tpreamble = （Npreamable + 4.25）*Ts
```
例如：带宽BW=125KHz， 扩频因子sf=7, 前导码长度设置为100（通过RegPreambleMsb、RegPreambleLsb设置，在设置基础上+4.25），则计算得到的前导码在空中的时间长度为0.106752s。   

5. CAD检测所需时间很短，具体时间取决于Lora的调制设置，下图针对特定配置下的检测时长，该时长为Symbol的整数倍。在CAD检测时间内，芯片在（2^sf+32）/BW秒中处于接收模式，其余时间则处于低功耗状态。   
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/lora8.png)    
该部分通过实践实验验证通过过，例如：sf=7, BW=125KHz, 经上图可知检测所需时间为1.9*Ts = 0.0019456s(其中Ts通过4中的计算公式得到），而在实际示波器中看到该时长也为0.002S左右。   
**实验方法**   
在开始CAD检测函数后面将某一个单片机管脚（如PA1）置高；而CADDetected管脚对应PA2，该管脚在CAD检测正确后也会置高，通过示波器查看这两个管脚对应上升沿的时间间隔即可。
http://blog.csdn.net/iotisan/article/details/56680022

6. 唤醒策略设计   
主机需要唤醒从机时，循环发送前导字节+地址，其中前导字节长度为10个Symbols，地址长度为2个Bytes。循环发送4.01S。    
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/lora9.png) 
从机在CAD检测（唤醒）和睡眠两种工作模式下切换，     
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/lora10.png) 
当从机才CAD检测阶段检测成功时（检测到有限的Symbol长度），即进入单次接收模式（第三中工作模式），在单次接收模式中如果接收到的地址字节（两个）与本机地址一致，则进入正式的接收模式，等待主机发送下一步指令。     
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/lora11.png) 
为了能够争取唤醒相应的终端，上面每个时间段需要满足特定的要求，
首先几个特定时间需要注意，发送一个Symbol的时间，发送一个bit的时间，


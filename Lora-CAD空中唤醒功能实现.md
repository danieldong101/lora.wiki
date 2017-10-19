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
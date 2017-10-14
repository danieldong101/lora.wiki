1. sx127x有两种重启方式：
- **断电重启**，在重新上电后需要等着10ms以上，才可以重新对芯片进行操作。
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/lora6.png)
- **手动重启**，将Nreset管脚拉低至少100us，等待5ms以上，才可以重新对芯片进行操作。
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/lora7.png)
1. Lora模式下有三种寄存器：配置寄存器、状态寄存器、FIFO数据缓冲区。

2. **配置寄存器** 在任何工作模式下都可读，只有在sleep和standby模式下才能写操作。

3. **状态寄存器** 接收操作时提供状态信息。

4. **FIFO数据缓冲区**
- 是一个包含256个字节的RAM空间，只有在LORA模式下使用。

- 在sleep工作模式下FIFO数据缓冲区被清空，且不可以进行读写操作。其他任何模式都可以读FIFO数据缓冲器。

- 当器件切换到除了sleep的其他操作模式时，FIFO数据缓存中的数据则保持不变，因而接收的数据包在控制器侧经过最简单的数据处理之后可以被重发出去。当一组新数据被写入已被占用的缓存单元时，FIFO数据缓存不能自行清空（除非器件被设置为睡眠模式）原有的数据，而只是“覆盖”这些数据。（**这就应该怎么理解？**）

- 每次切换到新的接收状态，都会清除上一次里的数据缓冲区的数据。因此当需要清除FIFO缓冲区里的数据时，就进行一次切换到接收状态操作。（**切换到sleep模式和切换到新的接收状态都会清楚缓冲区的数据？**）

- 默认情况下，接收和发送分别占用FIFO数据缓冲区的一半空间，接收地址为0x00（即RegFifoRxBaseAddr的值为0x00），发送地址为0x80（即RegFifoTxBaseAddr的值为0x00），同时由于数据缓冲区的地址的连续性，可以同时将RegFifoRxBaseAddr和RegFifoTxBaseAddr设置为0x00,也就是接收和发送共享256个字节的FIFO缓冲区

- 通过SPI接口读取或写入当前数据的FIFO数据缓存单元由地址指针RegFifoAddrPtr定义。因此，在进行任何读取或写入操作前，必须先将该指针初始化为对应的基地址。从FIFO数据缓存（RegFifo）读取数据或向FIFO数据缓存写入数据后，地址指针将自动增值。

- 在成功完成数据接收操作时，寄存器RegRxNbBytes会定义待写入数据的所占缓存单元的大小。寄存器RegPayloadLength则显示待发送数据所占用的缓存单元大小。在隐式报头模式下，寄存器RegRxNbBytes是无效的，因为此时有效负载字节数必须是已知的。而在显式报头模式下，接收缓存区的初始空间与所要接收的报头中携带的数据包长度一致。寄存器RegFifoRxCurrentAddr显示最后接收的数据包在FIFO数据缓存中的存储位置，因此通过将寄存器RegFifoAddrPtr指向寄存器RegFifoRxCurrentAddr，即可轻松读取该数据包。
- RegFifoTxBaseAddr：定义接收FIFO缓冲区的基础地址，也就是第一次接收数据包的保存在FIFO缓冲区的起始地址。
RegFifoRxCurrentAddr：定义当前接收到的数据包在FIFO缓冲区的起始地址。      
RegFifoRxByteAddr：定义下一次接收到的数据包在FIFO缓冲区的起始地址。   
![](https://raw.githubusercontent.com/wiki/danieldong101/lora/lora12.png) 
如上例中：将RegFifoTxBaseAddr设置为0x00,也就是第一次接收的起始地址是0x00，那么当Lora第一次成功接收到一个长度为18的数据包时，RegFifoRxCurrentAddr保存当前接收到数据包的起始地址，也就是0x00，而RegFifoRxByteAddr保存了下一次接收数据包保存的起始地址，也就是0x12。

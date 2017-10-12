1. 在lora模式下，有两个寄存器跟中断相关RegIrqFlagsMask和RegIrqFlags
- RegIrqFlagsMask屏蔽中断标志位，将相应位置“1”，屏蔽该中断，默认情况下所有中断是打开的
- RegIrqFlags中断标志位，当相应中断发生时，该中断标志位置“1”，写入“1”操作会将给标志位清除。
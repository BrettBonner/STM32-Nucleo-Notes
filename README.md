# STM32-Nucleo-Notes
# First starting in c
- Identify peripherals needed
- Find base addresses 
    - use RM0368 memory map, look up each peripheral
- Find register offsets
    - use RM0368 peripheral, find the register map table
- Define everything at top of file 
    - base addresses first, then registers using base + offset
- Enable the clock first in main()
    - RCC - always before anything
- Never assume a register bit is 0 just because you haven't touched it. Always clear the bits you're about to use, then set them to what you want.

GPIOA_MODER &= ~(3U << 10);
- pushes 2 bits (1's) down to pa5 (Where green LED is), '~' flips everything, leaving pa5 as guaranteed '00'

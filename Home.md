## Course program 

For previous course program refer to [link](https://github.com/edosedgar/stm32f0_ARM/wiki/Home\ Legacy.md)
If you want to contribute to the course, refer to [TODO tasks]() section.

| # | Lecture (in rus)                                      | Slides | Labs | Extra materials |
|:-:|:-----------------------------------------------------:|:------:|:---:|:---:|
|  | [Introduction. <br>](https://www.youtube.com/watch?v=qruwVBaNRsI&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=2)  |[eng](/edosedgar/stm32f0_ARM/blob/master/slides/00_Introduction.pdf) | | [Toolchain installation guide](https://github.com/edosedgar/stm32f0_ARM/wiki/Toolchain-installation) |
| Main system |
| 1 | [Toolchain. Blank project](https://www.youtube.com/watch?v=eMGKPx5rwMI&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=2)  | [rus](/edosedgar/stm32f0_ARM/blob/master/slides/01_ToolchainAndTemplate.pdf) | [blank](/edosedgar/stm32f0_ARM/blob/master/labs/01_blank) | [Blank project building](https://github.com/edosedgar/stm32f0_ARM/wiki/Blank-project-building)|
| 2 | [NVIC](https://www.youtube.com/watch?v=UZAuIxD40aA&index=6&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR)  | [rus](/edosedgar/stm32f0_ARM/blob/master/slides/04_GPIO.pdf) | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/05_Interrupts.NVIC.pdf) | [nvic](/edosedgar/stm32f0_ARM/blob/master/labs/05_nvic)  |
| 3 | [Memory map](https://www.youtube.com/watch?v=z8AqQY_WKKo&index=3&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR) | [rus](/edosedgar/stm32f0_ARM/blob/master/slides/02_Core.Memory_map.pdf)   |   [boot_gdb](https://github.com/edosedgar/stm32f0_ARM/wiki/Booting-with-gdb)  |   [Alternative way to program STM32](https://github.com/edosedgar/stm32f0_ARM/wiki/Alternative-way-to-program-STM32) |
| 4 | [CPU](https://www.youtube.com/watch?v=PP94Q0OYLkY&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=4) | [rus](/edosedgar/stm32f0_ARM/blob/master/slides/03_Clock_control.Reset.pdf) | [control_clock](/edosedgar/stm32f0_ARM/blob/master/labs/03_control_clock),<br> [reset](/edosedgar/stm32f0_ARM/blob/master/labs/03_reset) |
| Peripheral essentials |
| 5 | [GPIO](https://www.youtube.com/watch?v=ynBOKPnYlyY&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=5)  | [rus](/edosedgar/stm32f0_ARM/blob/master/slides/04_GPIO.pdf) | [gpio](/edosedgar/stm32f0_ARM/blob/master/labs/04_gpio) | [GPIO revisited](https://github.com/edosedgar/stm32f0_ARM/wiki/GPIO-revisited) |
| 6 | [I2C](https://www.youtube.com/watch?v=tihKsfD0ASM&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=13) | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/12_I2C.pdf) | [i2c_oled_display](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/12_i2c_oled_display) <br> [i2c_oled_sprites](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/12_i2c_oled_sprites) <br> [i2c_ext_eeprom](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/17_eeprom) | [SSD1306 driver tutorial](https://github.com/edosedgar/stm32f0_ARM/wiki/SSD1306-driver-tutorial) |
| 7 | [Universal synchronous <br> asynchronous receiver <br> transmitter (USART)](https://www.youtube.com/watch?v=zhOMC8MaYzU&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=10) | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/09_USART.pdf) | [usart_terminal](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/09_usart_terminal) <br> [usart_xprintf](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/09_usart_xprintf)| [Jupyter notebook installation](https://github.com/edosedgar/stm32f0_ARM/wiki/Jupyter-notebook-installation) |
| 8 | [Serial Peripheral <br> Interface (SPI)](https://www.youtube.com/watch?v=YVY8bGyaxyQ&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=14) | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/13_SPI.pdf) | [spi_shift_reg](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/13_spi_shift_reg) | |
| 9 | [Timers 1](https://www.youtube.com/watch?v=7iBBkNumYlo&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=8) | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/07_Timers._Part_1.pdf) | [timers_basics](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/07_timers_counter) <br> [timers_freq_meter](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/07_timers_inp_capture) | |
| 10 | [Timers 2](https://www.youtube.com/watch?v=hmySSeW2ifI&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=9) | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/08_Timers._Part_2.pdf) | [timers_encoder](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/08_timers_enc) <br> [timers_pwm_sound](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/08_timers_pwm) | |
| Real Time </br> Operating systems  |
| 11 | [EXTI. System Timer](https://www.youtube.com/watch?v=bVaeav9mZZ0&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=7) | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/06_EXTI.System_Timer.pdf) |  [exti_systick](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/06_exti_systick) | [Random stuff](https://github.com/edosedgar/stm32f0_ARM/wiki/Random-stuff) |
| 12 | [RTOS and FSM](https://www.youtube.com/watch?v=M3r9O8hkFYU&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=13) | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/16_FSM_OS.pdf) | [fsm_basic](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/16_fsm) <br> [rtos_basic](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/16_rtos_basic)  | [FSM & RTOS info](https://github.com/edosedgar/stm32f0_ARM/wiki/FSM-&-RTOS-information) |
| 13 | [FreeRTOS. <br> IPC](https://www.youtube.com/watch?v=tKg_iODVtS8&t=2s&index=3&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR) | rus | | |
| 14 | [FreeRTOS. <br> Processes](https://www.youtube.com/watch?v=1mz0zK0beT4&index=3&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR) | rus | | |
| Advanced topics | 
| 15 | [Low power <br> mode](https://www.youtube.com/watch?v=quSfUtmWDkQ&index=3&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR) | rus | | |
| 16 | [Direct memory <br> access (DMA)](https://www.youtube.com/watch?v=s3IZp51MYaY&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=11) | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/10_DMA.pdf) | |
| 17 |[Real time clock (RTC)](https://www.youtube.com/watch?v=_slIkjV81JY&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=12) | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/11_RTC.pdf) | [rtc_alert](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/11_rtc_alert) <br> [rtc_backup_regs]() | |
| 18 | [ADC <br> & DAC](https://www.youtube.com/watch?v=_fCVWvL6Eq8&t=1s&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=14) | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/14_ADC_DAC.pdf) | [adc_temp](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/14_adc_temp) <br> [dac](https://github.com/edosedgar/stm32f0_ARM/tree/master/labs/14_dac) | |
| 19 | [Libraries overview. <br> libopencm3](https://www.youtube.com/watch?v=MV67lL2_TxE&index=3&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR) | rus | | |
| 20 | [Designing STM32 <br> board from scratch](https://www.youtube.com/watch?v=ll8aRYekGlY&index=3&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR) | rus | | |

## Links to the main docs

1. The full details of the instruction set, programmer's model, and other topics (detailed) [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/armv6m_arm.pdf)
2. Cortex-M0 programmer's model, instruction details and general information about the architecture [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/cortex_m0_gug.pdf)
3. The timing information of the processor core, and implementation-related information [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/cortex_m0_trm.pdf)
4. STMicroelectronics version of Cortex-M0 core [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/smt32f0_pm.pdf)
5. General description of peripherals within chip  [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/stm32f0xx_rm.pdf)
6. STM32F051-specific information (like pinout) [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/stm32f051_family.pdf)
7. STM32F0Discovery description [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/stm32f0discovery.pdf)
8. Low Layer library description [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/cortex_m0_ll.pdf)
9. GDB commands cheat-sheet [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/GDB_commands.pdf)

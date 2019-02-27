# Introduction to embedded programming on STM32

## Table of content

| # | Title <br> (link to video in rus)                     | Slides | Lab | Doc |
|:-:|:-----------------------------------------------------:|:------:|:---:|:---:|
| 0 | [Introduction](https://www.youtube.com/watch?v=qruwVBaNRsI&index=1&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR)| [eng](/edosedgar/stm32f0_ARM/blob/master/slides/00_Introduction.pdf)   |      |      |
| 1 | [Toolchain. Blank project](https://www.youtube.com/watch?v=eMGKPx5rwMI&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR&index=2) | [rus](/edosedgar/stm32f0_ARM/blob/master/slides/01_ToolchainAndTemplate.pdf) | [blank](/edosedgar/stm32f0_ARM/blob/master/labs/01_blank) | [Toolchain installation guide](https://github.com/edosedgar/stm32f0_ARM/wiki/Toolchain-installation), <br> [Blank project building](https://github.com/edosedgar/stm32f0_ARM/wiki/Blank-project-building), <br> [Making your own repository]()  |
| 2 | [Core. Memory map](https://www.youtube.com/watch?v=z8AqQY_WKKo&index=3&list=PLhtMaaf_npBzsEQ94eGn5RnuE-VdGVObR) | [rus](/edosedgar/stm32f0_ARM/blob/master/slides/02_Core.Memory_map.pdf)   |      |   Alternative way to program STM32, <br>Flash memory in a nutshell <br> (see [here](https://github.com/edosedgar/stm32f0_ARM/wiki#appendix-or-out-of-scope-topics)) |
| 3 | Clock control. Reset                                  | [rus](/edosedgar/stm32f0_ARM/blob/master/slides/03_Clock_control.Reset.pdf) | [control_clock](/edosedgar/stm32f0_ARM/blob/master/labs/03_control_clock),<br> [reset](/edosedgar/stm32f0_ARM/blob/master/labs/03_reset) | [STM32CubeMX installation](https://github.com/edosedgar/stm32f0_ARM/wiki/STM32CubeMX-installation) |
| 4 | GPIO  | [rus](/edosedgar/stm32f0_ARM/blob/master/slides/04_GPIO.pdf) | [gpio](/edosedgar/stm32f0_ARM/blob/master/labs/04_gpio) | STM32F051-specific information <br> (see [here](https://github.com/edosedgar/stm32f0_ARM/wiki#proper-documentation)) |
| 5 | Interrupts. NVIC | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/05_Interrupts.NVIC.pdf) | [nvic](/edosedgar/stm32f0_ARM/blob/master/labs/05_nvic) | Interrupts. Explained <br> (see [here](https://github.com/edosedgar/stm32f0_ARM/wiki#appendix-or-out-of-scope-topics)) |
| 6 | EXTI. System Timer | [rus](https://github.com/edosedgar/stm32f0_ARM/blob/master/slides/06_EXTI.System_Timer.pdf) | | |

## Proper documentation

- The full details of the instruction set, programmer's model, and other topics (detailed) [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/armv6m_arm.pdf)
- Cortex-M0 programmer's model, instruction details and general information about the architecture [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/cortex_m0_gug.pdf)
- The timing information of the processor core, and implementation-related information [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/cortex_m0_trm.pdf)
- STMicroelectronics version of Cortex-M0 core [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/smt32f0_pm.pdf)
- General description of peripherals within chip  [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/stm32f0xx_rm.pdf)
- STM32F051-specific information (like pinout) [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/stm32f051_family.pdf)
- STM32F0Discovery description [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/stm32f0discovery.pdf)
- Low Layer library description [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/cortex_m0_ll.pdf)
- GDB commands cheat-sheet [[pdf]](/edosedgar/stm32f0_ARM/blob/master/docs/GDB_commands.pdf)

## Appendix or out of scope topics

- Making your own repository for any STM32 MCU from scratch
- How to handle Vdd, Vss etc? Breaking down pinout
- [Alternative way to program STM32](https://github.com/edosedgar/stm32f0_ARM/wiki/Alternative-way-to-program-STM32)
- Flash memory in a nutshell
- [Interrupts. Explained](https://github.com/edosedgar/stm32f0_ARM/wiki/Interrupts.-Explained)



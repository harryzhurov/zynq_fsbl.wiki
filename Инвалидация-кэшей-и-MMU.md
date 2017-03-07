## SCU, MMU, Cache

Следующий ход - SCU Invalidate All Rregisters in Secure State Register. Инвалидация всех ways на уровне SCU.
```asm
	/*invalidate scu*/
    ldr	r7, =0xf8f0000c
    ldr	r6, =0xffff
    str	r6, [r7]
```

Далее - инвалидация TLB, кэша инструкций, предсказателя ветвлений и переход к инвалидации кэша данных.
```asm
    /* Invalidate caches and TLBs */
    mov	r0,#0				/* r0 = 0  */
    mcr	p15, 0, r0, c8, c7, 0		/* invalidate TLBs */
    mcr	p15, 0, r0, c7, c5, 0		/* invalidate icache */
    mcr	p15, 0, r0, c7, c5, 6		/* Invalidate branch predictor array */
    bl	invalidate_dcache		/* invalidate dcache */
```

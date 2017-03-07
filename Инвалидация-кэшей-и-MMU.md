## SCU, MMU, Cache

Первое - SCU Invalidate All Rregisters in Secure State Register. Инвалидация всех ways на уровне SCU.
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

Подпрограмма `invalidate_dcache` выполняет инвалидацию кэша данных. Процессор Cortex-A9 не имеет инструкции, которая могла бы инвалидировать весь кэш данных, поэтому приходится инвалидировать по одной линии.

Первым делом определяется уровень кеша:

```asm
   mrc	p15, 1, r0, c0, c0, 1		/* read CLIDR */
   ands	r3, r0, #0x7000000
   mov	r3, r3, lsr #23			/* cache level value (naturally aligned) */
   beq	finished
```
Здесь из регистра `CLIDR` (Cache Level ID Register) сопроцессора `CP15` считывается значение, маскируется поле `LoUU` (Level of unification, uniprocessor, 29:27 биты), результат "нормализуется" - поле перемещается в младшие биты, после чего в результирующем регистре содержится уровень кэша (в нашем случае это значение равно 2).
Если уровень кэша 0, то инвалидация не производится и процессор переходит к выполнению эпилога подпрограммы.

....

## Инвалидация SCU, MMU, L1 Caches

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


> **ARMv7 Architecture Reference Manual**: LoUU, Level of unification, uniprocessor This field defines the last level of cache that must be cleaned or invalidated when cleaning or invalidating to the point of unification for the processor. As with LoC, the LoUU value is a cache level. If the LoUU field value is 0x0, this means that no levels of cache need to cleaned or invalidated when cleaning or invalidating to the point of unification. If the LoUU field value is a nonzero value that corresponds to a level that is not implemented, this indicates that all implemented caches are before the point of unification.

Затем, собственно, производится инвалидация кэша данных и возврат к продолжению инициализации:

```asm
	mov	r10, #0				/* start with level 0 */
loop1:
	add	r2, r10, r10, lsr #1		/* work out 3xcachelevel */
	mov	r1, r0, lsr r2			/* bottom 3 bits are the Cache type for this level */
	and	r1, r1, #7			/* get those 3 bits alone */
	cmp	r1, #2
	blt	skip				/* no cache or only instruction cache at this level */
	mcr	p15, 2, r10, c0, c0, 0		/* write the Cache Size selection register */
	isb					/* isb to sync the change to the CacheSizeID reg */
	mrc	p15, 1, r1, c0, c0, 0		/* reads current Cache Size ID register */
	and	r2, r1, #7			/* extract the line length field */
	add	r2, r2, #4			/* add 4 for the line length offset (log2 16 bytes) */
	ldr	r4, =0x3ff
	ands	r4, r4, r1, lsr #3		/* r4 is the max number on the way size (right aligned) */
	clz	r5, r4				/* r5 is the bit position of the way size increment */
	ldr	r7, =0x7fff
	ands	r7, r7, r1, lsr #13		/* r7 is the max number of the index size (right aligned) */
loop2:
	mov	r9, r4				/* r9 working copy of the max way size (right aligned) */
loop3:
	orr	r11, r10, r9, lsl r5		/* factor in the way number and cache number into r11 */
	orr	r11, r11, r7, lsl r2		/* factor in the index number */
	mcr	p15, 0, r11, c7, c6, 2		/* invalidate by set/way */
	subs	r9, r9, #1			/* decrement the way number */
	bge	loop3
	subs	r7, r7, #1			/* decrement the index */
	bge	loop2
skip:
	add	r10, r10, #2			/* increment the cache number */
	cmp	r3, r10
	bgt	loop1

finished:
	mov	r10, #0				/* swith back to cache level 0 */
	mcr	p15, 2, r10, c0, c0, 0		/* select current cache level in cssr */
	dsb
	isb

	bx	lr
```

Этот код вычисляет уровень кэша и производит в цикле инвалидацию кэша по схеме "way-line", т.е. проходит вложенный цикл (первый уровень - проход по ways, второй - проход по линиям). Для L1 кэша это 4 цикла по way и 256 циклов по линиям.

Фрагмент с `loop1` до `loop2` - обработка сведений о структуре кэшей, извлекаются параметры кэша текущего уровня (сколько way, сколько линий и т.д.). Фрагмент с `loop2` до `skip` выполняет собственно инвалидацию. Внешний цикл (`loop2`-`skip`) обрабатывает ways кэша, вложенный цикл (`loop3`-`bge loop3`) непосредственно инвалидирует линии кэша.

Код рассчитан на инвалидацию обоих уровней (L1 и L2), но реально при загрузке при первом вызове обрабатывается только L1 кэш, L2 неактивен - видимо потому, что он (L2  кэш) ещё не разрешён.

В конце производится переключение регистра, определяющего текущий уровень кэша, на значение, соответствующее уровню L1 (это актуально, если подпрограмма обрабатывала кэши разных уровней).

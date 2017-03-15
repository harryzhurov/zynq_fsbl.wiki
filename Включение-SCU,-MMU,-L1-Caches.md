## Включение SCU, MMU, L1 Caches

Первым делом включается `SCU`.

```asm
    /*set scu enable bit in scu*/
    ldr	r7, =0xf8f00000
    ldr	r0, [r7]
    orr	r0, r0, #0x1
    str	r0, [r7]
```

Здесь всё просто: `0xf8f00000` - это адрес регистра `SCU_CONTROL_REGISTER` из группы `mpcore`, младший бит этого регистра `SCU_enable`. Вышеприведённый код просто устанавливает этот бит, разрешая тем самым работу `SCU`.

Затем производится настройка регистра `TTBR0` из группы управления `MMU`:

```asm
    ldr	r0,=TblBase			/* Load MMU translation table base */
    orr	r0, r0, #0x5B			/* Outer-cacheable, WB */
    mcr	15, 0, r0, c2, c0, 0		/* TTB0 */
```

Здесь формируется значение регистра с последующей загрузкой непосредственно в регистр. Формат регистра:

|  31:x     | x-1:7    | 6       | 5   | 4:3 | 2   | 1 | 0       |
|-----------|----------|---------|-----|-----|-----|---|---------|
|  TTB Addr | Reserved | IRGN[0] | NOS | RGN | IMP | S | IRGN[1] |

TTB (Translation Table Base) Address занимает биты `31:x`, где `x = 14 - TTBCR.N`, а `TTBCR.N` согласно документации:

> **N, bits[2:0]** Indicate the width of the base address held in TTBR0. In TTBR0, the base address field is bits[31:14-N]. The value of N also determines: 
>
>* whether TTBR0 or TTBR1 is used as the base address for translation table walks. 
>* the size of the translation table pointed to by TTBR0. 
>
>N can take any value from 0 to 7, that is, from 0b000 to 0b111. When N has its reset value of 0, the translation table base is compatible with ARMv5 and ARMv6.

Значение по умолчанию `TTBCR.N` равно `0`, что соответствует `x = 14`, т.е. младшие 14 разрядов под биты адреса не используются и при формировании значения адреса предполагаются равными 0 (сама таблица трансляции должна быть выровнена на границу своего размера, т.е. в этом случае размер таблицы 16к и её размещение должно быть выровнено на границу 16к. Это даёт возможность использовать младшие биты для конфигурирования свойств `MMU`.

Остальные поля регистра `TTBR`:

>**NOS, bit[5]** 
>
>Not Outer Shareable bit. Indicates the Outer Shareable attribute for the memory associated with a translation table walk that has the Shareable attribute, indicated by TTBR0.S == 1: 
>
>* 0 Outer Shareable 
>* 1 Inner Shareable. 
>
>This bit is ignored when TTBR0.S == 0. ARMv7 introduces this bit. If an implementation does not distinguish between Inner Shareable and Outer Shareable, this bit is UNK/SBZP.
>
>**RGN, bits[4:3]** 
>
>Region bits. Indicates the Outer cacheability attributes for the memory associated with the translation table walks: 
>
>* 0b00 Normal memory, Outer Non-cacheable. 
>* 0b01 Normal memory, Outer Write-Back Write-Allocate Cacheable. 
>* 0b10 Normal memory, Outer Write-Through Cacheable. 
>* 0b11 Normal memory, Outer Write-Back no Write-Allocate Cacheable.
>
>**IMP, bit[2]**
>
>The effect of this bit is IMPLEMENTATION DEFINED. If the translation table implementation does not include any IMPLEMENTATION DEFINED features this bit is UNK/SBZP.
>
>**S, bit[1]**
>
>Shareable bit. Indicates the Shareable attribute for the memory associated with the translation table walks: 
>
>* 0 Non-shareable 
>* 1 Shareable.
>
>**IRGN, bits[6, 0], in an implementation that includes the Multiprocessing Extensions** 
>
>Inner region bits. Indicates the Inner Cacheability attributes for the memory associated with the translation table walks. The possible values of IRGN[1:0] are: 
>
>* 0b00 Normal memory, Inner Non-cacheable. 
>* 0b01 Normal memory, Inner Write-Back Write-Allocate Cacheable. 
>* 0b10 Normal memory, Inner Write-Through Cacheable. 
>* 0b11 Normal memory, Inner Write-Back no Write-Allocate Cacheable.

Таким образом, значение `0x5B` == 0`b01011011` соответствует значениям полей:

| Name |  Value | Description |
|------|--------|-------------|
| IRGN | 0b11   | Normal memory, Inner Write-Back no Write-Allocate Cacheable.|
| S    | 1      | Shareable |     
| IMP  | 0      | MMU not include any IMPLEMENTATION DEFINED features |
| RGN  | 0b11   | Normal memory, Outer Write-Back no Write-Allocate Cacheable.|
| NOS  | 0      | Outer Shareable |

Затем идёт настройка `MMU domain`:

```asm
    mvn	r0,#0				/* Load MMU domains -- all ones=manager */
    mcr	p15,0,r0,c3,c0,0
```
Тут всё ясно из комментария.

Следующий ход - включение `MMU` и обоих кэшей:

```asm
    /* Enable mmu, icahce and dcache */
    ldr	r0,=CRValMmuCac
    mcr	p15,0,r0,c1,c0,0		/* Enable cache and MMU */
    dsb					/* dsb	allow the MMU to start up */
    isb					/* isb	flush prefetch buffer */
```

Здесь в `SCTRL` (это CP15 c1, c0) загружается значение `0x1005`, что соответствует установке битов `I` (кэш инстнукций), `C` (кэш данных и унифицированный кэш) и `M` (`MMU`). Согласно документации:

>**In ARMv7:**
>
>* **SCTLR.C** enables or disables all data and unified caches for data accesses, across all levels of cache visible to the processor. It is IMPLEMENTATION DEFINED whether it also enables or disables the use of unified caches for instruction accesses.
>
>* **SCTLR.I** enables or disables all instruction caches, across all levels of cache visible to the processor.

Т.е. биты включения/выключения кэшей работают глобально "сквозь" все уровни кэшей.

Иницализация `ACTL`.

```asm
    /* Write to ACTLR */
    mrc	p15, 0, r0, c1, c0, 1		/* Read ACTLR*/
    orr	r0, r0, #(0x01 << 6)		/* set SMP bit */
    orr	r0, r0, #(0x01 )		/* Cache/TLB maintenance broadcast */
    mcr	p15, 0, r0, c1, c0, 1		/* Write ACTLR*/
```

Этот код устанавливает в регистре `ACTRL` Cortex-A9 биты `SMP` и `FW`.

|  Name |  Description |
|-------|--------------|
|`SMP`  | Signals if the Cortex-A9 processor is taking part in coherency or not. In uniprocessor configurations, if this bit is set, then Inner Cacheable Shared is treated as Cacheable. The reset value is zero.| 
| `FW`  | Cache and TLB maintenance broadcast:<ul><li>0 Disabled. This is the reset value.</li><li>1 Enabled.</li></ul>RAZ/WI if only one Cortex-A9 processor is present.|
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

>* whether TTBR0 or TTBR1 is used as the base address for translation table walks. 
>* the size of the translation table pointed to by TTBR0. 

>N can take any value from 0 to 7, that is, from 0b000 to 0b111. When N has its reset value of 0, the translation table base is compatible with ARMv5 and ARMv6.

Значение по умолчанию `TTBCR.N` равно `0`, что соответствует `x = 14`? т.е. младшие 14 разрядов под биты адреса не используются и при формировании значения адреса предполагаются равными 0. Это даёт возможность использовать младщие биты для конфигурирования свойств `MMU`.
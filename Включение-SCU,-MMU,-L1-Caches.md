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


## Дополнительная инициализация процессора

```asm
/* Clear cp15 regs with unknown reset values */
    mov	r0, #0x0
    mcr	p15, 0, r0, c5, c0, 0	/* DFSR */
    mcr	p15, 0, r0, c5, c0, 1	/* IFSR */
    mcr	p15, 0, r0, c6, c0, 0	/* DFAR */
    mcr	p15, 0, r0, c6, c0, 2	/* IFAR */
    mcr	p15, 0, r0, c9, c13, 2	/* PMXEVCNTR */
    mcr	p15, 0, r0, c13, c0, 2	/* TPIDRURW */
    mcr	p15, 0, r0, c13, c0, 3	/* TPIDRURO */

/* Reset and start Cycle Counter */
    mov	r2, #0x80000000		/* clear overflow */
    mcr	p15, 0, r2, c9, c12, 3
    mov	r2, #0xd		/* D, C, E */
    mcr	p15, 0, r2, c9, c12, 0
    mov	r2, #0x80000000		/* enable cycle counter */
    mcr	p15, 0, r2, c9, c12, 1

    bx	lr
```
Действия в первой части понятны из комментариев. Во второй части:

| Instruction | Register | Description |
|-------------|----------|-------------|
| mcr	p15, 0, r2, c9, c12, 3 | PMOVSR | Overflow Flag Status Register. Запись `0x80000000`<br>сбрасывает бит `C`, который является флагом<br>переполнения счётчика циклов (Cycle Counter) | 
| mcr	p15, 0, r2, c9, c12, 0 | PMCR | Performance Monitor Control Register. Запись `0xd` означает:<ul><li>E: All counters enabled</li><li>C: Cycle counter reset</li><li>D: Cycle counter clock divider, 1 = PMCCNTR counts once<br>every 64 cycles, 0 = PMCCNTR counts every clock cycle</li></ul>|
| mcr	p15, 0, r2, c9, c12, 1 | PMCNTENSET | Performance Monitors Count Enable Set register.<br>Запись значения `0x80000000` устанавливает бит `C`,<br>который включает `PMCCONTR` cycle counter.|


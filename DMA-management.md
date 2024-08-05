# DMA in Sentry

## Generic model

DMA in sentry is based on:

- a GPDMA driver, at bsp level, with a generic high level API
- a DMA manager, responsible for associating GPDMA driver with syscalls, so that various DMA-related syscalls are properly handled and emitted to driver level
- a DMA interrupt subsystem, that is decomposed between:
   - GPDMA driver: low level interrtupt handling at GPDMA IP level
   - ASM-Cortex-M level: IT handler entrypoint link. By now, there is a single userisr_handler(), hold by interrupt manager, for all non-kernel IT

To note: DMA is a particular IP in terms of interrupt mgmt, as there is - typically - one interrupt per channel, and a complete (potentially non-contiguous - interrupt set that target the GPDMA controller.

Note: do we consider that there is a single GPDMA controller per kernel instance ?

while `userisr_handler(frame, IRQn)` is designed upon the fact that an IRQn is associated to a device handle which is owned by a task, DMA interrupt do not match this model. As a consequence, at Default_Handler (entrypoint) level, there are multiple way to handle DMAs:

## DMA handler mode 1:

Default Handler use a LUT instead of a switch case. This LUT only contains, at boot time, the usual ARCH-level handlers (fault, SVC), and
a 'invalid_handler` for all others

- device manager, for each declared device, register the corresponding interrupt, by declaring userisr_handler() to be called for the corresponding IT (something like interrupt_declare_userisr(IRQn);

- GPDMA driver, for each of its own IT lines, register a DMA handler, by declaring user_gpdma_handler() to be called

In that very case:

- userisr_handler() and user_gpdma_handler() are asm-cortex-m handlers (hold in handler.c) and are responsible for:
   - userisr: check ownership (devh) and permission, and push back irqh to userspace
   - dma: check ownership (dmah) and permission, and push back irqh to userspace

All usual IRQ-related informations (channel status, etc.) need to be read through syscall API (sys_dma_get_chan_status(), and so on)

ARCH-related dma_handler() should be implemented in interrupt manager, and call manager dma manager to get back dma-related descriptors

To note:

- Any unregistered IRQn lead to invalid_handler() by default, and thus panic
- the number of GPDMA controllers can be bigger than one, as the GPDMA driver is free to declare from one to multiple controller(s) interrupt lines
- do user_gpdma_handler() needs to interract with GPDMA upper API (for what ?) or does it only push up the irqh value.

This means that a LUT must be set at build time, and include a getter() and setter() API to declare interrupts.
This allows the enable/disable DMA support (starting with CONFIG_HAS_GPDMA flag)


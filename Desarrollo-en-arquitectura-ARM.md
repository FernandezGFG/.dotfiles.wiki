# Toolchain para EDU-CIAA NXP
*Explicar mejor que es cada cosa*

En general, el toolchain es el conjunto de paquetes que se obtiene con `pacman -Ss arm-none-eabi*`. Específicamente son los siguientes:

- `arm-none-eabi-gcc`: The GNU Compiler Collection - cross compiler for ARM EABI (bare-metal) target
- `arm-none-eabi-binutils`: A set of programs to assemble and manipulate binary and object files for the ARM EABI (bare-metal) target
- `arm-none-eabi-gdb`: The GNU Debugger for the ARM EABI (bare-metal) target
- `arm-none-eabi-newlib`: A C standard library implementation intended for use on embedded systems (ARM bare metal)

Además, es necesario el debugger "On-Chip" *OpenOCD*:

- `openocd`: Debugging, in-system programming and boundary-scan testing for embedded target devices
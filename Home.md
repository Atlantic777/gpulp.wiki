Welcome to the gpulp wiki!

# High level roadmap

* implement features in C
* build end to end tests in C
* ASM interpreter
* gpulp compiler
* gpulp emulator
* VHDL implementation

## gpulp features
* blit
* stretch and blit
 * bilinear
 * gravity
 * icbi & nedi
* culling

## Simple GUI framework
* draw a window <- what is a window?

## ASM interpreter
* transform algorithms to simple ASM
* Maybe JIT?

## Build compiler
* subset of C
* clang as frontend
* how to write llvm backend

## Build whole emulator
* framebuffer as memory
* memory access (it's RISC like)
* clock/heartbeat
* code segment
* data segment
* supervisor processor
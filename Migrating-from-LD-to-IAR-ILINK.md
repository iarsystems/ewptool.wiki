There is no international ISO standard for linker configuration files. This gives flexibility for each implementation to provide special-use options. 

When you first [select a target](Target-device-selection) in IAR Embedded Workbench, you are selecting a default linker configuration for the selected device.

However, there are situations where a custom linker configuration might be required. The IAR ILINK Configuration syntax is simple and intuitive once you get acquainted to it. See [The linker configuration file (Arm)](https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/the-linker-configuration-file.html).

Below you will find examples showing fragments of linker configuration files outlining some of the most important differences between the GNU Linker (`ld`) configurations and their IAR ILINK Linker (`ilink<target>`) counterparts.

## Application entry point

<table>
  <tr>
    <th>GNU</th><th>IAR</th>
  </tr>
  <tr>
    <td>

```
ENTRY(Reset_Handler)            
```
   </td>
   <td>
Automatically to points to <b>__iar_program_start</b>.<br>Can be overriden using the linker option <b>--entry Reset_Handler</b> or<br>via Project's Linker Options in the IDE.
  </td>
  </tr>
</table>

## Stack and Heap

<table>
  <tr>
    <th>GNU</th><th>IAR</th>
  </tr>
  <tr>
    <td>

```
_estack = 0x20010000;
_Min_Heap_Size = 0x1000;
_Min_Stack_Size = 0x1000;       
```
   </td>
   <td>

```
/* Define STACK and HEAP blocks */
define block CSTACK with alignment = 8, size = 0x1000 { };    
define block HEAP   with alignment = 8, size = 0x1000 { };
```
  </td>
  </tr>
</table>

## Memory regions

<table>
  <tr>
    <th>GNU</th><th>IAR</th>
  </tr>
  <tr>
    <td>

```
MEMORY
{
 FLASH (rx): ORIGIN = 0x08000000, LENGTH = 256K
 RAM  (xrw): ORIGIN = 0x20000000, LENGTH = 64K
 MEM1  (rx): ORIGIN = 0x60000000, LENGTH = 1M
}
```
   </td>
   <td>

```
define memory mem with size = 4G;
define region FLASH = mem:[from 0x08000000 size 256k];    
define region RAM   = mem:[from 0x20000000 size 64k];
define region MEM1  = mem:[from 0x60000000 size 1M];
```
  </td>
  </tr>
</table>


## Section allocation

<table>
  <tr>
    <th>GNU</th><th>IAR</th>
  </tr>
  <tr>
    <td>

```
SECTIONS
{
 .isr_vector :
 {
  . = ALIGN(4);
  KEEP(*(.isr_vector))
  . = ALIGN(4);
 } >FLASH

 .sidata = .;

 .data : AT ( _sidata )
 {
  . = ALIGN(4);
  _sdata = .;
  *(.data)
  *(.data*)
  . = ALIGN(4);
  _edata = .;
 } >RAM

 ._user_heap_stack :
 {
  . = ALIGN(4);
  . = . + _Min_Heap_Size;
  . = . + _Min_Stack_Size;
  . = ALIGN(4);
 } >RAM
}
```
   </td>
   <td>

```
initialize by copy { rw };
do not initialize  { section .noinit };

place at address mem:0x08000000 { ro section .intvec };

place in FLASH { ro };
place in RAM   { rw,
                 block CSTACK,
                 block HEAP };
```
  </td>
  </tr>
</table>



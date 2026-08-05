All IAR C/C++ compilers provide language extensions to allow programmers to be more productive, and to allow fine control over the code generation process. Language extensions can be classified in the following way:
* Generic extensions, not targeted to any architecture, but providing some feature seen to be missing in the language (e.g. inline functions in C, macros that can return values).
* Extensions designed to allow the programmer to control the placement of code and/or data (e.g. definition of the owning section).
* Extensions to provide special 'attributes' to functions or data to change the way they are treated by the compiler (e.g. interrupt handler functions, packed structures).
* Extensions to provide access to low level programming (in line assembler and intrinsic functions).

The extensions can be implemented as one or more of the following:
* **Keywords**: Very commonly used features (such as inline functions, or inline assembler) warrant a keyword to enable clear code to be written. The number of extended keywords is usually restricted to limit 'namespace pollution'.
* **Attributes** set via a single `__attribute__` keyword: This mechanism allows any number of attributes to be applied to the definition of a data object or function using a single extended keyword. This is usually the approach used with the GNU C Compiler.
* **`#pragma` directives**: These look like pre-processor directives, and have implementation specific behavior. They have the advantage of not requiring any new keywords to support extended features, but suffer from the fact that they cannot be used in macros (like other directives), and usually toggle a feature on/off for the rest of the file, or until another #pragma directive is used to change the behavior.


### Supported GCC attributes
In extended language mode, which can be activated with `#pragma language=extended`, the IAR C/C++ Compiler automatically supports a selection of GCC-style attributes using the `__attribute__((attribute-list))` syntax, significantly reducing migration efforts.

- [Supported GCC attributes][gcc-attrib-arm] in IAR C/C++ Compiler for Arm v10.1x.x.
- [Supported GCC attributes][gcc-attrib-rh850] in IAR C/C++ Compiler for Renesas RH850 v3.2x.x.
- [Supported GCC attributes][gcc-attrib-riscv] in IAR C/C++ Compiler for RISC-V v3.4x.x.
- [Supported GCC attributes][gcc-attrib-rl78] in IAR C/C++ Compiler for Renesas RL78 v5.2x.x.
- [Supported GCC attributes][gcc-attrib-rx] in IAR C/C++ Compiler for Renesas RX v5.2x.x.

<!-- links -->
[gcc-attrib-arm]: https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/extended-keywords/supported-gcc-attributes.html
[gcc-attrib-rh850]: https://docs.iar.com/ewrh850/3.2x/en/iar-c-c---development/extended-keywords/supported-gcc-attributes.html
[gcc-attrib-riscv]: https://docs.iar.com/ewriscv/3.4x/en/iar-c-c---development/extended-keywords/supported-gcc-attributes.html
[gcc-attrib-rl78]: https://docs.iar.com/ewrl78/5.2x/en/iar-c-c---development/extended-keywords/supported-gcc-attributes.html
[gcc-attrib-rx]: https://docs.iar.com/ewrx/5.2x/en/iar-c-c---development/extended-keywords/supported-gcc-attributes.html


### Summary of IAR Extended Keywords

- [Summary of extended keywords][iar-extended-kw-arm] in IAR C/C++ Compiler for Arm v10.1x.x.
- [Summary of extended keywords][iar-extended-kw-rh850] in IAR C/C++ Compiler for Renesas RH850 v3.2x.x.
- [Summary of extended keywords][iar-extended-kw-riscv] in IAR C/C++ Compiler for RISC-V v3.4x.x.
- [Summary of extended keywords][iar-extended-kw-rl78] in IAR C/C++ Compiler for Renesas RL78 v5.2x.x.
- [Summary of extended keywords][iar-extended-kw-rx] in IAR C/C++ Compiler for Renesas RX v5.2x.x.

<!-- links -->
[iar-extended-kw-arm]: https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/extended-keywords/summary-of-extended-keywords.html
[iar-extended-kw-rh850]: https://docs.iar.com/ewrh850/3.2x/en/iar-c-c---development/extended-keywords/summary-of-extended-keywords.html
[iar-extended-kw-riscv]: https://docs.iar.com/ewriscv/3.4x/en/iar-c-c---development/extended-keywords/summary-of-extended-keywords.html
[iar-extended-kw-rl78]: https://docs.iar.com/ewrl78/5.2x/en/iar-c-c---development/extended-keywords/summary-of-extended-keywords.html
[iar-extended-kw-rx]: https://docs.iar.com/ewrx/5.2x/en/iar-c-c---development/extended-keywords/summary-of-extended-keywords.html
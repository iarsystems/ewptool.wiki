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

- [Supported GCC attributes](https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/extended-keywords/supported-gcc-attributes.html) in IAR C/C++ Compiler for Arm v10.1x.x.
- [Supported GCC attributes](https://docs.iar.com/ewriscv/3.4x/en/iar-c-c---development/extended-keywords/supported-gcc-attributes.html) in IAR C/C++ Compiler for RISC-V v3.4x.x.


### Summary of IAR Extended Keywords

- [Summary of extended keywords](https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/extended-keywords/summary-of-extended-keywords.html) in IAR C/C++ Compiler for Arm v10.1x.x.
- [Summary of extended keywords](https://docs.iar.com/ewriscv/3.4x/en/iar-c-c---development/extended-keywords/summary-of-extended-keywords.html) in IAR C/C++ Compiler for RISC-V v3.4x.x.
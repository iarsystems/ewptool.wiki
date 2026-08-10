When migrating from GNU to IAR, you might face a major difference in the way the two compilers present their diagnostics.

Whereas with GNU you need to enable the warnings you want by compiling with `-W*` flags, IAR is fully verbose from the start. The IAR C/C++ Compiler will give you all of its diagnostics (both warnings and errors) related to the C and/or C++ language standards, except for those you explicitly choose to suppress.

With IAR, diagnostics can be easily suppressed by using [`#pragma diag_suppress`][iccarm-suppress-pragmas] within the code, or else, via the [`--diag_suppress`][iccarm-suppress-opt] compiler option at your discretion.

<!-- links -->
[iccarm-suppress-pragmas]: https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/pragma-directives/descriptions-of-pragma-directives/diag_suppress.html
[iccarm-suppress-opt]: https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/compiler-options/descriptions-of-compiler-options/--diag_suppress.html

### Example
When a source file gives you `Warning[Pe177]: variable "dummy" was declared but never referenced`, you can suppress it using `icc<target> ... --diag_suppress=Pe177` during compilation.

Building a project in which the compiler issues no errors or warnings means that its source code conforms to the C (and/or C++) language specification(s).

## Static Analysis
The C and C++ language specifications include undefined behavior (UB). Embedded systems projects that are under a certification burden may need to use a subset of the C and/or C++ languages that consists only of constructs considered safe to use, treating UB as a violation.

Over the years, the industry has defined many coding standards focused on safety, reliability, and portability for the C and C++ languages. Some of the most popular are:
- MISRA (Motor Industry Software Reliability Association)
- CERT (Computer Emergency Response Team)

These coding standards contain hundreds of rules, which would be burdensome for a programmer to check manually. IAR offers [C-STAT][web-cstat], which is highly integrated with the IAR Compiler and automates the task of analyzing source code and reporting on compliance with coding standards.

<!-- links -->
[web-cstat]: https://docs.iar.com/ewarm/10.1x/en/c-stat--static-analysis/c-stat--for-static-analysis.html

It is recommended to always run the C-STAT analysis __after__ a successful compilation, as a 2nd pass, so that *valid* C/C++ source code deviating from the selected coding standard(s) can be revealed. Note, however, that there can sometimes be overlap: a rule may trigger a warning for something the compiler has already diagnosed.

Using a static code analyzer is not only for projects under a certification burden but also for any embedded software project in which improved robustness and quality are desired. For that reason, IAR C-STAT includes its standard checks, a collection of rules that IAR considers the bare minimum for **any** embedded software project.

### Suppressing C-STAT warnings
A project might rely on third-party libraries that fall outside the scope of the analysis.

In such cases, it is possible to use C-STAT [directives][docs-cstat-directives] to disable specific checks (or groups of checks) on the source code of your choosing.

<!-- links -->
[docs-cstat-directives]: https://docs.iar.com/ewarm/10.1x/en/c-stat--static-analysis/c-stat--for-static-analysis/descriptions-of-compiler-extensions-for-c-stat/c--stat-directives-in-comments.html

### Example
The `//cstat op [+|-]tag` option can be used for leaving library headers outside the analysis scope:
```c
/* suppress a group of C-STAT warnings from provided header files */
//cstat -MISRAC2012*

#include "stm32f4xx_hal.h"
#include "gpio.h"
#include "adc.h"

/* re-enable C-STAT warnings after this point in the code... */
//cstat +MISRAC2012*
```

## Recommended settings
Now that you have a better understanding of how a compiler’s diagnostics differ from static analysis, we can look at an equivalence list between GNU and IAR. The following list represents a general overview, containing a strong but non-exhaustive warning set. 

### `-Wall`
Turns on many individual warnings (e.g., `-Waddress`, `-Wformat=1`, `-Wunused`, `-Wuninitialized`, `-Wparentheses`, `-Wreturn-type`, etc.). By default, the IAR Compiler will warn you about unused, initialized variables or missing return types, whereas IAR C-STAT with the MISRA C:2012 rules will suggest parentheses for clarity:
```c
#include <stdio.h>

int foo(int x) {
  if (x > 0)
    return 5;
}  // Warning[Pe940]: missing return statement at end of non-void function "foo".

int main(void) {
  int x;  // Warning[Go029]: Variable "x" is used uninitialized at this location in the sourcecode.
  int a = foo(0), b = 10, c = 20;
  
  if (a || b && c) { // Severity-Medium[MISRAC2012-Rule-12.1]:Suggest parentheses around `b && c' for clarity.
    printf("true\n");
  }

  return x;
}
```

### `-Wextra`
Warns about unused parameters (when combined with `-Wunused`), missing field initializers, type limits in comparisons, empty statements, etc. IAR C-STAT with MISRA C:2012 will warn you by default:
```c
struct Point {
  int x;
  int y;
  int z;
};

int main(void) {
  struct Point p = {1, 2}; // Severity-Medium[MISRAC2012-Rule-9.2]:
                           // Not all initializers are explicitly enclosed in braces.
  return p.x + p.y + p.z;
}
```

### `-Wunused-result` 
Warns when the return value of a function marked with the `warn_unused_result` attribute is ignored. IAR C-STAT with MISRA C:2012 will warn you by default, not requiring the GCC attribute:
```c
#include <stdio.h>

#ifndef __ICCARM__
__attribute__((warn_unused_result))
#endif
int important(void) {
  return 42;
}

int main(void) {
  important(); // Severity-Low[MISRAC2012-Rule-17.7]:The return value of this call to `important()' is discarded.
}
```

### `-Wshadow`
Warns whenever a local variable or type declaration **shadows** another variable, parameter, type, class member (C++), or when a built-in function is shadowed. IAR C-STAT with its standard checks will warn you by default:
```c
int x = 10;

int main(void) {
  int x = 20; // Severity-Medium[RED-local-hides-global]:variable `x' clashes with global variable `x'
  return x;
}
```

### `-Wconversion`
Warns about **implicit conversions** that may alter a value, such as, between floating-point and integer types, or between signed and unsigned integers. The IAR Compiler will warn about the implicit conversion from floating point to integer. IAR C-STAT will warn you about narrowing double to float:
```c
#include <math.h>

int main(void) {
  double d = 3.14;
  int i = d;           // Warning[Pa093]: implicit conversion from floating point to integer
  float f = sqrt(d);   // Severity-Medium[MISRAC2012-Rule-10.3]:Implicit conversion from double [...] to float.
  return i + (int)f;
}
```

### `-Wnull-dereference`
Warns about code paths leading to **dereferencing a null pointer** (UB). Use C-STAT's standard checks for detecting null dereference:
```c
int main(void) {
  int *p = 0;
  return *p;  // Severity-High[PTR-null-assign]:Pointer `p' is assigned NULL, then dereferenced.
}
```

### `-Wdouble-promotion`
Warns when a `float` value is **implicitly promoted** to `double`. IAR C-STAT with MISRA C:2012 will warn you by default:
```c
float f = 1.0f;

float compute(float a) {
  return a * 2.0; // Severity-Medium[MISRAC2012-Rule-10.3]:Implicit conversion from [...] 64-bit float to narrower [...] type.
}

int main(void) {
  return (int)compute(f);
}
```

### `-Wformat=2`
Enables stricter checking of `printf()`/`scanf()`-style format strings. IAR C-STAT will warn about the string literal being assigned to a non-const object:
```c
#include <stdio.h>

int main(void) {
  char *fmt = "%s";
  printf(fmt, "hello"); // Severity-Low[MISRAC2012-Rule-7.4_a]:A string literal `"%s"' is assigned to a non-const object.
}
```

### `-Wundef`
Warns if an **undefined identifier** is used in an `#if` or `#elif` preprocessor directive. Neither the IAR Compiler nor IAR C-STAT will warn you about this. A proposed workaround to get a warning at compile time is to implement the corresponding `#warning` directive:
```c
#if !defined(UNDEFINED_MACRO)
#warning UNDEFINED_MACRO not defined.
#endif
#if UNDEFINED_MACRO
    int x = 1;
#else
    int x = 0;
#endif

int main(void) {
    return x;
}
```

### `-Wduplicated-cond`
Warns about **duplicated conditions** in an `if()-else()-if()` chains. There is no IAR counterpart at the moment.

### `-Wlogical-op`
Warns about **suspicious uses of logical operators** (`&&`, `||`). The IAR Compiler will warn you about identical operands **by default**. IAR C-STAT will warn you about clashing integer types with boolean types:
```c
int main(void) {
  int a = 5;
  if (a < 0 && a < 0) {  // Warning[Pa134]: left and right operands are identical
    return 1;
  }
  if (a && 64) {  // Severity-Medium[MISRAC2012-Rule-10.1_R2]:The operand `a' has essential type signed 32-bit int, but should be Essentially Boolean.
                  // Severity-Medium[MISRAC2012-Rule-10.1_R2]:The operand `64' has essential type signed 8-bit int, but should be Essentially Boolean.
    return 2;
  }
}
```

In summary, the C Language Specification is permissive. After compiling, always consider a static analyzer encompassing the appropriate rule set for your embedded software project.

>[!NOTE]
>The above results were obtained using IAR Embedded Workbench for Arm version 10.10.1.
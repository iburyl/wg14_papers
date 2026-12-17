# Optional two-component floating types for C

| Field | Value |
| --- | --- |
| Document | Working design and integration draft; WG14 number not assigned |
| Date | 2026-12-17 |
| Authors | Nikita Astafev — NVIDIA |
| | Ilya Burylov — NVIDIA — [burylov@gmail.com](mailto:burylov@gmail.com) |
| | Andrey Kolesov — NVIDIA |
| | Tue Ly — Google — [lntue@google.com](mailto:lntue@google.com) |
| Audience | ISO/IEC JTC 1/SC 22/WG 14 |
| Status | Preferred design for discussion; not adoption-ready wording |

## Abstract

This paper develops optional language support for binary32-based float-float
and binary64-based double-double arithmetic, named `_FloatFloat` and
`_DoubleDouble`. It accompanies the
[motivation paper](N_float_float_motivation.md). That paper leaves the form of
support open; this paper selects language arithmetic types as the preferred
integration path.

The proposed packaging follows the integration approach of
[N2601, *IEC 60559 interchange and extended types*](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2601.pdf):
an optional normative annex, coordinated language edits, and library support.
The numerical contract is specified here independently. A two-component type
does not become an IEC 60559 extended format merely by being a real floating
type in C.

Section 5 records design decision open to discussion with the
preferred choice, alternatives.
Section 3 gives candidate normative wording for that choice.

## 1. Preferred direction

The preferred design is:

1. Two optional, distinct real floating types, available independently, with
   ordinary C operators, initialization, assignment, casts, and generic selection.
2. Fixed binary32/binary64 component formats, independently of what the C names
   `float`, `double`, and `long double` denote on a particular implementation.
3. Canonical high/low values, with semantic component access but no prescribed
   structure layout, byte order, calling convention, or wire encoding.
4. Round-to-nearest, ties-to-even component normalization; bounded-error basic
   arithmetic rather than a requirement for correctly rounded composite results.
5. FF/DD operations follow their specified rounding policy regardless of
   the caller’s selected rounding mode. Floating-point exception flags describe
   the overall FF/DD operation; intermediate component calculations do not
   independently affect the caller’s flags.
6. Value-set containment for mixed real floating expressions; a diagnostic when
   neither operand type can represent every finite value of the other.
7. Direct literals, conversion from and to text, classification, component
   construction/extraction, and a small required mathematical function set.
8. Complex arithmetic and a complete transcendental library are deferred.

The numerical choices below favor existing error-free-transformation techniques
and a portable minimum contract. They do not mandate a particular algorithm,
FMA instruction, native component type, or hardware implementation. A separately
published TS remains a possible first vehicle for the same design.

## 2. Integration plan

### 2.1 Editorial basis

Use [N3220](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf) as the
working C text for locating edits. Clause titles are controlling in this draft;
paragraph numbers and the final annex letter must be reconciled against the
working draft used for submission. `Y` denotes a new annex, separate from the
existing annex for IEC 60559 interchange and extended types.

The following is an integration checklist, not an instruction to copy historical
wording. In particular, this proposal adds no default argument promotion for the
new types. [N2844](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2844.pdf)
removed an unintended promotion requirement from N2601.

| Location in C | Proposed integration |
| --- | --- |
| Conformance; conditional feature macros | Identify Annex Y and independently supported types. |
| Environmental limits; characteristics of floating types | Admit a two-component value model and define its own limits, rather than asserting uniform `2p` precision. |
| Types; representations; compatible types | Add the two-component real floating category, distinct type identities, and implementation-defined object representation. |
| Arithmetic conversions | Add the rules of Y.4 before existing real floating common-type rules. |
| Keywords; floating constants | Add the two type spellings and `ff`/`FF`, `ddw`/`DDW` suffixes. |
| Expressions; constant expressions | Apply Y.6 to arithmetic and folding; preserve semantic rounding points. |
| Type specifiers; initialization | Add each spelling as a complete type specifier; ordinary scalar initialization applies. |
| `<float.h>` | Add two-component characteristics and explain exclusions from ordinary model formulas. |
| `<fenv.h>` | Specify public exceptions and independence from dynamic rounding. |
| `<math.h>` | Extend classification and comparisons; add required suffixed functions and component access. |
| `<stdlib.h>`; `<wchar.h>` | Add direct text conversion functions. |
| `<tgmath.h>` | Dispatch supported generic operations using Y.4; diagnose unsupported combinations. |
| `<stdarg.h>`; formatted I/O | Preserve the argument types; no new `printf`/`scanf` conversion in the initial facility. |
| Annexes for portability and library summaries | List new implementation-defined properties, identifiers, constraints, and cross-references. |

### 2.2 Boundaries with other floating-point facilities

Add a cross-reference from the floating-type classification to Annex Y. Do not
add these names to the definition of IEC interchange or extended formats, or
make `__STDC_IEC_60559_TYPES__` advertise them. An implementation can conform to
either annex without conforming to the other.

The generic C floating-point model needs an explicit qualification: its
single-significand formulas do not completely describe two-component value
sets. Existing standard and IEC floating types keep their existing contracts.
In particular, optional bounded-error arithmetic must not be introduced through
a blanket extension of IEC operator bindings.

## 3. Candidate Annex Y — Two-component floating types (normative)

The numbered paragraphs in this section are candidate requirements. Notes marked
**Editorial — open** are outside the proposed normative text. All names introduced
here, other than the user-requested type names, are provisional.

### Y.1 Scope and conditional support

[1] This annex specifies two-component real floating types and associated
language and library facilities. An implementation that defines
`__STDC_TWO_COMPONENT_FLOATING__` to `20yymmL` shall conform to this annex and
shall provide at least one of `_FloatFloat` and `_DoubleDouble`.

[2] Such an implementation shall define
`__STDC_FLOAT_FLOAT__` to `20yymmL` if and only if it provides `_FloatFloat` as
specified by this annex, and shall similarly define `__STDC_DOUBLE_DOUBLE__`
for `_DoubleDouble`. The date value shall identify the adopted specification.

[3] Support does not require that `float` have binary32 format, that `double`
have binary64 format, or that the implementation define an IEC 60559 conformance
macro. The implementation shall nevertheless provide the component semantics,
gradual underflow, infinities, and NaNs specified here, by emulation if necessary.

[4] The feature macros describe the translation and execution mode in use.
An implementation mode that does not meet this annex's requirements shall not
advertise conformance to this annex.

### Y.2 Types, values, and representation

#### Y.2.1 Type classification

[1] `_FloatFloat` and `_DoubleDouble` are collectively called **two-component
floating types**. They are real floating types, floating types, arithmetic
types, and scalar types. Each is incompatible with every other type, including
a standard floating type having the same representation or value set.

[2] No corresponding complex or imaginary type is specified by this annex.
Use of either type specifier together with `_Complex` is a constraint violation.

#### Y.2.2 Finite values

[1] A finite value has semantic components `h` and `l`. Its mathematical value
is the exact sum `h + l`, without intermediate rounding. The component formats
and constants are:

| Type | Component format | Component precision `p` | Least positive component `eta` | Greatest finite component `M` |
| --- | --- | ---: | --- | --- |
| `_FloatFloat` | IEC 60559 binary32 | 24 | `2^-149` | `(2 - 2^-23) * 2^127` |
| `_DoubleDouble` | IEC 60559 binary64 | 53 | `2^-1074` | `(2 - 2^-52) * 2^1023` |

[2] Write `RNc(x)` for rounding the exact real number `x` to the component
format using round to nearest, ties to even. A finite pair is **canonical** if
`h = RNc(h + l)`. If its value is nonzero and `l` is zero, `l` shall be positive
zero. A zero value shall have components `(+0, +0)` or `(-0, +0)`, according to
its sign. Finite values shall have magnitude at most `M`.

[3] The finite value set consists of the exact sums of all canonical component
pairs satisfying paragraph 2. Every result delivered by a specified operation,
conversion, or library function shall be canonical.

[4] The nominal precision is `2p`. It does not imply a uniform `2p`-bit
significand. Low-component underflow reduces accuracy near zero; widely separated
nonzero components permit values absent from a fixed-precision `2p` format.

**Editorial — open D04, D05:** The range cap at `M` is a deliberate provisional
choice. It excludes canonical pairs just beyond the largest component value,
and simplifies overflow. The alternative is to admit all finite canonical
pairs and derive their exact maximum and overflow threshold. Review both choices
against existing IBM double-double and library practice before settling this
boundary. The equality using `RNc`, rather than an informal half-ulp inequality,
controls ties and binade boundaries.

#### Y.2.3 Exceptional values and object representation

[1] Each type has positive and negative zero, positive and negative infinity,
and quiet NaNs. The semantic components of an infinity are its signed infinity
and positive zero; those of a NaN are a quiet NaN and positive zero. NaN payload
and sign preservation are unspecified. Signaling NaN encodings and their
handling are implementation-defined.

[2] The size, alignment, padding, component storage order, and object encodings
are implementation-defined. The semantic components need not be stored as two
adjacent objects. A pointer to a two-component object does not thereby permit
access through a pointer to a component type or structure type.

[3] The ordinary rules for object lifetime, copying by character types, effective
type, qualification, and atomic types apply. Atomic operations need not be
lock-free. This annex specifies no portable external byte encoding.

### Y.3 Characteristics in `<float.h>`

[1] For each supported type, `<float.h>` shall define the following object-like
macros with prefix `FF_` or `DD_`, respectively. Macros describing values have
the corresponding two-component type and are arithmetic constant expressions;
integer characteristics are integer constant expressions.

| Suffix | Meaning | `_FloatFloat` | `_DoubleDouble` |
| --- | --- | --- | --- |
| `RADIX` | Component radix | 2 | 2 |
| `COMPONENT_MANT_DIG` | Component precision | 24 | 53 |
| `NOMINAL_MANT_DIG` | Nominal precision, subject to Y.2.2 | 48 | 106 |
| `COMPONENT_MIN_EXP` | Minimum normal component exponent in the C model | -125 | -1021 |
| `COMPONENT_MAX_EXP` | Maximum component exponent in the C model | 128 | 1024 |
| `MIN` | Least positive value whose high component is normal | `2^-126` | `2^-1022` |
| `TRUE_MIN` | Least positive nonzero value | `2^-149` | `2^-1074` |
| `MAX` | Greatest finite value under the selected range cap | binary32 `M` | binary64 `M` |
| `NOMINAL_EPSILON` | Nominal relative spacing scale `2^(1-2p)` | `2^-47` | `2^-105` |

[2] `NOMINAL_EPSILON` is not the distance to the next representable value above
one. This annex does not infer ordinary `DIG`, `DECIMAL_DIG`, or `MANT_DIG`
properties from nominal precision. It does not change `FLT_RADIX` to describe
the component formats.

[3] Operations and constants of two-component type are evaluated with the
semantic result requirements of Y.6, independently of `FLT_EVAL_METHOD`.
Wider private calculations are permitted only when the observable results
satisfy those requirements at each required evaluation point.

**Editorial — open D14:** A submission needs final macro names, a full-accuracy
lower boundary, and proved decimal input/output bounds. Approximately 14/32
decimal digits of ordinary arithmetic accuracy are not sufficient evidence for
round-tripping every sparse pair. Reusing the usual limits family would require
explicit exceptions to its formulas and descriptions. Dedicated names are
preferred in this draft to keep that distinction visible.

### Y.4 Conversions

#### Y.4.1 Conversion to a two-component type

[1] For a finite exact source value `x` with `|x| <= M`, conversion to a
two-component type shall compute the mathematical pair

```text
h0 = RNc(x)
l0 = RNc(x - h0)
```

and return the canonical representation of the exact sum `h0 + l0`. The
residual is computed from the exact source value, without first narrowing the
source to the component format. An exactly representable source is preserved.
Zero preserves its sign. Values with magnitude greater than `M` produce signed
infinity and the overflow and inexact exceptions.

[2] These rules apply to integer sources, real floating sources, floating
constants, and numeric character sequences. Infinities retain their sign; NaNs
produce NaNs. Conversion is independent of the dynamic rounding direction.

NOTE This defines a two-stage conversion, not correctly rounded conversion to
the nearest member of the entire two-component value set.

#### Y.4.2 Conversion from a two-component type

[1] Conversion to an integer type uses the exact represented sum, discards its
fractional part, and otherwise follows the ordinary real-floating-to-integer
conversion rules, including their range restrictions.

[2] Conversion to another real floating type uses the exact represented sum,
rounded once to the destination format. When the implementation supplies an
IEC 60559 binding for that destination, its rounding-direction and exceptional
conversion rules apply. Otherwise the implementation-defined choices permitted
for ordinary floating conversion apply to the exact sum, not to `h` alone.

[3] Conversion to `_Bool` tests whether the represented value compares unequal
to zero. Conversion between the two-component types follows Y.4.1 for the
destination. In particular, every `_FloatFloat` value is exactly representable
in `_DoubleDouble`.

#### Y.4.3 Usual arithmetic conversions

[1] Apply the following rules before the ordinary real floating common-type
rules whenever either operand has two-component type:

- If either operand has decimal floating, complex, or imaginary type, the
  combination violates a constraint.
- If the other operand has integer type, convert that operand to the
  two-component type.
- If both operands have the same type, retain that type.
- Otherwise compare the finite value sets of the two real floating types.
  If one is a strict subset of the other, convert to the type with the larger
  set. If the sets are equal, select the two-component type. If neither set
  contains the other, the combination violates a constraint.

[2] These rules also determine the common real type of the second and third
operands of the conditional operator and of supported type-generic functions.
They do not impose a total rank based on storage size or nominal precision.
Compound assignment converts its result to the left operand's type as usual.

Examples, assuming binary32 `float`, binary64 `double`, and binary128
`_Float128`:

| Operand types | Common type or disposition |
| --- | --- |
| `_FloatFloat`, `float` | `_FloatFloat` |
| `_FloatFloat`, `double` | Diagnostic; explicit conversion required |
| `_FloatFloat`, `_DoubleDouble` | `_DoubleDouble` |
| `_DoubleDouble`, `double` | `_DoubleDouble` |
| `_DoubleDouble`, `_Float128` | Diagnostic; explicit conversion required |
| `_FloatFloat`, integer | `_FloatFloat` |
| `_DoubleDouble`, `long double` | Apply actual value sets; no universal answer |

NOTE Binary64 cannot represent every float-float value: `1 + 2^-149` is a
counterexample. Float-float cannot represent binary64's full exponent range.
Binary128 has more nominal precision and exponent range than double-double,
but cannot represent every sparse pair, such as `1 + 2^-1074`. Choosing a common
type from nominal precision alone would silently lose such values.

### Y.5 Lexical elements and declarations

[1] Add `_FloatFloat` and `_DoubleDouble` to the keywords. Each spelling is a
complete type specifier, usable where its type is supported. Neither may be
combined with `signed`, `unsigned`, `short`, `long`, another arithmetic type
specifier, or `_Complex`. Referring to an unsupported type violates a constraint.

[2] Extend floating-suffix with `ff`, `FF`, `ddw`, and `DDW`. The first two
designate `_FloatFloat`; the last two designate `_DoubleDouble`. Mixed-case
variants are not specified. A suffix designating an unsupported type violates
a constraint. These suffixes may appear on decimal or hexadecimal floating
constants. Their exact token value is converted by Y.4.1 directly to the
designated type.

[3] The existing suffixes `dd` and `DD` retain their meaning for decimal floating
constants. They do not designate `_DoubleDouble`.

[4] Ordinary scalar initialization, assignment, parameter passing, return,
`typeof`, and generic selection apply to the new types. No header is needed to
name a supported type or write a constant of that type. A component initializer
list such as `{hi, lo}` is not a scalar construction facility.

### Y.6 Expressions and evaluation

#### Y.6.1 Basic arithmetic

[1] Unary plus preserves the value. Unary minus reverses its sign, including
the sign of zero and infinity. Finite negation is exact. Equality and ordering
compare exact represented values after the usual arithmetic conversions;
positive and negative zero compare equal. NaNs are unordered. Truth tests and
logical operators use the usual scalar rules.

[2] For binary `+`, `-`, `*`, and `/` with a two-component result type, let `z`
be the exact mathematical result on the converted operand values, and let
`u = 2^-p`. For finite operands with a defined finite exact result and
`|z| <= M`, the result `r` shall be canonical and shall satisfy

```text
|r - z| <= K_op * u^2 * |z| + eta
```

The result shall not overflow merely because a private intermediate calculation
overflows. Exact zero shall produce zero. Signed zero for exact cancellation
shall follow round-to-nearest IEC 60559 addition/subtraction rules; multiplication
and division use the exclusive-or of operand signs. A nonzero result rounded to
zero retains the sign of `z`.

[3] The provisional preferred coefficient is `K_op = 8` for each of the four
operators. The same contract applies to the underlying operation in compound
assignment and increment/decrement.

**Editorial — open D06, adoption blocker:** Paragraphs 2–3 are a proposed
minimum guarantee, not a claim that an existing algorithm satisfies it over
this complete domain. Validate or replace the coefficients and the additive
underflow term with proofs and implementation experiments for both component
formats, including cancellation, division, subnormals, and range boundaries.
Relative error is measured against the exact result, not an input magnitude.
An operator-specific bound is preferable to weakening cancellation behavior.
If the proposed bound is too costly, specify the revised bound explicitly;
do not replace it by implementation-defined accuracy.

[4] Results are not required to be correctly rounded to the nearest canonical
pair or bitwise identical between implementations. An implementation shall
document its accuracy guarantees and any stronger reproducibility guarantee.

#### Y.6.2 Exceptional results

[1] If a finite exact result has magnitude greater than `M`, the result shall
be the infinity of its sign and overflow and inexact shall be raised. Invalid
operations, division by zero, infinity arithmetic, and quiet-NaN propagation
shall use the corresponding IEC 60559 operation's special-value rules.

[2] Comparisons with quiet NaNs shall use the quiet/signaling distinction of
the corresponding C comparison operation or macro. NaN payload selection is
not specified by this annex.

**Editorial — open D05, D09:** The overflow rule deliberately uses the exact
result and the chosen finite cap, rather than an unspecified component
instruction's overflow. The final wording must reconcile this with the selected
underflow/tininess and exception rules in Y.10.

#### Y.6.3 Evaluation and constant expressions

[1] Each operator is subject to its own result contract. Reassociation,
contraction, excess precision, constant folding, and use of FMA shall preserve
the permitted results and observable environment effects for the original
expression. `FP_CONTRACT` does not authorize violating those requirements.

[2] Component calculations are an implementation technique. They shall not
impose a caller-visible rounding-mode precondition. Required residuals shall
not be discarded by flush-to-zero execution.

[3] Two-component constants and arithmetic participate in arithmetic constant
expressions under the ordinary rules. Translation-time evaluation shall satisfy
the same value and accuracy requirements as execution-time evaluation; it need
not select the same permitted approximate result. It does not raise execution-time
exceptions. Constant expressions required by Y.3 shall denote their stated values
exactly.

[4] The default argument promotions do not change either two-component type.
An argument passed through an ellipsis retains its type and shall be retrieved
using that type. Passing it to a formatted-I/O conversion requiring another
type has the consequences specified for a mismatched argument type.

### Y.7 Library identifiers and availability

[1] Additional identifiers in existing standard headers specified by this annex
shall be provided when the user defines
`__STDC_WANT_TWO_COMPONENT_FLOATING_EXT__` to `1` before the first inclusion of
any affected header. The selection shall be consistent across those headers
within a translation unit. Identifiers for an unsupported type shall not be
declared or defined by this annex.

[2] This request macro does not control type names, literal suffixes, predefined
conformance macros, or the existing classification macros' acceptance of the
new real floating types. It does control the additional library declarations
and the extensions to `<tgmath.h>` dispatch.

### Y.8 Component access in `<math.h>`

[1] The following functions shall be declared for each supported type:

```c
_FloatFloat ff_from_components(float hi, float lo);
void ff_to_components(_FloatFloat x, float *hi, float *lo);
_DoubleDouble dd_from_components(double hi, double lo);
void dd_to_components(_DoubleDouble x, double *hi, double *lo);
```

[2] The `ff_` functions in paragraph 1 are declared only when `float` has
binary32 format; the `dd_` functions are declared only when `double` has binary64
format. If the corresponding interchange types are provided, `<math.h>` shall
also provide functions named with the additional suffix `_f32` or `_f64`,
respectively, replacing component parameters and pointed-to types with
`_Float32` or `_Float64`.

[3] Construction computes the exact sum of finite input components and converts
it by Y.4.1. Inputs need not be normalized or ordered. NaN inputs and opposite
infinities produce NaN; opposite infinities raise invalid. Otherwise an infinity
input produces its signed infinity. A zero sum follows the signed-zero rules
for addition in Y.6.1.

[4] Extraction stores the canonical semantic components, preserving the sign
of a zero high component. Each pointer shall point to a writable object of the
declared component type; the two objects shall be distinct.

**Editorial — open D03, D13:** These convenient bindings cannot be the only
component interface on a target whose standard types have other formats.
Preferred completion: require availability of the matching `_Float32`/`_Float64`
component type when the convenient binding is unavailable, without thereby
requiring the whole IEC types annex. The precise language and header dependency
for that limited obligation must be drafted. A dedicated pair/encoding interface
is the alternative. This is an explicit portability gap in the current wording.

### Y.9 Mathematical functions in `<math.h>`

[1] The classification macros, `signbit`, and the ordered comparison macros
shall accept the new real floating types without conversion to a standard
floating type. Classification uses the represented value: zero, infinity, and
NaN have their usual classes; a finite nonzero value is subnormal if its
magnitude is less than the least normal component value, and normal otherwise.

[2] For each supported type, add functions obtained by appending `ff` or `ddw`
to each name in the following list:

```text
fabs  copysign  fmin  fmax
sqrt  frexp  ldexp  scalbn  ilogb
ceil  floor  trunc  round
```

Replace each `double` parameter and return type in the corresponding principal
function's synopsis with `_FloatFloat` or `_DoubleDouble`, respectively. Other
parameter and return types remain unchanged. For example:

```c
_FloatFloat sqrtff(_FloatFloat x);
_DoubleDouble sqrtddw(_DoubleDouble x);
_DoubleDouble frexpddw(_DoubleDouble x, int *exp);
_DoubleDouble scalbnddw(_DoubleDouble x, int n);
```

[3] Sign operations and finite selection operations return exact values.
Decomposition, scaling, and integral rounding refer to the exact sum; when a
result requires conversion to the two-component destination, Y.4.1 applies.
`sqrt` uses the Y.6 error bound with provisional coefficient 8. Domain and
special-value behavior follow the corresponding principal function except for
the independent rounding policy and public exception rules of this annex.

**Editorial — open D15:** Prove the square-root bound. Specify decomposition
when one component underflows on rescaling: `frexp` cannot promise exact
reconstruction for every sparse pair. Resolve integral results that are not
members of the value set and retain one explicit conversion step. Fully expand
the prototypes and per-function exceptions before submission. `fma`, `nextafter`,
`nexttoward`, remainder functions, correctly rounded functions, and transcendental
functions are deferred in the preferred initial scope. In particular, do not
quietly assign a fixed-precision meaning to adjacency or to fused arithmetic.

### Y.10 Floating-point environment

[1] Arithmetic and conversion to a two-component type use the policies in this
annex independently of the dynamic or constant rounding direction. They shall
not alter the caller's rounding direction or clear preexisting exception flags.
Conversion out of the type follows Y.4.2.

[2] When the implementation supports the relevant exception flags, operations
shall raise invalid, divide-by-zero, and overflow for the public events
specified by this annex. Exceptions arising solely from private component
calculations shall not be observable. Existing `FENV_ACCESS` obligations apply
to observation of the environment.

**Editorial — open D09, adoption blocker:** Preferred completion: inexact
describes whether the delivered value differs from the exact public result;
underflow describes an inexact public result tiny after rounding, using the
component normal threshold. It must not describe loss of a private low limb
alone. Determine implementation cost and whether these two flags should instead
be explicitly unspecified for bounded-error operations in the initial facility.
The preferred exact public-flag policy needs implementer evidence and final
requirements; until then this clause is incomplete. Trapping extensions and
signaling NaNs also require a consistent documented policy.

### Y.11 Numeric character conversions

[1] Add to `<stdlib.h>`:

```c
_FloatFloat strtoff(const char * restrict nptr, char ** restrict endptr);
_DoubleDouble strtoddw(const char * restrict nptr, char ** restrict endptr);
int strfromff(char * restrict s, size_t n, const char * restrict format,
              _FloatFloat value);
int strfromddw(char * restrict s, size_t n, const char * restrict format,
               _DoubleDouble value);
```

[2] The input functions accept the corresponding `strtod` subject-sequence
syntax, including hexadecimal input, infinity, and NaN, and its locale and
end-pointer rules. They convert directly from the exact subject-sequence value
using Y.4.1, without an intermediate conversion to `double`. Failure to convert
returns positive zero. Range errors set `errno` to `ERANGE`.

[3] The output functions have the corresponding `strfromd` buffer, return-value,
format-string, and locale rules, applied to the exact represented sum.
Decimal formatting shall not first narrow to `double` or `long double`.
Hexadecimal output without an explicit precision shall represent each finite
value exactly and preserve signed zero. Sufficiently precise decimal output
shall permit round-trip recovery of each finite value through the matching
input function.

[4] Add `wcstoff` and `wcstoddw` to `<wchar.h>`, with the wide-character
parameters and corresponding lexical and locale behavior of `wcstod`.
No new formatted-I/O length modifier or conversion specifier is introduced.

**Editorial — open D16:** Finalize the decimal formatting rounding rule,
provable precision bounds, and underflow/range-error criteria. Exact hexadecimal
output can be much longer than a nominal 48/106-bit significand suggests because
the components may be widely separated. Do not promise short output for all
values. Wide-character input is included; a new wide output family is deferred.

### Y.12 Type-generic macros

[1] With the request macro in Y.7 enabled, the type-generic macros corresponding
to the functions required by Y.9 shall accept two-component arguments. If any
generic argument has two-component type, determine the common type using Y.4.3;
integer generic arguments are treated as that two-component type before applying
the common-type rule to remaining arguments. Invoke the function corresponding
to the selected type.

[2] A two-component argument to a type-generic operation for which this annex
provides no corresponding function violates a constraint. A mixed combination
rejected by Y.4.3 also violates a constraint. Neither case silently invokes a
`double` function. Ordinary `_Generic` distinguishes the new types even when
their representation is shared with another type.

Examples on the conventional binary32/binary64 mapping:

| Invocation | Function selected |
| --- | --- |
| `sqrt(1.0ff)` | `sqrtff` |
| `fmax(1.0ddw, 2)` | `fmaxddw` |
| `fmax(1.0ff, 2.0f)` | `fmaxff` |
| `fmax(1.0ff, 2.0)` | Diagnostic; the type value sets are incomparable |
| `sin(1.0ddw)` | Diagnostic in the initial facility |

### Y.13 Complex arithmetic and external encodings

[1] This annex adds no complex functions, imaginary types, non-arithmetic
interchange formats, or encoding-conversion functions. Conversion through
character sequences or the semantic component interface is available for
interoperation. Compatibility with an existing ABI type requires an explicit
implementation mapping; equal size alone does not establish compatibility.

## 4. Illustrative use

```c
#define __STDC_WANT_TWO_COMPONENT_FLOATING_EXT__ 1
#include <float.h>
#include <math.h>
#include <stdlib.h>
#include <tgmath.h>

#if defined(__STDC_DOUBLE_DOUBLE__)
static _DoubleDouble norm2(_DoubleDouble x, _DoubleDouble y)
{
    return sqrt(x * x + y * y);
}

static void example(void)
{
    _DoubleDouble a = 1.000000000000000000000000000001ddw;
    _DoubleDouble b = strtoddw("1.000000000000000000000000000002", 0);
    _DoubleDouble c = norm2(a, b);
    double rounded = (double)c;
    (void)rounded;
}
#endif
```

This illustrates integration, not an overflow-safe norm algorithm or a claim of
correct rounding. Casting an already rounded `double` constant cannot restore
digits discarded before the cast.

## 5. Open decisions and preferred resolutions

The draft commits to one provisional route so implementers can review a concrete
contract. The following are discussion topics, including choices already
expressed by candidate requirements. An unresolved topic is not delegated to
implementations unless the wording explicitly says so.

| ID | Topic | Preferred path in this draft | Alternatives / decision evidence needed |
| --- | --- | --- | --- |
| D01 | Vehicle and scope | Optional normative annex with coordinated core edits; both component widths in one design. | Standalone TS first; library-only facility; mandatory core types. Publication route remains a committee decision. |
| D02 | Availability | Independently optional types, umbrella/version macros, common header request macro. | Require both types; require IEC binary/type-annex conformance; always expose declarations. Check freestanding obligations and macro naming. |
| D03 | Component formats | Binary32 and binary64, independent of ordinary C type mappings. | Define pairs of the implementation's `float`/`double`; generalized family. Complete component access on nonmatching targets. |
| D04 | Value set and normalization | Exact sum of canonical RN-even pairs, including sparse pairs. | Fixed `2p` significand; weaker nonoverlap; multiple admissible decompositions; augmented ties-toward-zero normalization. Test uniqueness at binade boundaries. |
| D05 | Finite endpoints | Cap finite magnitude at component `M`; overflow beyond the exact cap. | Admit the larger canonical-pair maximum; choose a rounding-dependent overflow threshold. Derive endpoints and migration impact. |
| D06 | Operator accuracy | Explicit, cancellation-sensitive relative-plus-absolute bounds; provisional `8u^2 |z| + eta`. **Adoption blocker.** | Prove operator-specific coefficients or select correctly rounded arithmetic. Validate near underflow/overflow and algorithm cost; do not cite nominal precision as proof. |
| D07 | Rounding direction | RN-even normalization; fixed policy for pair-producing operations, independent of caller mode. | Require caller `FE_TONEAREST`; honor all dynamic modes; separate arithmetic profiles. Assess cost of preserving environment on accelerators. |
| D08 | Augmented arithmetic | Independent semantics; permit augmented helpers as an implementation technique if results satisfy this contract. | Require IEC augmented helpers or their ties-toward-zero rule. Demonstrate cost and compatibility at halfway cases. |
| D09 | Environment | Public-operation flags, hidden internal exceptions; exact public inexact/tininess policy preferred. **Adoption blocker.** | Leave inexact/underflow unspecified; weaker environment profile. Resolve trapping, signaling NaNs, tininess boundary, and `math_errhandling`. |
| D10 | Mixed arithmetic | Value-set containment, two-component preference on equal sets, diagnostic for incomparable sets. | Total nominal-precision rank; always convert toward pair types; promote to a third type. Review usability of DD/binary128 and DD/extended80 combinations. |
| D11 | Conversions | Two-stage RN-even conversion into pairs; one conversion of the exact sum on exit. | Nearest canonical-pair rounding; dynamic rounding for all conversions; bounded-error conversion. Verify canonicalization, range and flags. |
| D12 | Syntax and names | `_FloatFloat`, `_DoubleDouble`; `ff`/`FF`, `ddw`/`DDW`; complete specifiers and no default promotions. | Other suffixes or constructor-only constants. `dd`/`DD` are already decimal suffixes. Review function suffixes for library namespace conflicts. |
| D13 | Representation and ABI | Abstract scalar objects with semantic component APIs, no fixed layout. | Mandatory two-scalar layout; standard encoding; compatibility alias for IBM `long double`/`__ibm128`. Compare normalization, range, NaNs, and ABI behavior first. |
| D14 | Characteristics | Dedicated component/nominal macros; explicit sparse-pair caveats. | Reuse ordinary limits families with amended definitions. Derive full-accuracy threshold and decimal round-trip guarantees. |
| D15 | Mathematical library | Small mandatory set plus classification and component access. | Complete `<math.h>` family; separate optional library profile; only basic arithmetic. Finish per-function contracts; decide adjacency, fused operations, and decomposition semantics. |
| D16 | Text and I/O | Direct narrow/wide input, narrow `strfrom` output, exact hex round trips; no new variadic I/O syntax. | New length modifier; pair-based text; only hexadecimal input/output. Finish decimal rounding, precision bounds, locales, and `ERANGE` rules. |
| D17 | Evaluation | Per-operator contracts, no unadvertised FTZ, folding within the same bounds. | Excess evaluation formats; stronger bitwise reproducibility; separate fast arithmetic profile. Test optimizer and constant-evaluator behavior. |
| D18 | Generic dispatch | Use the same common-type rule; diagnose absent functions and invalid mixtures. | Implicit narrowing; library-only named calls; broader generic rules. Check interactions with all existing `<tgmath.h>` macros. |
| D19 | Complex, vectors, reductions | Defer corresponding complex types, vector interfaces, reductions, and MPI bindings. | Include them initially. No implied exact or order-independent reduction guarantee. |
| D20 | Object and implementation modes | Ordinary scalar qualification/atomic rules; conformance macros reflect active mode. | Fixed lock-free representation; different guarantees under optimization flags. Document alignment, padding, atomics, ABI, and mode interoperability. |

## 6. Work required before adoption wording

The next revision should resolve D06 and D09 first: the rest of the integration
depends on knowing which numerical and environment guarantees implementers can
provide. It should also close the portable component-access gap in Y.8 and the
per-function gaps in Y.9 and Y.11. These are specification tasks, not editorial
renumbering.

A prototype and review should cover exact and halfway normalization, opposite-sign
cancellation, smallest components, overflow avoidance in private intermediates,
sparse pairs, signed zero and NaNs, narrowing from exact sums, and constant/text
conversion without intermediate scalar rounding. Mixed-expression tests should
cover binary32, binary64, extended80, binary128, IBM double-double, decimal types,
and targets with nonmatching `float`/`double` formats. Numerical tests complement
proofs of the stated bounds; they cannot establish those bounds by themselves.

Once those contracts are settled, expand the function families, produce exact
paragraph edits against the then-current C draft, and update the conformance,
identifier, and portability annex summaries. The preferred path remains a pair
of optional arithmetic types with a specified minimum numerical contract.

## References

- **N2601** — [IEC 60559 interchange and extended types, 15 October 2020](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2601.pdf).
  Structural model for annex-based language/library integration; not a source
  of the FF/DD numerical requirements proposed here.
- **N2844** — [Remove default argument promotions for `_FloatN` types, 8 October 2021](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2844.pdf).
  Correction relevant when using N2601 as a model.
- **N3220** — [C working draft, including the integrated IEC floating-type annex](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf).
  Editorial basis for the integration map; final paragraph references remain to
  be supplied.
- **Companion paper** — [Standard support for float-float and double-double arithmetic in C](N_float_float_motivation.md).
  Motivation, existing practice, numerical literature, and augmented-arithmetic
  background. Its requirements checklist is developed here into a preferred
  design; its open form-of-support question is not represented as settled.

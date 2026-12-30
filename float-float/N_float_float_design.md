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
| Status | Detailed proposed wording for discussion; numerical validation pending |

## Abstract

This paper develops optional language support for binary32-based float-float
and binary64-based double-double arithmetic, named `_FloatFloat` and
`_DoubleDouble`. It accompanies the
[motivation paper](N_float_float_motivation.md) by proposing arithmetic types
as the preferred integration path.

The proposed packaging follows the integration approach of
[N2601, *IEC 60559 interchange and extended types*](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2601.pdf):
an optional normative annex, coordinated language edits, and library support.

Like C complex types, two-component types combine two floating-point components
in a single arithmetic value. Their high and low components jointly represent
one real number and are subject to normalization requirements. The design draws
on the complex-type precedent for construction, component access, and language
integration where their differing numerical semantics permit.

The primary purpose of these types is to provide additional accuracy while
retaining high performance. When performance is not a constraint,
a higher-precision IEC 60559 format is the natural choice.
However, the hardware availability and efficiency of support vary.
Two-component types address this gap by building higher accuracy arithmetic
from the floating-point format that the target hardware may execute more
efficiently. As dedicated library facility these types are around for decades,
but there are different implementation specifics make them incompatible,
which limits usability. Therefore the main purpose of standartization
is to provide common vocabulary and design priciples, but leaving sufficient
implementation freedom to achieve the main advantage over existing
types - performance on available hardware.

## 1. Key design decisions with preferred direction

The preferred design for key integration points:

1. Two optional, distinct real floating types, available independently, with
   ordinary C operators, initialization, assignment, casts, and generic selection.
2. Fixed binary32/binary64 component formats, independently of what the C names
   `float`, `double`, and `long double` denote on a particular implementation.
3. Layout for high/low values, with semantic component access similar to `_Complex`
   types.
4. Round-to-nearest, ties-to-even component normalization; implementation defined accuracy for basic
   arithmetic rather than a requirement for correctly rounded composite results.
5. FF/DD operations follow their specified rounding policy regardless of
   the caller’s selected rounding mode.
6. Floating-point exception behavior is
   implementation-defined, including the visibility of exceptions from
   intermediate component calculations.
7. Value-set containment for mixed real floating expressions; a diagnostic when
   neither operand type can represent every finite value of the other.
8. Complete transcendental library is required.
9. Complex arithmetic is deferred.

### 1.1 Optional arithmetic types and independent availability

There are, probably, 2 major options:

- make **new types**, which encapsulate high and low part of the value **(recommended)**;
- make **new functions**, which accept high and low parts of the two-component values
as separate arguments.

Providing dedicated types is easier to use and simpler functions API by having
smaller arguments number.

Providing functions, where user deals with components provides more freedom on
storage of this components, which may provide some benefit on vectorization
of the operations on dedicated HW.

And the secondary option here:

- make it mandatory;
- make it optional **(recommended)**.

Here we follow extended floating format path - let it be optional format.
Not all options show performance benefit on all platform, so optional looks
the right choice.

### 1.2 Fixed component formats

With regards to defining the component format there are 3 major options here:

- define them as `float` and `double`;
- define them as `_Float32` and `_Float64` **(recommended)**;
- define them as binary32 and binary64.

Using `float` and `double` leans towards most performing solution, assuming
those are defined as the most efficient implementation of floating-point formats
on the platorm, but it undermines the portability of the solution.

`_Float32` and `_Float64` represent exactly the format, which makes it portable,
but it opens dependency of one optional on another optional feature,
which might not be ideal.

Binary32 and binary64 components give the names stable numerical meanings,
but it raises questions about APIs for accessing individual components.

### 1.3 Fixed component formats

That choice additionally affects the keyword-based representation:
if we keep one of original types, we could have used complex-like keyword, e.g.:

> `_Float32 _TwoComponent x`;

that notion does not read as good, but is easier to extend in the future.
Or another option by duplicating the existing keyword:

> `_Float32 _Float32 x`;

it is a bit simpler in code, but still not necessarily simplest thing to read
as compared to dedicated keywords.

With that there 3 possible groups of naming:

- shared keyword like:
    -  `_TwoComponent`;
- dedicated keywords per represented type:
    -  `_FloatFloat` and `_DoubleDouble` **(recommended)**;
    -  `_DoubleFloat` and `_DoubleDouble`;
    -  `_DoubleFloat32` and `_DoubleFloat64`.
- duplicated existing keyword:
    -  `_Float32 _Float32` and `_Float64 _Float64`.

Dedicated keywords are most natural to read in code, which is why we've kept it
in the proposal.

### 1.4 Layout prescription

There are 2 major approaches:

- define it as if array of two values;
- leave layout freedom to implementation.

The preffered approach is to be aligned with how `_Complex` is defined -
to behave as an array of two values. But it is being complicated, but not defining
a base type as an existing type.

### 1.5 Normalization and implementation defined accuracy for arithmetic

The normalization rule determines how the represented value `x = h + l` is
split into high and low components. Rounding `h` to the nearest component value
allows the residual `l` to have either sign: it can increase or decrease the
represented magnitude relative to `h`. Rounding `h` toward zero instead makes
a nonzero residual have the sign of `x`, and therefore the sign of a nonzero
`h`. These choices affect the normalization algorithms and assumptions that
component-consuming code can make.
     
There are several options for choosing the high component:

- **Round-to-nearest, ties-to-even.** Choose the nearest component value and,
  at a halfway case, the one with an even least significant significand digit.
  This supports a fixed decomposition and algorithms built on ordinary
  ties-to-even component arithmetic. **(recommended)**
- **Round toward zero.** Choose the component value obtained by truncating
  toward zero at every inexact result. The one-sided residual can be useful,
  but its magnitude can approach a full component spacing rather than the
  half-spacing of nearest rounding. Algorithms and error analysis must account
  for that different invariant.
- **Round-to-nearest, ties toward zero.** Choose the nearest value except
  that a halfway case selects the neighbor of smaller magnitude. This is the
  augmented-arithmetic rule discussed below, not rounding every inexact result
  toward zero.
- **Use the current rounding direction.** This can follow the component
  instructions' execution mode, but makes the decomposition depend on the
  environment. Components produced in one mode may need normalization before
  use by an algorithm expecting another invariant.
- **Leave the choice implementation-defined.** This gives implementations
  more freedom, but code inspecting or exchanging components cannot rely on
  one portable normalization rule. A documented arithmetic accuracy alone
  would not settle the component representation contract.

IEC 60559's `augmentedAddition` has a C binding named `aug_add` in
`<augarith.h>`. The public WG14 draft of TS 18661-4,
[N3180, clauses 7 and 7.1](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3180.pdf),
specifies nearest rounding with ties toward zero, independently of dynamic and
constant rounding directions. This function represents normalization operation
for FF/DD values.

Requiring that tie rule can add work on targets without dedicated HW support
of that function or this custom rounding mode, which no major platform does
to the best of our knowledge. N3180's double-double example following clause
7.3 explicitly recognizes faster
DD-addition methods when augmented-addition hardware is unavailable.
This is the *major* downside, because normalization operation happens a lot.

Leaving desicion to runtime choice or implementation defined behavior has
major impact as well, because it affects maximum and minimum normalized values
representable by FF/DD type.

Our proposed choice is **round-to-nearest, ties-to-even** for the
canonical high component. It is expected to give the most efficient basis on
most major CPU and GPU platforms by matching their ordinary component
arithmetic.

Normalization and operation accuracy are separate decisions. Ties-to-even
normalization specifies how an already represented result is decomposed; it
does not require the overall FF/DD operation to produce the nearest pair to
the exact mathematical result. The preferred direction is implementation-defined,
documented arithmetic accuracy, allowing algorithms chosen for the target's
FMA, vector, and scalar capabilities without requiring correctly rounded
composite arithmetic.

### 1.6 Accuracy and normalization requirements for basic operations

For basic operations such as addition, subtraction, multiplication, and division,
there are four options for the delivered result:

- **Require a normalized, correctly rounded result.** This gives the strongest
  result guarantee, but requires finding the correctly rounded value in the
  composite value set as well as producing normalized components. The additional
  work can consume the performance advantage that motivates FF/DD arithmetic,
  making this an unsuitable minimum requirement for the proposed types.
- **Require a normalized result within a specified accuracy bound.** A common
  error bound would provide a portable numerical guarantee while allowing more
  freedom than correct rounding. However, in a similar case of complex numbers
  accuracy bounds are not explicitely stated, thus FF/DD is not the right
  place to introducing of such requirements.
- **Require a normalized result with implementation-defined accuracy.**
  The normalization rule gives components a common meaning
  and makes results suitable as inputs to subsequent operations. The
  implementation documents arithmetic accuracy and can select algorithms suited
  to its hardware and performance goals. This follows the implementation-defined
  accuracy approach of N3220, 5.2.5.3.3, without requiring correctly rounded
  composite operations or one universal error coefficient. **(recommended)**
- **Require implementation-defined accuracy without normalization.** This
  gives more freedom, but leaves too little common structure for a reusable
  arithmetic type. Subsequent operations would need to accept arbitrary
  component overlap or normalize their inputs themselves, weakening the
  performance and interoperability benefits of a shared type.

Normalization matters throughout a computation. Without control of component
overlap, the high and low significands can increasingly carry the same bits,
leaving less of the low component available for additional significant bits.
That can reduce effective accuracy and invalidate algorithms whose analysis
assumes normalized inputs.

The corresponding question for operands has two options:

- **Allow the implementation to assume normalized arguments.**
  A chain of operations can consume the normalized results of earlier
  operations directly. The implementation need not check or renormalize every
  argument before performing useful arithmetic. **(recommended)**
- **Require operations to imply arguments in any component form.** This
  accommodates arbitrary user-created pairs, but can require checks or
  renormalization on entry to each operation. That repeated work can add
  substantial cost even when the arguments are already normalized.

Given, no specific accuracy requirements, that assumption may have no specific
standard-related implications, though worth being kept as a note for
implementors.

### 1.7 Exception and `errno` behavior

It is better to follow complex-library convention for `errno` described in
7.3.2 paragraph 1: an implementation may set `errno` but is not required to
do so.

There are two options for reporting exceptional conditions:

- **Require exceptions appropriate for the result, while permitting spurious
  exceptions.** This follows the approach used for complex multiplication and
  division in N3220, G.5.2 paragraph 5: exceptions appropriate to calculating
  the result components are required, but intermediate calculations may raise
  additional exceptions. This avoids requiring suppression of every
  intermediate exception, while retaining portable reporting obligations.
  Meeting those obligations may still require checks beyond the component
  arithmetic.
- **Keep floating-point exception implementation-defined.**
  The implementation documents which exceptions may be raised,
  and whether intermediate exceptions are observable.
  It need not reproduce the exception flags of an exact overall
  operation or perform additional checks solely to meet a common error-reporting
  policy. **(recommended)**

The second option gives implementations freedom to use the target's efficient
component operations without imposing additional exception-management
work on the arithmetic pipeline.

### 1.8 Mixed arithmetic based on value sets

The integration of interchange and extended floating types provides the main
precedent. Both families
participate in the usual arithmetic conversions through the rules introduced
in [N2601, X.4.2](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2601.pdf)
and integrated in
[N3220, H.4.1 and H.4.3](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf).

That integration chooses a common real type by comparing value sets, rather
than simply inserting every new type into the `float`, `double`, `long double`
sequence. In outline:

- If one operand is integer and the other floating, convert the integer to
  the floating operand's corresponding real type.
- If the corresponding real types are the same, no conversion is needed.
- For different floating types with unequal nested value sets, convert toward
  the type containing the other type's values.
- For equal value sets, use explicit preferences: interchange types take
  precedence, followed by the specified standard and extended-type choices.
- For incomparable floating value sets, H.4.3 specifies undefined behavior.
  Restrictions on mixing decimal with other floating domains also apply.

The preferred FF/DD design follows the same value-set approach. When mixed
with `_FloatFloat`, a standard or interchange binary32 operand converts to that
pair type. When mixed with `_DoubleDouble`, a binary64 operand converts to that
pair type. `_FloatFloat` converts to `_DoubleDouble` when those pair types
are combined.

Sparse pairs make incomparability relevant even when one type has more nominal
precision. Binary64 cannot preserve the float-float value `1 + 2^-149`, whereas
float-float cannot preserve binary64's full range. Similarly, binary128 cannot
preserve the double-double value `1 + 2^-1074`, despite its greater nominal
precision and exponent range. Consequently the UB is a very common case and
not a rare unfortuante combination.

For incomparable floating value sets, there are two options:

- **Specify undefined behavior, following Annex H.4.3.** This preserves the
  existing precedent. Successful compilation
  provides no assurance of reliable program behavior, and no diagnostic is
  required. The argument for this option is consistency with Annex H, not a
  guarantee of implementation flexibility with predictable results.
- **Make the combination a constraint violation requiring a diagnostic.**
  Incomparability is a property of the operand types that
  the implementation can determine during translation. Diagnosing it requires
  no runtime checks and directs the programmer to choose an explicit conversion.
  A diagnostic does not require rejection: an implementation can still accept
  the expression as an extension after diagnosing it. **(recommended)**

The second option follows the editorial guidance in
[N2435, the September 2019 editor report, section 3.1](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2435.pdf):
erroneous constructs that can always be detected during translation should be
constraint violations.

### 1.9 Transcendental library

A supported hosted type needs a complete corresponding real transcendental
function family. Requiring users to narrow to `double` for `sin`, `exp`, or
`log` would discard the accuracy that motivated the type. However, extending
the mathematical library involves several categories of functions with
different contracts. A single implementation-defined accuracy rule should not
replace exact selection, classification, normalization, or adjacency semantics.

| Category | Examples | Preferred treatment |
| --- | --- | --- |
| Exact value operations and queries | `fabs`, `copysign`, `fmin`, `fmax`, classification, component getters | Return the specified exact value, selected operand, component, or classification. Specify NaN and signed-zero cases separately. |
| Approximate mathematical functions | `sin`, `cos`, `exp`, `log`, `pow`, error and gamma functions | Require availability and normalized results, with documented implementation-defined accuracy and input-range qualifications. Do not require uniform correct rounding. |
| Construction and canonicalization | Component constructors; possible explicit normalization and canonicality-query helpers | Accept arbitrary component pairs where explicitly specified, establish or test the normalization invariant, and preserve the exact sum whenever representable. |
| Integral rounding and conversions | `ceil`, `floor`, `trunc`, `round`, scalar and text conversions | Specify the mathematical rounding or conversion rule and any destination-format rounding separately; do not treat these as arbitrary approximations. |
| Scaling and decomposition | `ldexp`, `scalbn`, `frexp`, `ilogb` | Refer to the exact represented sum. Specify when scaling is exact and what happens when a sparse residual cannot survive the change of scale. |
| Adjacency and precision-dependent operations | `nextafter`, proposed `nextcanonical`; potential fused operations | Define the relevant value set, nominal grid, or intermediate-rounding contract explicitly. Nominal precision alone is insufficient. |

For exact operations, implementation freedom concerns the algorithm, not the
answer. For example, selecting the smaller operand should not introduce a new
arithmetic approximation. Classification and exponent queries must account for
the represented sum where needed, rather than blindly inspect the high
component. Special values and error reporting still need their own rules.

For approximate functions, the implementation may select algorithms suited to
the target's scalar, SIMD, and FMA capabilities. As for the basic operations
discussed in 1.6, normalized input assumptions and normalized output requirements
allow results to feed the next operation without repeated input normalization.
`sqrt` and any future fused arithmetic deserve explicit accuracy review rather
than automatically inheriting the scalar IEC requirement for correct rounding.
The candidate square-root bound in Y.9 remains a separate proposed choice.

Canonicalization has a different role: it establishes a representation invariant,
not an approximation to a transcendental function. Component constructors are
the current interface for accepting unnormalized user-created pairs. Dedicated
normalization and canonicality-query functions are additional helpers to
consider, not declarations already required by this draft. Their argument
contract must permit the noncanonical pairs they are intended to handle, unlike
ordinary arithmetic's normalized-input assumption. They should not force every
ordinary function to validate and normalize its arguments.

Scaling and decomposition also need care. Multiplication by a power of two
can preserve a pair exactly when both scaled components remain representable
and the resulting value is within the supported range, but can lose a sparse
low component near underflow. Consequently a familiar
single-significand identity, such as exact reconstruction after `frexp`, cannot
be adopted without qualification. Integral rounding similarly needs a defined
mathematical integer result and a separate rule if that integer cannot be
represented by the destination type.

The two adjacency functions illustrate why some functions require a new
contract: `nextafter` steps through the full pair value set, whereas
`nextcanonical` steps on the nominal grid. Neither is defined by a tolerance
chosen for ordinary arithmetic. A future `fma` extension would likewise need
to define what is fused and which rounding or accuracy guarantee applies.

Type-generic dispatch in `<tgmath.h>` is an interface mechanism across these
categories, not a further accuracy category. It should select the corresponding
two-component function without silently narrowing to a standard floating type;
the selected function retains its category's result contract. Exceptions and
`errno` follow the policy in 1.7, independently of numerical exactness.
Freestanding implementations retain the explicitly defined smaller library
obligation. The category examples identify contracts to discuss; they do not
by themselves add every mentioned helper to the required library.

### 1.10 Deferral of complex arithmetic

An FF/DD value is real even though its representation has two components.
Corresponding complex types would combine two such real values and need their
own arithmetic, conversion, library, and exceptional-value rules. They are
deferred to keep this proposal focused. Existing C complex types still provide
a useful precedent for construction and component access without prescribing
the same arithmetic or representation for the new types.

## 2. Numerical model

This section describes the preferred finite-value model. The requirements in
Y.2–Y.6 give its language and operation contracts. Infinities, NaNs, and the
sign of zero need additional rules and are not completely described by the
finite-value equations.

### 2.1 Relation to the ordinary C floating-point model

N3220, 5.2.5.3.3, describes a single-significand floating-point value using
sign `s`, radix `b`, exponent `e`, precision `p`, and digits `f_k`:

```text
x = s * b^e * sum(k = 1 .. p, f_k * b^-k)

s in {-1, +1},  0 <= f_k < b,  emin <= e <= emax
```

For a normalized binary value, `b = 2` and `f_1 = 1`. Thus the fractional
significand lies in `[1/2, 1)`. For subnormal values the exponent is `emin`
and leading digits can be zero. The exponent convention is the C convention;
it is one greater than the exponent in the familiar `[1, 2)` significand form.
The model describes numerical values, not their byte encodings.

### 2.2 Two component expansions

Each component follows that binary model independently. A finite two-component
value is their exact, unevaluated sum:

```text
h = s_h * 2^e_h * sum(k = 1 .. p, h_k * 2^-k)
l = s_l * 2^e_l * sum(k = 1 .. p, l_k * 2^-k)

x = h + l
```

The signs and exponents of the two components need not agree; a low component
can correct the high component in either direction. A zero component has all
digits zero. A subnormal component uses the component format's fixed minimum
exponent. The component parameters are:

| Type | `p` | `emin` | `emax` | Least normal component `N` | Least positive component `eta` |
| --- | ---: | ---: | ---: | --- | --- |
| `_FloatFloat` | 24 | -125 | 128 | `2^-126` | `2^-149` |
| `_DoubleDouble` | 53 | -1021 | 1024 | `2^-1022` | `2^-1074` |

The preferred model admits every canonical finite pair whose exact sum has
magnitude at most the component maximum `M = (1 - 2^-p) * 2^emax`.
It makes no claim that `x` is a conventional floating value with a single
`2p`-digit significand and the component exponent range.

### 2.3 Canonical decomposition

Write `RNc` for rounding to the component format using round-to-nearest,
ties-to-even. Canonical components satisfy:

```text
h = RNc(x)
l = x - h                 (exactly representable in the component format)
x = h + l                 (exact mathematical sum)
```

This ties the high component to the represented value, including at halfway
cases and binade boundaries. The low component is the exact residual of that
represented value; it is not generally the exact residual of the mathematical
operation that produced it. An approximate operation first selects a permitted
represented result, which then has this canonical decomposition. The zero and
exceptional-component conventions are specified in Y.2.2 and Y.2.3.

### 2.4 Nominal precision, sparse values, and range

The nominal precision `P = 2p` is 48 bits for float-float and 106 bits for
double-double. Nonzero components can have widely separated exponents, so a
pair may preserve a small correction far beyond a contiguous `P`-digit window.
For example, `(1, 2^-1074)` is a canonical double-double pair. Near zero the
low component cannot be smaller than `eta`, which reduces the extra accuracy
available from a second component.

The least positive represented value is `eta`. Under the preferred range cap,
the greatest finite represented value is `M`. The nominal spacing above one
is `2^(1-P)`, whereas the immediate represented neighbor above one is
`1 + eta`. These are different properties, reflected separately by the
characteristics in Y.3 and by the two adjacency functions in section 3.

The nominal model grid `G` consists of zero and the values in the finite pair
value set expressible as `m * 2^q`, where `m` and `q` are integers and
`0 < |m| < 2^P`. It supplies nominal-precision stepping without removing
sparse values from ordinary arithmetic. The smallest binade boundary at which
its `P`-digit spacing is at least `eta` is `eta * 2^(P-1)`.

### 2.5 Representation, conversion, and arithmetic accuracy

Three contracts must be distinguished. The value model says exactly what
`(h, l)` represents. Conversion from an exact source uses `Q` in Y.2.2:
round the high component, round the remaining residual, then canonicalize the
represented sum. Arithmetic may select any represented result within the
specified operation error bound. It need not select `Q` of the exact result.

For basic arithmetic, the draft proposes the bound below, where `z` is the
exact operation result, `r` is the delivered value, and `u = 2^-p`:

```text
|r - z| <= 8 * u^2 * |z| + eta
```

Its coefficient and full-range applicability remain subjects for numerical
and performance review under D06. This distinction permits implementation
freedom without making normalization an unsupported promise of correct rounding.

## 3. Helper functionality specific to two-component types

These helpers expose the value's components and its two notions of spacing.
Names follow the draft's existing `ff_`/`dd_` component interface and
`ff`/`ddw` mathematical-function suffixes. They are proposed spellings, not
existing C standard interfaces. The corresponding requirements appear in
Y.8, Y.9.1, and Y.12.

### 3.1 High and low getters

Separate value-returning getters make component access convenient in ordinary
expressions. The portable signatures use the fixed component types:

```c
_Float32 ff_hi_f32(_FloatFloat x);
_Float32 ff_lo_f32(_FloatFloat x);
_Float64 dd_hi_f64(_DoubleDouble x);
_Float64 dd_lo_f64(_DoubleDouble x);
```

Convenience forms `ff_hi`/`ff_lo` return `float` when it is binary32;
`dd_hi`/`dd_lo` return `double` when it is binary64. Each returns the
corresponding canonical semantic component exactly. The two-output extraction
functions remain useful when both components are required. Neither interface
exposes writable subobjects or requires components to occupy adjacent storage.
Like `creal` and `cimag`, getters are function interfaces; their spelling does
not require an out-of-line call.

### 3.2 Constructors and normalization

The `ff_from_components_f32` and `dd_from_components_f64` constructors accept
two component values, whether or not already ordered or canonical, and return
`Q` of their exact sum. Convenience forms accept matching `float` or `double`
components. Extraction followed by construction preserves finite values and
signed zero. Infinity and NaN handling follows Y.8.

Ordinary function interfaces are preferred. A macro-only constructor is not
required merely because complex construction uses `CMPLX`. That macro also
supports constant-expression construction; an ordinary function has no such
portable guarantee. This draft provides literals for static constants and
leaves a constant-component constructor macro as a separate discussion topic.
Constructing from an already rounded scalar cannot recover discarded digits.

### 3.3 Immediate adjacency with `nextafter`

The suffixed `nextafter` functions step to the adjacent value in the full pair
value set. Above one, the first step is `eta`, even though this is much smaller
than nominal epsilon. This is the appropriate operation when a caller means
the immediate representable neighbor. It is not a bound on arithmetic error:
one adjacent step need not enclose the exact result of an approximate operation.

### 3.4 Nominal-precision stepping with `nextcanonical`

The proposed `nextcanonicalff` and `nextcanonicalddw` functions step instead
on the nominal grid `G`. They select the nearest grid value strictly beyond
the input in the supplied direction; an off-grid input is not rounded first.
For example, stepping upward from `1 + 2^-1074` selects `1 + 2^-105` for
double-double. Equality, signed-zero, infinity, and endpoint behavior is
specified in Y.9.1. Generic `nextcanonical` dispatch is provided in Y.12.

The name remains open to discussion: sparse pairs are already canonical under
the normalization invariant. A separate definition of `G`, rather than merely
normalizing the pair, gives this helper its distinct meaning. The helper does
not change the accuracy or result set permitted for ordinary operators.

### 3.5 Characteristics and text conversion

Component precision, nominal precision, nominal-grid spacing, and the least
positive represented value answer different questions. Dedicated `<float.h>`
characteristics expose those distinctions. Direct text conversion similarly
works from or to the represented sum, preserving sparse corrections without
first narrowing to a standard floating type. These facilities complement the
getters and constructors; they do not prescribe a portable object encoding.

## 4. Integration plan

### 4.1 Editorial basis

Use [N3220](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf) as the
working C text for locating edits. Clause titles are controlling in this draft;
paragraph numbers and the final annex letter must be reconciled against the
working draft used for submission. `Y` denotes a new annex, separate from the
existing annex for IEC 60559 interchange and extended types.

The following is an integration checklist. In particular, this proposal adds
no  default argument promotion for the new types.
[N2844](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2844.pdf)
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
| `<fenv.h>` | Document implementation-defined exception behavior and specify independence from dynamic rounding. |
| `<math.h>` | Extend classification and comparisons; add required suffixed functions and component access. |
| `<stdlib.h>`; `<wchar.h>` | Add direct text conversion functions. |
| `<tgmath.h>` | Dispatch supported generic operations using Y.4; diagnose unsupported combinations. |
| `<stdarg.h>`; formatted I/O | Preserve the argument types; no new `printf`/`scanf` conversion in the initial facility. |
| Annexes for portability and library summaries | List new implementation-defined properties, identifiers, constraints, and cross-references. |

### 4.2 Boundaries with other floating-point facilities

Add a cross-reference from the floating-type classification to Annex Y. Do not
add these names to the definition of IEC interchange or extended formats, or
make `__STDC_IEC_60559_TYPES__` advertise them. An implementation can conform to
either annex without conforming to the other.

The generic C floating-point model needs an explicit qualification: its
single-significand formulas do not completely describe two-component value
sets. Existing standard and IEC floating types keep their existing contracts.
In particular, optional bounded-error arithmetic must not be introduced through
a blanket extension of IEC operator bindings.

### 4.3 Proposed edits to the language clauses

The following insertions accompany Annex Y. Clause and subclause numbers refer
to N3220, the editorial basis identified in 4.1; paragraph placement and the
final annex letter are editorial.

**4, Conformance; 6.10.10.4, Conditional feature macros.** Add Annex Y to the list of
conditional normative facilities. Add the following predefined macros to the
conditional feature macro list:

```text
__STDC_TWO_COMPONENT_FLOATING__  20yymmL, conformance to Annex Y
__STDC_FLOAT_FLOAT__            20yymmL, support for _FloatFloat under Annex Y
__STDC_DOUBLE_DOUBLE__          20yymmL, support for _DoubleDouble under Annex Y
```

**6.2.5, Types.** After the classification of real floating types, insert:

> The two-component floating types are `_FloatFloat` and `_DoubleDouble`, when
> supported. The real floating types also include the two-component floating
> types. Their value sets, conversions, and operations are specified in Annex Y.
> Neither is compatible with any other type. No corresponding complex type is
> specified. When a two-component type is involved, the common-type rules in
> Y.4.3 take precedence over the ordinary floating common-type rules.

**5.2.5.3.3, Characteristics of floating types `<float.h>`.** Before the
single-significand model, insert:

> For two-component floating types, the value model and characteristics in Y.2
> and Y.3 apply in place of the single-significand model and formulas in this
> subclause. The macros describing standard floating types retain their existing
> meanings. `FLT_EVAL_METHOD` does not specify evaluation of two-component types.

**6.3.1, Arithmetic operands; 6.3.1.8, Usual arithmetic conversions.** Insert:

> A conversion involving a two-component type shall satisfy Y.4. A mixed-operand
> combination rejected by Y.4.3 violates a constraint wherever this document
> requires the usual arithmetic conversions, including conditional expressions,
> comparisons, and compound assignment. These requirements do not prohibit an
> explicit conversion permitted by Y.4.

**6.4.1, Keywords; 6.4.4.3, Floating constants; 6.7.3.1, Type specifiers —
General.** Add `_FloatFloat` and `_DoubleDouble` to the keyword list in 6.4.1
and each as an individual alternative in the permitted type-specifier
combinations in 6.7.3.1. Add `ff`, `FF`, `ddw`, and `DDW` as alternatives in
the floating-suffix grammar in 6.4.4.3, with the constraints and types in Y.5.

**6.5.1, Expressions — General; 6.6, Constant expressions; 6.5.3.3, Function
calls.** Insert the evaluation requirements in 6.5.1 and 6.6, and the
default-argument-promotion requirement in 6.5.3.3:

> The value and evaluation requirements of Y.6 apply to expressions of
> two-component type, including arithmetic constant expressions. The default
> argument promotions leave these types unchanged.

**Library clauses and summaries.** Add cross-references to Y.3 and Y.7–Y.12 in
the affected clauses: 5.2.5.3.3 (`<float.h>`), 7.6 (`<fenv.h>`), 7.12
(`<math.h>`), 7.24 (`<stdlib.h>`), 7.27 (`<tgmath.h>`), and 7.31 (`<wchar.h>`).
Add the identifiers enumerated in Y.14 to Annex B (Library summary) and the
implementation-defined properties to J.3 (Implementation-defined behavior).
No change to formatted-I/O conversion syntax is proposed.

## 5. Candidate Annex Y — Two-component floating types (normative)

The numbered paragraphs in this section are candidate requirements. Notes and
design rationale are informative. Alternatives in section 7 do not qualify a
requirement unless that requirement explicitly makes a choice implementation-
defined. Names and numerical constants are proposed choices for review.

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

[5] A freestanding implementation may advertise language support under this
annex without providing the hosted mathematical and character-conversion
functions. It shall provide the characteristics in Y.3 and the semantic component
interfaces in Y.8. A hosted implementation advertising support shall provide all
the associated facilities required by this annex. The implementation shall
document execution modes and ABI options needed to use separately translated
two-component objects and functions together.

[6] When `_FloatFloat` is supported, `_Float32` shall also be provided as a
distinct real floating type with binary32 values and representation. When
`_DoubleDouble` is supported, the corresponding requirement applies to `_Float64`
and binary64. If already provided under the IEC types annex, these are the same
types. Their provision under this paragraph alone does not imply support for
other IEC types or permit an IEC conformance macro to be defined. In the absence
of that annex, their core syntax, conversions, and operators shall follow those
of the corresponding IEC binary format; no associated suffixed mathematical
function family is required by this paragraph. Their exception behavior when
used independently of a two-component operation is implementation-defined.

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

[5] Write `V` for the finite value set, `N` for the least positive normal
component, and `C(v)` for the canonical pair of a represented finite nonzero value
`v`: its high component is `RNc(v)` and its low component is the exact residual
`v - RNc(v)`. The zero conventions in paragraph 2 complete this definition.
Canonicalization preserves the represented value; it does not discard sparse
low components. These are semantic requirements, not required instruction
sequences or storage formats.

[6] Define the conversion map `Q(x)` for finite real `x` with `|x| <= M` by
forming `h0 = RNc(x)`, `l0 = RNc(x - h0)`, and returning `C(h0 + l0)`.
When the sum is zero, use the sign of `x`, including its sign when `x` is zero.
For `|x| > M`, `Q(x)` is the infinity of the sign of `x`. The source and
residual in this definition are exact mathematical quantities. `Q` is a result
specification and does not require arbitrary-precision calculation at execution
time. For represented inputs it is the identity, including signed zero.

NOTE (D04, D05) The range cap at `M` is a deliberate proposed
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
| `NOMINAL_GRID_MIN` | Least positive binade boundary whose nominal-grid spacing is at least `eta` | `2^-102` | `2^-969` |
| `EXACT_DECIMAL_DIG` | Sufficient significant decimal digits for exact finite output; not required to be minimal | 200 | 1400 |

[2] `NOMINAL_EPSILON` is not the distance to the next representable value above
one. This annex does not infer ordinary `DIG`, `DECIMAL_DIG`, or `MANT_DIG`
properties from nominal precision. It does not change `FLT_RADIX` to describe
the component formats.

[3] Operations and constants of two-component type are evaluated with the
semantic result requirements of Y.6, independently of `FLT_EVAL_METHOD`.
Wider private calculations are permitted only when the observable results
satisfy those requirements at each required evaluation point.

[4] Output in `g` format with precision `FF_EXACT_DECIMAL_DIG` or
`DD_EXACT_DECIMAL_DIG`, respectively, shall preserve a finite value exactly when
read by the corresponding input function in the same locale. These bounds also
apply when both conversions use the C locale. They do not promise that a
shortest round-trip representation has that many digits.

NOTE Every finite value is an integral multiple of `eta`. Consequently it has
a terminating decimal expansion. For binary32-based pairs its exact decimal
coefficient needs fewer than 200 significant digits, and for binary64-based
pairs fewer than 1400. The deliberately conservative bounds avoid identifying
nominal arithmetic accuracy with sparse-pair round-trip precision.

### Y.4 Conversions

#### Y.4.1 Conversion to a two-component type

[1] Conversion of an exact finite source value `x` to a two-component type
shall return `Q(x)` for the destination type. An exactly representable source is
preserved, including the sign of zero. The source is not first narrowed to a
component type. Floating-point exception behavior is specified by Y.10.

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
IEC 60559 binding for that destination, its rounding-direction and special-value
conversion rules apply, except that floating-point exception behavior is specified
by Y.10. Otherwise the implementation-defined choices permitted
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

[5] An implementation providing a component interchange type under Y.1 shall
recognize the corresponding `_Float32` or `_Float64` keyword and complete type
specifier without a header. Existing literal suffixes for these types, if
provided by the IEC types annex, retain their meanings; this annex does not
require additional component literal suffixes on its own. Component values can
be obtained by conversion from integer, floating, or two-component values.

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

[3] The required coefficient `K_op` is 8 for addition, subtraction,
multiplication, and division. The same contract applies to the underlying
operation in compound assignment and increment/decrement. For a nonzero exact
result, a nonzero delivered result shall have its sign. Addition of zero,
subtraction of zero, multiplication by one, and division by one shall preserve
the other operand's value exactly, subject to the signed-zero and NaN rules.

NOTE The coefficient and absolute underflow allowance are concrete proposed
requirements, not established performance results. D06 records their numerical
and implementation review. An implementation may choose different algorithms
for different ranges or operand classes while meeting the stated bounds.

[4] Results are not required to be correctly rounded to the nearest canonical
pair or bitwise identical between implementations. An implementation shall
document its accuracy guarantees and any stronger reproducibility guarantee.

#### Y.6.2 Exceptional results

[1] If a finite exact result has magnitude greater than `M`, the result shall
be the infinity of its sign. If an operand is NaN, the result is NaN. For other
special operands, the following result rules apply; `s` denotes the exclusive-or
of the operand signs:

| Operation and operands | Result |
| --- | --- |
| Addition of opposite infinities | NaN |
| Addition with one infinity or two equal-sign infinities | That signed infinity |
| Subtraction involving infinity | Apply the addition rule after reversing the second sign |
| Zero multiplied by infinity | NaN |
| Other multiplication involving infinity | Infinity with sign `s` |
| Zero divided by zero; infinity divided by infinity | NaN |
| Nonzero finite value divided by zero | Infinity with sign `s` |
| Infinity divided by a finite value, including zero | Infinity with sign `s` |
| Finite value divided by infinity | Zero with sign `s` |
| Zero divided by a nonzero finite value | Zero with sign `s` |

Floating-point exception behavior for every row is specified by Y.10; a result
rule does not imply a requirement to raise a corresponding flag.

[2] Comparisons with NaNs shall produce the corresponding C comparison operation
or macro's unordered results. Floating-point exception behavior is specified by
Y.10. NaN payload selection is not specified by this annex.

NOTE (D05) The overflow result rule deliberately uses the exact
result and the chosen finite cap, rather than an unspecified component
instruction's overflow. This specifies the result value, independently of the
implementation-defined exception behavior in Y.10.

#### Y.6.3 Evaluation and constant expressions

[1] Each operator is subject to its own result contract. Reassociation,
contraction, excess precision, constant folding, and use of FMA shall preserve
the permitted results and observable environment effects for the original
expression. `FP_CONTRACT` does not authorize violating those requirements.

[2] Component calculations are an implementation technique. They shall not
impose a caller-visible rounding-mode precondition. Required residuals shall
not be discarded by flush-to-zero execution.

An implementation need not materialize a pair or perform a normalization
instruction after each source operator. It may retain private intermediates,
use wider registers, select FMA-based algorithms, or combine instructions if
the resulting observable values are permitted by evaluation of the original
operators and conversions. Assignment, explicit casts, parameter passing,
return, volatile access, comparison, and component extraction observe the
semantic type's value and shall not expose additional private precision.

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

[3] Defining the request macro after an affected header has been included does
not require that header to expose additional identifiers on reinclusion.
Changing its value between inclusions of affected headers violates a constraint.
The identifiers added by this annex are reserved for their specified uses when
the corresponding facilities are requested. Implementations may provide other
extensions under their ordinary extension rules.

### Y.8 Component access in `<math.h>`

[1] The following functions using the component interchange types shall be
declared for each supported two-component type:

```c
_FloatFloat ff_from_components_f32(_Float32 hi, _Float32 lo);
void ff_to_components_f32(_FloatFloat x, _Float32 *hi, _Float32 *lo);
_Float32 ff_hi_f32(_FloatFloat x);
_Float32 ff_lo_f32(_FloatFloat x);
_DoubleDouble dd_from_components_f64(_Float64 hi, _Float64 lo);
void dd_to_components_f64(_DoubleDouble x, _Float64 *hi, _Float64 *lo);
_Float64 dd_hi_f64(_DoubleDouble x);
_Float64 dd_lo_f64(_DoubleDouble x);
```

The following convenience functions shall additionally be declared when `float`
has binary32 format or `double` has binary64 format, respectively:

```c
_FloatFloat ff_from_components(float hi, float lo);
void ff_to_components(_FloatFloat x, float *hi, float *lo);
float ff_hi(_FloatFloat x);
float ff_lo(_FloatFloat x);
_DoubleDouble dd_from_components(double hi, double lo);
void dd_to_components(_DoubleDouble x, double *hi, double *lo);
double dd_hi(_DoubleDouble x);
double dd_lo(_DoubleDouble x);
```

[2] The convenience functions have the same value semantics as the corresponding
interchange-component functions. Their declaration does not make `_Float32`
compatible with `float`, or `_Float64` compatible with `double`. In a
freestanding implementation required to provide Y.8, `<math.h>` shall expose
these declarations when requested even if other hosted mathematical functions
are absent.

[3] Construction computes the exact sum of finite input components and converts
it by Y.4.1. Inputs need not be normalized or ordered. NaN inputs and opposite
infinities produce NaN. Floating-point exception behavior is specified by Y.10.
Otherwise an infinity input produces its signed infinity. A zero sum follows
the signed-zero rules for addition in Y.6.1. Construction applies `Q` to the
exact component sum, including when intermediate component addition alone would
overflow. Construction and extraction of a finite represented value in succession
shall recover its canonical components exactly.

[4] Extraction stores the canonical semantic components, preserving the sign
of a zero high component. Each pointer shall point to a writable object of the
declared component type; the two objects shall be distinct.

[5] Extraction of infinity or NaN stores the semantic exceptional components in
Y.2.3. For a finite input with no NaN payload, extraction followed by construction
shall preserve its value and the sign of zero. Invalid pointers or overlapping
output objects have undefined behavior, as for other library functions requiring
distinct writable objects.

[6] Each `hi` getter returns the canonical semantic high component and each
`lo` getter returns the canonical semantic low component, without rounding.
For zero, infinity, and NaN the components in Y.2.3 apply. These are value
results, not modifiable lvalues. They do not permit taking an address of a
component subobject. Getters and constructors are ordinary function interfaces;
this annex does not require calls to them to be arithmetic constant expressions.
Their floating-point exception behavior is implementation-defined under Y.10.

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
sqrt  frexp  ldexp  scalbn  ilogb  nextafter  nextcanonical
ceil  floor  trunc  round
```

The additional core mathematical function synopses are:

```c
_FloatFloat fabsff(_FloatFloat x);
_FloatFloat copysignff(_FloatFloat x, _FloatFloat y);
_FloatFloat fminff(_FloatFloat x, _FloatFloat y);
_FloatFloat fmaxff(_FloatFloat x, _FloatFloat y);
_FloatFloat sqrtff(_FloatFloat x);
_FloatFloat frexpff(_FloatFloat x, int *exp);
_FloatFloat ldexpff(_FloatFloat x, int exp);
_FloatFloat scalbnff(_FloatFloat x, int n);
int ilogbff(_FloatFloat x);
_FloatFloat ceilff(_FloatFloat x);
_FloatFloat floorff(_FloatFloat x);
_FloatFloat truncff(_FloatFloat x);
_FloatFloat roundff(_FloatFloat x);
_FloatFloat nextafterff(_FloatFloat x, _FloatFloat y);
_FloatFloat nextcanonicalff(_FloatFloat x, _FloatFloat y);

_DoubleDouble fabsddw(_DoubleDouble x);
_DoubleDouble copysignddw(_DoubleDouble x, _DoubleDouble y);
_DoubleDouble fminddw(_DoubleDouble x, _DoubleDouble y);
_DoubleDouble fmaxddw(_DoubleDouble x, _DoubleDouble y);
_DoubleDouble sqrtddw(_DoubleDouble x);
_DoubleDouble frexpddw(_DoubleDouble x, int *exp);
_DoubleDouble ldexpddw(_DoubleDouble x, int exp);
_DoubleDouble scalbnddw(_DoubleDouble x, int n);
int ilogbddw(_DoubleDouble x);
_DoubleDouble ceilddw(_DoubleDouble x);
_DoubleDouble floorddw(_DoubleDouble x);
_DoubleDouble truncddw(_DoubleDouble x);
_DoubleDouble roundddw(_DoubleDouble x);
_DoubleDouble nextafterddw(_DoubleDouble x, _DoubleDouble y);
_DoubleDouble nextcanonicalddw(_DoubleDouble x, _DoubleDouble y);
```

[3] In the following rules, inputs denote exact represented values and `Q` is
for the result type. Unless another rule applies, a NaN argument produces NaN.
All functions follow the independent rounding policy of this annex. Exception
flags, intermediate exceptions, and supported traps follow Y.10.

| Function family | Finite-value result |
| --- | --- |
| `fabs` | Exact absolute value, including positive zero for either zero sign. |
| `copysign` | Exact magnitude of the first operand with the sign of the second; this sign rule also applies to zero and infinity. NaN result payloads remain unspecified. |
| `fmin`, `fmax` | The selected operand value, compared as exact sums. If exactly one argument is NaN, return the other. If both are NaN, return NaN. For opposite zero signs, `fmin` returns negative zero and `fmax` positive zero. |
| `sqrt` | For positive `x`, a nonnegative finite `r` with `abs(r - sqrt(x)) <= 8 * u^2 * sqrt(x) + eta`. Preserve either signed zero. Return positive infinity for positive infinity and NaN for negative nonzero input. |
| `ldexp`, `scalbn` | `Q(x * 2^n)`, with mathematical scaling and one application of `Q`. Preserve the input sign on zero and infinity. |
| `ceil` | `Q(ceiling(x))`. |
| `floor` | `Q(floor(x))`. |
| `trunc` | `Q` of the integer obtained by discarding the fractional part of `x`. |
| `round` | `Q` of the nearest mathematical integer, with halfway cases away from zero. |

[4] Integral-rounding functions preserve infinities. A zero result from an
integral-rounding function has the sign of its input. An exactly representable
integer result is returned exactly; an integer not in `V` is converted once by
`Q`. These functions do not use an intermediate standard floating value.

[5] For finite nonzero `x`, `frexp` chooses the integer `e` such that
`1/2 <= |x * 2^-e| < 1`, sets `m = Q(x * 2^-e)`, and stores `e` in `*exp`.
If rounding gives `|m| = 1`, it instead returns `m/2` exactly and stores `e+1`.
For zero, it returns the input zero and stores zero. For infinity or NaN, it
returns the corresponding infinity or NaN and stores zero. `exp` shall point to
a writable `int` object. The result significand is within the stated interval,
but loss of a sparse residual during scaling means exact reconstruction is not
required. The error is precisely that of the specified `Q` conversion.

[6] For finite nonzero `x`, `ilogb` returns the unique integer `k` such that
`2^k <= |x| < 2^(k+1)`. It returns `FP_ILOGB0` for zero, `FP_ILOGBNAN` for NaN,
and `INT_MAX` for infinity. It examines the exact represented value, including
at powers of two when a negative low component changes the exponent.

[7] If `math_errhandling & MATH_ERRNO` is nonzero, negative nonzero input to
`sqrt` sets `errno` to `EDOM`; a finite nonzero scaling result beyond `M`, or
strictly between zero and `eta`, sets `errno` to `ERANGE`. Other successful
finite calls shall not change `errno`. The `ilogb` zero, infinity, and NaN cases
are domain errors under the same `MATH_ERRNO` condition. The prescribed return
values apply independently of exception support.

[8] A hosted implementation supporting a two-component type shall also provide
the complete corresponding real trigonometric, hyperbolic, exponential,
logarithmic, power and root, and error and gamma function families specified
in `<math.h>` by this document. For each principal function with `double`
parameters or result in those families, append `ff` or `ddw` to its name and
replace each `double` parameter, result, or pointed-to output type with the
supported two-component type. Other parameter and result types are unchanged.
For example, the family includes:

```c
_FloatFloat sinff(_FloatFloat x);
_FloatFloat expff(_FloatFloat x);
_FloatFloat logff(_FloatFloat x);
_FloatFloat powff(_FloatFloat x, _FloatFloat y);
_DoubleDouble sinddw(_DoubleDouble x);
_DoubleDouble expddw(_DoubleDouble x);
_DoubleDouble logddw(_DoubleDouble x);
_DoubleDouble powddw(_DoubleDouble x, _DoubleDouble y);
```

[9] These functions interpret each floating input as its exact represented
sum and produce a result of the corresponding two-component type. The domain,
special-value results, and `errno` conditions of the principal function apply,
with the result type's range and this annex's rounding and exception rules.
They shall not be implemented merely by narrowing the input and result through
a standard floating type. Their accuracy is implementation-defined, except
where this annex gives a stronger requirement, as for `sqrt`. The implementation
shall document its accuracy guarantees and their dependence on input ranges;
correct rounding is not required. This availability requirement does not apply
to the freestanding subset in Y.1.

NOTE `fma`, `nexttoward`, and remainder functions remain outside this revision's
required additions. Complete transcendental support is required independently
of whether those other mathematical interfaces are extended. The square-root
coefficient, like the operator coefficients, remains subject to numerical
validation under D06/D15.

#### Y.9.1 Adjacency and the proposed `nextcanonical` extension

[1] The `nextafterff` and `nextafterddw` functions return the adjacent value
in the full value set of their result type, in the direction of the second
argument. They do not step by the nominal epsilon or an arithmetic error bound.
If the arguments compare equal, the result is the second argument, including
its sign when zero. NaN arguments produce NaN. At a finite endpoint, stepping
outward produces the corresponding infinity; stepping inward from infinity
produces the corresponding finite endpoint. Floating-point exception behavior
is implementation-defined as specified by Y.10.

[2] For nominal-precision stepping, define `G` to be the subset of `V` containing
zero and those nonzero values expressible as `m * 2^e` with integral `m`, integral
`e`, and `0 < |m| < 2^(2p)`. Thus membership requires at most `2p` significant
binary digits as well as membership in the actual finite value set. The
component range and `eta` still apply; no values below `eta` are introduced.

[3] The proposed library extension `nextcanonicalff` or `nextcanonicalddw`
returns a value as follows, in the order specified:

- If either argument is NaN, return NaN.
- If `x == y`, return `y`, including its zero sign. This also applies when `x`
  is not in `G`.
- If `x` is infinity, return the finite endpoint of its sign.
- Otherwise, when `y > x`, return the least member of `G` strictly greater than
  `x`; if none exists, return positive infinity.
- Otherwise return the greatest member of `G` strictly less than `x`; if none
  exists, return negative infinity.

When a step returns zero, its sign is the sign of `x`. A step from either zero
to a nonzero direction returns `eta` with the direction's sign. The direction
need not belong to `G` and is not a limit on the step. At the finite endpoints,
`G` includes `M` and `-M`. Floating-point exception behavior follows Y.10.

[4] `nextcanonical` does not round the input onto `G` before selecting the next
value. For off-grid `x` strictly between consecutive grid values `a` and `b`,
it returns `a` when directed downward and `b` when directed upward. The function
is included in the proposed function family and generic dispatch as an extension
introduced by this annex. It does not change the value set or accuracy rules
of ordinary arithmetic.

[5] For either adjacency family, if `x != y`, a range error occurs when a
finite `x` produces infinity, or when the result is zero or subnormal according
to Y.9. If `math_errhandling & MATH_ERRNO` is nonzero, such a range error sets
`errno` to `ERANGE`. This rule is independent of the implementation-defined
floating-point exception behavior. Equality, including equal signed zeros,
does not produce a range error.

NOTE — Two uses of adjacency. Programs use `nextafter` both to obtain the immediate
representable neighbor and to take a step characteristic of the working
precision. These uses coincide for conventional fixed-precision binary formats
away from range boundaries. They differ for two-component types, whose value
sets include sparse pairs. For example, in the preferred value model:

| Type | Immediate neighbor above 1 | Next value above 1 at nominal precision |
| --- | --- | --- |
| `_FloatFloat` | `1 + 2^-149` | `1 + 2^-47` |
| `_DoubleDouble` | `1 + 2^-1074` | `1 + 2^-105` |

The first interpretation is appropriate for enumerating representable values
and obtaining a strict representable bound. The second supports algorithms
that intend a step on the scale of nominal precision. Neither step alone is a
guaranteed enclosure of a bounded-error arithmetic result. The distinction
between nominal epsilon and the smallest representable increment also appears
in [N1871, *Epsilon numbers*](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1871.htm).

NOTE The name `nextcanonical` is proposed for discussion. A pair is already
canonical under Y.2.2 even when its value is sparse, so its definition needs the
separate set `G`; normalization alone would not distinguish the operations.
D21 records alternatives to this name and grid. `nexttoward` is deferred
because its direction-parameter type needs separate consideration.

### Y.10 Floating-point environment

[1] Arithmetic and conversion to a two-component type use the policies in this
annex independently of the dynamic or constant rounding direction. They shall
not alter the caller's rounding direction.
Conversion out of the type follows Y.4.2.

[2] Floating-point exception behavior for operations, comparisons, conversions,
and library functions involving two-component types is implementation-defined.
The implementation shall document which exception flags may be raised or
cleared, whether exceptions from intermediate component calculations are
observable, and the handling of signaling NaNs and any supported trapping modes.
This annex requires no particular behavior for these exceptions and does not
require suppression of intermediate exceptions or flags corresponding to the
exact overall operation. Existing `FENV_ACCESS` obligations apply to observation
of the implementation-defined behavior.

NOTE This freedom concerns floating-point exceptions. The numerical result
requirements elsewhere in this annex continue to apply when execution completes
normally. Requirements concerning `errno` are specified separately.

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
returns positive zero and, if `endptr` is not null, stores `nptr` in `*endptr`.
For a successfully converted finite nonzero subject value `x`, a range error
occurs exactly when `|x| > M` or `|x| < eta`; it sets `errno` to `ERANGE`.
This includes a nonzero input rounded to zero. An exactly represented subnormal
value at least `eta` in magnitude is not a range error. Successful conversion
without a range error shall not change `errno`. Parsed infinity and NaN are not
range errors. The functions do not depend on the dynamic rounding direction.

[3] The output functions have the corresponding `strfromd` buffer, return-value,
format-string, and locale rules, applied to the exact represented sum.
Decimal formatting shall not first narrow to `double` or `long double`.
Hexadecimal output without an explicit precision shall represent each finite
value exactly and preserve signed zero. Sufficiently precise decimal output
shall permit round-trip recovery of each finite value through the matching
input function.

The format shall consist of `%`, an optional precision consisting of a period
and decimal digits, and one of `a`, `A`, `e`, `E`, `f`, `F`, `g`, or `G`.
Flags, field widths, `*`, length modifiers, additional text, and other
conversions are not permitted; use of such a format has undefined behavior.
With explicit precision, finite output is the correctly rounded rendering of
the exact sum to the requested number of digits, using round to nearest with
ties to an even last retained digit. The ordinary precision and exponent
conventions for the selected conversion apply. Without explicit precision,
decimal conversions use their ordinary default precision and hexadecimal
conversions provide enough digits for an exact result. A minus sign is emitted
for negative zero. Infinity and NaN use the spellings of the corresponding
standard conversions; NaN payload round trips are not required.

If `n` is positive, at most `n-1` output characters are stored, followed by a
null character. If `n` is zero, no characters are stored and `s` may be null.
The return value is the number of characters that would have been produced
without truncation, excluding the terminating null character. An encoding error
returns a negative value. The return value is not the number actually stored.

[4] Add `wcstoff` and `wcstoddw` to `<wchar.h>`, with the wide-character
parameters and corresponding lexical and locale behavior of `wcstod`.
No new formatted-I/O length modifier or conversion specifier is introduced.

```c
_FloatFloat wcstoff(const wchar_t * restrict nptr, wchar_t ** restrict endptr);
_DoubleDouble wcstoddw(const wchar_t * restrict nptr, wchar_t ** restrict endptr);
```

[5] The wide-input functions apply the value, rounding, no-conversion, and range
rules of paragraph 2 to the subject sequence recognized by `wcstod`. All
character-conversion functions in this clause use the current locale's radix
character. Their floating-point exception behavior is implementation-defined
under Y.10; the `errno` requirements above are independent of those exceptions.

NOTE Exact hexadecimal and decimal output can be much longer than a nominal
48/106-bit significand suggests, because components may be widely separated.
The exact-output limits in Y.3 provide a sufficient decimal round-trip
precision. A wide-character output family is not added by this proposal.

### Y.12 Type-generic macros

[1] With the request macro in Y.7 enabled, the type-generic macros corresponding
to the functions required by Y.9 shall accept two-component arguments. For each
family listed in Y.9, `<tgmath.h>` shall define a function-like macro with the
unsuffixed family name, adding it if not already specified for that header. Add
`nextcanonical` as a function-like macro. Its two arguments are generic; the
macro selects the corresponding two-component function. If no generic argument
has two-component type, use of `nextcanonical` violates a constraint.

[2] If any generic argument has two-component type, treat integer generic
arguments as `_DoubleDouble` if any generic argument has that type, and as
`_FloatFloat` otherwise. Determine the common type using Y.4.3 and invoke its
corresponding function. Parameters not generic in the ordinary macro remain
nongeneric: the exponent parameter of `ldexp` and `scalbn`, and the pointer
parameter of `frexp`, are not used to choose a type. An integer generic
argument with no two-component generic argument retains the ordinary macro's
existing treatment.

For a macro name newly added by this annex other than `nextcanonical`, a call
without two-component generic arguments uses the ordinary `<tgmath.h>`
common-type rules and the corresponding standard or supported IEC function.
Non-real generic arguments to any newly added macro violate a constraint. Every generic
macro added or extended here shall evaluate each argument exactly once, apart
from unevaluated type determination.

[3] A two-component argument to a type-generic operation for which this annex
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
| `nextcanonical(1.0ddw, 2)` | `nextcanonicalddw` |
| `nextafter(1.0ff, 2.0ff)` | `nextafterff` |
| `sin(1.0ddw)` | `sinddw` |

### Y.13 Complex arithmetic and external encodings

[1] This annex adds no complex functions, imaginary types, non-arithmetic
interchange formats, or encoding-conversion functions. Conversion through
character sequences or the semantic component interface is available for
interoperation. Compatibility with an existing ABI type requires an explicit
implementation mapping; equal size alone does not establish compatibility.

### Y.14 Summary of required documentation and identifiers

[1] An implementation shall document the following implementation-defined
properties for each supported type:

- Object size, alignment, padding, byte encodings, and supported signaling-NaN
  representations (Y.2.3).
- All floating-point exception behavior described in Y.10, including any
  dependence on execution mode, optimization options, or operand classes.
- Any conversion choices left implementation-defined for non-IEC destination
  types (Y.4.2), and the finite value sets needed to apply Y.4.3 to supported
  implementation-defined floating types.
- Applicable execution modes and interoperability requirements for separately
  translated code (Y.1), and supported trapping extensions (Y.10).
- Accuracy guarantees and input-range qualifications for the required
  transcendental functions (Y.9).

[2] The identifiers added to standard headers consist of the characteristics
formed from `FF_` and `DD_` with the suffixes in Y.3; the request macro in Y.7;
the component functions in Y.8; the mathematical functions listed in Y.9;
the narrow and wide conversion functions in Y.11; and the `nextcanonical`
type-generic macro in Y.12. The predefined conformance macros in Y.1 are
available without including a header.

[3] Implementations may document stronger accuracy, reproducibility, exception,
or interoperability guarantees. Such guarantees do not change the minimum
requirements of this annex or the constraints on strictly conforming uses of
its types and identifiers.

## 6. Illustrative use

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

## 7. Open decisions and preferred resolutions

The draft commits to one provisional route so implementers can review a concrete
contract. The following are discussion topics, including choices already
expressed by candidate requirements. An unresolved topic is not delegated to
implementations unless the wording explicitly says so.

| ID | Topic | Preferred path in this draft | Alternatives / decision evidence needed |
| --- | --- | --- | --- |
| D01 | Scope and form of support | Optional normative annex with coordinated core edits; both component widths in one design. | Library-only facility; mandatory core types. |
| D02 | Availability | Independently optional types, umbrella/version macros, common header request macro; explicit hosted and freestanding obligations in Y.1. | Require both types; require IEC binary/type-annex conformance; always expose declarations. Review the freestanding subset and macro naming. |
| D03 | Component formats | Binary32 and binary64 independent of ordinary C type mappings; require the matching component interchange type and interface, with convenience bindings when standard types match. | Define pairs of the implementation's `float`/`double`; generalized family; encoding-only component access. Review the limited component-type obligation in Y.1. |
| D04 | Value set and normalization | Exact sum of canonical RN-even pairs, including sparse pairs. | Fixed `2p` significand; weaker nonoverlap; multiple admissible decompositions; augmented ties-toward-zero normalization. Test uniqueness at binade boundaries. |
| D05 | Finite endpoints | Cap finite magnitude at component `M`; overflow beyond the exact cap. | Admit the larger canonical-pair maximum; choose a rounding-dependent overflow threshold. Derive endpoints and migration impact. |
| D06 | Operator accuracy | Explicit proposed requirement `8u^2 |z| + eta`, measured against the exact result, plus sign and identity rules in Y.6. | Numerical validation and implementation cost remain adoption blockers. Review operator-specific coefficients and the underflow allowance, or choose a different accuracy contract. |
| D07 | Rounding direction | RN-even normalization; fixed policy for pair-producing operations, independent of caller mode. | Require caller `FE_TONEAREST`; honor all dynamic modes; separate arithmetic profiles. Assess cost of preserving environment on accelerators. |
| D08 | Augmented arithmetic | Independent semantics; permit augmented helpers as an implementation technique if results satisfy this contract. | Require IEC augmented helpers or their ties-toward-zero rule. Demonstrate cost and compatibility at halfway cases. |
| D09 | Floating-point exceptions | Implementation-defined behavior for flags, intermediate exceptions, signaling NaNs, and supported trapping modes; no prescribed exception behavior. | Stronger portable exception guarantees could be considered if justified by implementation experience and cost. |
| D10 | Mixed arithmetic | Value-set containment and two-component preference on equal sets; constraint violation requiring a diagnostic for incomparable sets, following the N2435 section 3.1 guidance. | For incomparable sets, follow Annex H.4.3's undefined behavior instead. These are the two handling options in 1.8. Review usability of DD/binary128 and DD/extended80 combinations. |
| D11 | Conversions | Two-stage RN-even conversion into pairs; one conversion of the exact sum on exit. | Nearest canonical-pair rounding; dynamic rounding for all conversions; bounded-error conversion. Verify canonicalization and range; exception behavior follows D09. |
| D12 | Syntax and names | `_FloatFloat`, `_DoubleDouble`; `ff`/`FF`, `ddw`/`DDW`; complete specifiers and no default promotions. | Other suffixes or constructor-only constants. `dd`/`DD` are already decimal suffixes. Review function suffixes for library namespace conflicts. |
| D13 | Representation and ABI | Abstract scalar objects with value-returning component getters, constructors, and two-output extraction; no fixed layout or writable component lvalues. | Mandatory two-scalar layout; standard encoding; compatibility alias for IBM `long double`/`__ibm128`; constant-component constructor macro. Compare normalization, range, NaNs, and ABI behavior first. |
| D14 | Characteristics | Dedicated component/nominal macros, nominal-grid lower boundary, and conservative exact decimal digit bounds of 200/1400. | Reuse ordinary limits families with amended definitions; tighter sufficient digit bounds; additional accuracy-region queries. Do not confuse nominal precision with sparse-pair spacing. |
| D15 | Mathematical library | Core synopses and result/error rules plus complete hosted real transcendental families in Y.9; transcendental accuracy is documented and implementation-defined unless a stronger bound is specified. | Require the remaining `<math.h>` interfaces; use a smaller library profile; strengthen per-function accuracy. Validate square-root cost/bounds and the chosen decomposition contract. Fused operations remain deferred. |
| D16 | Text and I/O | Direct narrow/wide input, RN-even formatting of exact sums, exact hex output, decimal round trips, explicit range errors and buffer rules; no new variadic I/O syntax. | New length modifier; pair-based text; only hexadecimal input/output; different range-error criteria. Review output cost separately from arithmetic cost. |
| D17 | Evaluation | Per-operator contracts, no unadvertised FTZ, folding within the same bounds. | Excess evaluation formats; stronger bitwise reproducibility; separate fast arithmetic profile. Test optimizer and constant-evaluator behavior. |
| D18 | Generic dispatch | Use the same common-type rule; diagnose absent functions and invalid mixtures. | Implicit narrowing; library-only named calls; broader generic rules. Check interactions with all existing `<tgmath.h>` macros. |
| D19 | Complex, vectors, reductions | Defer corresponding complex types, vector interfaces, reductions, and MPI bindings. | Include them initially. No implied exact or order-independent reduction guarantee. |
| D20 | Object and implementation modes | Ordinary scalar qualification/atomic rules; conformance macros reflect active mode. | Fixed lock-free representation; different guarantees under optimization flags. Document alignment, padding, atomics, ABI, and mode interoperability. |
| D21 | Two uses of adjacency | Full-value-set `nextafter`; the proposed `nextcanonical` extension selects a strict neighbor on the explicit `2p`-digit subset `G`, with off-grid, zero, infinity, endpoint, and generic rules in Y.9.1/Y.12. | Different model grid; round onto the grid before stepping; another name; defer the extension. Review usability and implementation cost. Canonical pairs already include sparse values. |

## 8. Work required before adoption wording

This revision supplies a concrete candidate contract so subsequent changes can
replace explicit requirements rather than fill placeholders. Adoption still
requires validation of the proposed D06 operator and square-root bounds over
their stated domains, especially underflow, cancellation, and finite endpoints,
and evidence that the guarantees leave sufficient implementation freedom.
The bounds are design proposals, not proved properties of all existing FF/DD
algorithms. Floating-point exception behavior remains implementation-defined
under D09.

A prototype and review should cover exact and halfway normalization, opposite-sign
cancellation, smallest components, overflow avoidance in private intermediates,
sparse pairs, signed zero and NaNs, narrowing from exact sums, and constant/text
conversion without intermediate scalar rounding. Mixed-expression tests should
cover binary32, binary64, extended80, binary128, IBM double-double, decimal types,
and targets with nonmatching `float`/`double` formats. Numerical tests complement
proofs of the stated bounds; they cannot establish those bounds by themselves.

Editorial integration should apply the insertions in 4.3 and the identifier and
documentation summary in Y.14 to the then-current C working draft, with final
paragraph numbers and annex lettering. Section 7 remains the discussion record
for replacing the proposed choices, rather than weakening them implicitly.

## References

- **N2601** — [IEC 60559 interchange and extended types, 15 October 2020](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2601.pdf).
  Structural model for annex-based language/library integration; not a source
  of the FF/DD numerical requirements proposed here.
- **N2844** — [Remove default argument promotions for `_FloatN` types, 8 October 2021](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2844.pdf).
  Correction relevant when using N2601 as a model.
- **N2435** — [ISO/IEC 9899 editor report, September 2019](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2435.pdf),
  section 3.1. Guidance favoring constraint violations for erroneous constructs
  that can always be detected during translation.
- **N3220** — [C working draft, including the integrated IEC floating-type annex](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf).
  Editorial basis for the integration map; final paragraph references remain to
  be supplied.
- **Companion paper** — [Standard support for float-float and double-double arithmetic in C](N_float_float_motivation.md).
  Motivation, existing practice, numerical literature, and augmented-arithmetic
  background. Its requirements checklist is developed here into a preferred
  design; its open form-of-support question is not represented as settled.

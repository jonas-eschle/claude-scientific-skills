---
name: formulate
description: Convert between ROOT TFormula and numexpr expression syntax for HEP analysis. Parse, inspect, and translate mathematical expressions including operators, functions, and physical constants across ROOT, numexpr, and Python/NumPy backends. Part of the Scikit-HEP ecosystem.
license: BSD-3-Clause
metadata:
    skill-author: K-Dense Inc.
---

# formulate

`formulate` is a Python library in the Scikit-HEP ecosystem that converts mathematical expressions between ROOT TFormula syntax and numexpr syntax using a typed abstract syntax tree (AST). It lets you parse expressions from either dialect, inspect their structure (variables, named constants, unnamed constants), and emit them in ROOT, numexpr, or Python/NumPy form — without calling ROOT itself.

## When to Use This Skill

Use this skill when:
- Converting ROOT TFormula selection cuts or computed quantities to numexpr for use with NumPy or Pandas or vice versa
- Translating numexpr expressions back to ROOT for saving to TTree or histogram filling
- Auditing expressions for which variables and named constants they reference
- Migrating an analysis from a ROOT-centric workflow to a Python-centric one (uproot + awkward-array + numexpr)
- Debugging expression syntax differences between ROOT and numexpr dialects
- Checking which physical constants (pi, speed of light, Planck's constant, etc.) appear in an expression
- Understanding why an expression valid in one backend fails in another

## Installation

```bash
uv pip install formulate
# or
pip install formulate
```

**Requirements:** Python >= 3.10, `lark` (grammar parser), `ordered-set`.

The library is pure Python with no ROOT dependency. numexpr is required only when you want to *evaluate* the converted expressions, not when converting them.

Optional for evaluation:

```bash
uv pip install numexpr numpy
```

## Quick Start

```python
import formulate

# Parse a ROOT expression
expr = formulate.from_root("TMath::Sqrt(X_PX**2 + X_PY**2 + X_PZ**2)")

# Convert to numexpr
print(expr.to_numexpr())
# 'sqrt((((X_PX ** 2) + (X_PY ** 2)) + (X_PZ ** 2)))'

# Parse a numexpr expression and convert to ROOT
cut = formulate.from_numexpr("(X_PT > 5) & ((Mu_NHits > 3) | (Mu_PT > 10))")
print(cut.to_root())
# '((X_PT > 5) && ((Mu_NHits > 3) || (Mu_PT > 10)))'

# Inspect what an expression references
expr = formulate.from_root("(A && B) || TMath::Sqrt(1.23) * e_num**1.2 + 5*pi")
print(list(expr.variables))         # ['A', 'B', 'e_num']
print(list(expr.named_constants))   # ['pi']
print(list(expr.unnamed_constants)) # [1.23, 1.2, 5.0]
```

## Core Concepts

### Parse Functions

There are two entry points for parsing:

| Function | Input dialect | Returns |
|---|---|---|
| `formulate.from_root(expr: str)` | ROOT TFormula | AST object |
| `formulate.from_numexpr(expr: str)` | numexpr | AST object |

There is **no** `from_python()` parser. Python/NumPy is supported only as an output format.

### The AST Object

Both parse functions return a typed AST object. It is immutable and reusable.

**Output methods:**

| Method | Description |
|---|---|
| `.to_root()` | Emit expression as ROOT TFormula string |
| `.to_numexpr()` | Emit expression as numexpr string |
| `.to_python()` | Emit expression as Python/NumPy string |

**Introspection properties** — all return `OrderedSet` in the order symbols first appear:

| Property | Type | Description |
|---|---|---|
| `.variables` | `OrderedSet[str]` | Symbolic variable names (not built-in constants) |
| `.named_constants` | `OrderedSet[str]` | Built-in named constants referenced (e.g., `pi`, `exp1`) |
| `.unnamed_constants` | `OrderedSet[float]` | Numeric literals appearing in the expression |

### ParseError

`formulate.ParseError` is raised for syntactically invalid input. It has a `.lark_error` attribute holding the underlying `lark.ParseError` for detailed diagnostics.

```python
try:
    expr = formulate.from_root("TMath::UnknownFunc(x)")
except formulate.ParseError as e:
    print(f"Parse failed: {e}")
    print(f"Underlying lark error: {e.lark_error}")
```

### CLI

A command-line interface is bundled with the package:

```bash
formulate --from-root "TMath::Sqrt(px**2 + py**2)" --to-numexpr
formulate --from-numexpr "pt > 5 & eta < 2.5" --to-root
```

## Common Workflows

### ROOT to numexpr Conversion

The most common use case: you have a ROOT selection string or computed formula and want to evaluate it with numexpr on NumPy arrays.

```python
import formulate
import numexpr as ne
import numpy as np

# Momentum magnitude from ROOT TFormula
momentum_expr = formulate.from_root("TMath::Sqrt(X_PX**2 + X_PY**2 + X_PZ**2)")
numexpr_str = momentum_expr.to_numexpr()
print(numexpr_str)
# 'sqrt((((X_PX ** 2) + (X_PY ** 2)) + (X_PZ ** 2)))'

# Evaluate with numexpr
X_PX = np.array([1.0, 2.0, 3.0])
X_PY = np.array([4.0, 5.0, 6.0])
X_PZ = np.array([7.0, 8.0, 9.0])
result = ne.evaluate(numexpr_str)

# Selection cut with logical operators
selection = formulate.from_root("X_PT > 5000 && Mu_NHits > 3")
print(selection.to_numexpr())
# '((X_PT > 5000) & (Mu_NHits > 3))'
```

### numexpr to ROOT Conversion

Convert a Python-style numexpr expression back to ROOT format for writing to a TTree or feeding into ROOT's selection machinery.

```python
import formulate

# Compound selection cut
cut = formulate.from_numexpr("(X_PT > 5) & ((Mu_NHits > 3) | (Mu_PT > 10))")
print(cut.to_root())
# '((X_PT > 5) && ((Mu_NHits > 3) || (Mu_PT > 10)))'

# Mathematical expression
energy = formulate.from_numexpr("sqrt(px**2 + py**2 + pz**2 + m**2)")
print(energy.to_root())
# 'TMath::Sqrt((((px ** 2) + (py ** 2)) + (pz ** 2)) + (m ** 2))'
```

### Extracting Variables and Constants from Expressions

Use the introspection properties to audit which quantities an expression depends on, separate from the constants.

```python
import formulate

expr = formulate.from_root(
    "TMath::Sqrt(X_PX**2 + X_PY**2) * sin(theta) / (2*pi)"
)

print("Variables:", list(expr.variables))
# ['X_PX', 'X_PY', 'theta']

print("Named constants:", list(expr.named_constants))
# ['pi']

print("Unnamed constants:", list(expr.unnamed_constants))
# [2.0]

# Use to dynamically build a local variable dict for numexpr
local_vars = {name: data[name] for name in expr.variables}
result = ne.evaluate(expr.to_numexpr(), local_dict=local_vars)
```

### Using with numexpr for Evaluation

A full workflow: parse a ROOT cut string, discover its variables, load them from an uproot array, and evaluate.

```python
import formulate
import numexpr as ne
import numpy as np

# Expression originally from ROOT analysis
root_cut = "B_PT > 2000 && TMath::Abs(B_ETA) < 4.5 && Mu_ISMUON == 1"
expr = formulate.from_root(root_cut)

print("Needs variables:", list(expr.variables))
# ['B_PT', 'B_ETA', 'Mu_ISMUON']

ne_cut = expr.to_numexpr()
print("numexpr form:", ne_cut)

# Load data (e.g., from uproot)
# import uproot
# tree = uproot.open("data.root")["DecayTree"]
# arrays = tree.arrays(expr.variables, library="np")

# Simulate arrays
arrays = {
    "B_PT": np.random.uniform(0, 5000, 100_000),
    "B_ETA": np.random.uniform(-5, 5, 100_000),
    "Mu_ISMUON": np.random.randint(0, 2, 100_000).astype(float),
}

mask = ne.evaluate(ne_cut, local_dict=arrays)
selected = {k: v[mask] for k, v in arrays.items()}
print(f"Selected {mask.sum()} of {len(mask)} candidates")
```

### Converting to Python/NumPy

For cases where you want to use standard NumPy functions rather than numexpr's JIT engine:

```python
import formulate

expr = formulate.from_root("TMath::Abs(eta) < 2.5 && TMath::Sqrt(px**2 + py**2) > 500")
print(expr.to_python())
# '((abs(eta) < 2.5) and (sqrt(((px ** 2) + (py ** 2))) > 500))'

# For NumPy, the generated string uses np.* names when relevant
# Evaluate with eval() or compile it for repeated use
import numpy as np
eta = np.array([-2.0, 1.5, 3.0])
px = np.array([300.0, 600.0, 100.0])
py = np.array([400.0, 0.0, 100.0])
# to_python() output is suitable for eval() in a namespace with numpy imported as np
```

### Batch Expression Processing

Process multiple expressions at once from an analysis catalogue.

```python
import formulate

expressions = {
    "momentum":  "TMath::Sqrt(X_PX**2 + X_PY**2 + X_PZ**2)",
    "pt":        "TMath::Sqrt(X_PX**2 + X_PY**2)",
    "selection": "X_PT > 5000 && B_BPVIPCHI2 < 25",
}

results = {}
for name, root_expr in expressions.items():
    try:
        ast = formulate.from_root(root_expr)
        results[name] = {
            "numexpr":         ast.to_numexpr(),
            "variables":       list(ast.variables),
            "named_constants": list(ast.named_constants),
        }
    except formulate.ParseError as e:
        results[name] = {"error": str(e)}

for name, info in results.items():
    print(f"\n{name}:")
    for k, v in info.items():
        print(f"  {k}: {v}")
```

### Error Handling

Always wrap parsing in a try/except when processing user-supplied or file-loaded expressions.

```python
import formulate

def safe_convert(expr_str: str, from_format: str = "root") -> str | None:
    """Convert expression, returning None and printing an error on failure."""
    try:
        if from_format == "root":
            ast = formulate.from_root(expr_str)
        else:
            ast = formulate.from_numexpr(expr_str)
        return ast.to_numexpr() if from_format == "root" else ast.to_root()
    except formulate.ParseError as e:
        print(f"Could not parse '{expr_str}': {e}")
        return None

# Conversion errors per backend (raised by to_root() / to_numexpr())
xor_expr = formulate.from_numexpr("a ^ b")
try:
    xor_expr.to_root()
except Exception as e:
    # XOR cannot be expressed in ROOT TFormula
    print(f"Conversion error: {e}")

inf_expr = formulate.from_root("x > inf")
try:
    inf_expr.to_numexpr()
except Exception as e:
    # inf and nan cannot be converted to numexpr
    print(f"Conversion error: {e}")
```

## Supported Operators

| Operation | ROOT TFormula | numexpr | Python/NumPy |
|---|---|---|---|
| Addition | `a + b` | `a + b` | `a + b` |
| Subtraction | `a - b` | `a - b` | `a - b` |
| Multiplication | `a * b` | `a * b` | `a * b` |
| Division | `a / b` | `a / b` | `a / b` |
| Power | `a**b` | `a**b` | `a**b` |
| Unary minus | `-a` | `-a` | `-a` |
| Equal | `a == b` | `a == b` | `a == b` |
| Not equal | `a != b` | `a != b` | `a != b` |
| Less than | `a < b` | `a < b` | `a < b` |
| Less or equal | `a <= b` | `a <= b` | `a <= b` |
| Greater than | `a > b` | `a > b` | `a > b` |
| Greater or equal | `a >= b` | `a >= b` | `a >= b` |
| Logical AND | `a && b` | `a & b` | `a and b` |
| Logical OR | `a \|\| b` | `a \| b` | `a or b` |
| Logical NOT | `!a` | `~a` | `not a` |
| XOR | *(not supported)* | `a ^ b` | `a ^ b` |
| Bitwise AND | `a & b` | `a & b` | `a & b` |
| Bitwise OR | `a \| b` | `a \| b` | `a \| b` |

**Key differences:**
- ROOT uses `&&` / `||` for logical AND/OR; numexpr uses `&` / `|`
- ROOT uses `!` for logical NOT; numexpr uses `~`
- XOR (`^`) is supported in numexpr and Python but **cannot be converted to ROOT**

## Supported Functions

The following mathematical functions are supported. ROOT uses `TMath::` namespace; numexpr and Python use bare names or `np.` prefix.

| Function | ROOT | numexpr | Python/NumPy |
|---|---|---|---|
| Square root | `TMath::Sqrt(x)` | `sqrt(x)` | `sqrt(x)` |
| Absolute value | `TMath::Abs(x)` | `abs(x)` | `abs(x)` |
| Sine | `sin(x)` | `sin(x)` | `sin(x)` |
| Cosine | `cos(x)` | `cos(x)` | `cos(x)` |
| Tangent | `tan(x)` | `tan(x)` | `tan(x)` |
| Arc sine | `asin(x)` | `arcsin(x)` | `arcsin(x)` |
| Arc cosine | `acos(x)` | `arccos(x)` | `arccos(x)` |
| Arc tangent | `atan(x)` | `arctan(x)` | `arctan(x)` |
| Arc tangent 2 | `atan2(y, x)` | `arctan2(y, x)` | `arctan2(y, x)` |
| Hyperbolic sine | `sinh(x)` | `sinh(x)` | `sinh(x)` |
| Hyperbolic cosine | `cosh(x)` | `cosh(x)` | `cosh(x)` |
| Hyperbolic tangent | `tanh(x)` | `tanh(x)` | `tanh(x)` |
| Natural log | `log(x)` | `log(x)` | `log(x)` |
| Log base 10 | `log10(x)` | `log10(x)` | `log10(x)` |
| Exponential | `exp(x)` | `exp(x)` | `exp(x)` |
| Floor | `floor(x)` | `floor(x)` | `floor(x)` |
| Ceiling | `ceil(x)` | `ceil(x)` | `ceil(x)` |
| Power | `pow(x, n)` | `x**n` | `x**n` |
| Sign | `TMath::Sign(x)` | `where(x<0,-1,1)` | `sign(x)` |
| Minimum | `min(a, b)` | `where(a<b,a,b)` | `min(a,b)` |
| Maximum | `max(a, b)` | `where(a>b,a,b)` | `max(a,b)` |

## Named Constants

Physical and mathematical constants available in expressions by name. These appear in `.named_constants` rather than `.variables`.

**Important (v1.0.1+):** Short aliases (`c`, `h`, `k`, `e`) were removed. Always use the full names below.

| Constant name | ROOT alias | Approximate value | Description |
|---|---|---|---|
| `pi` | `TMath::Pi()` | 3.14159265358979 | Ratio of circumference to diameter |
| `exp1` | `TMath::E()` | 2.71828182845905 | Euler's number (base of natural log) |
| `tau` | `TMath::TwoPi()` | 6.28318530717959 | 2π |
| `inf` | *(ROOT only)* | infinity | Positive infinity |
| `nan` | *(ROOT only)* | NaN | Not a Number |
| `c_light` | `TMath::C()` | 2.99792458e+10 | Speed of light (cm/s) |
| `h_planck` | `TMath::H()` | 6.62606896e-27 | Planck's constant (erg·s) |
| `k_boltzmann` | `TMath::K()` | 1.3806504e-16 | Boltzmann constant (erg/K) |
| `eminus` | `TMath::Qe()` | 4.80320427e-10 | Elementary charge (esu) |
| `eplus` | *(positive)* | 4.80320427e-10 | Positron charge (esu) |
| `sigma` | `TMath::Sigma()` | 5.6704e-5 | Stefan-Boltzmann constant |
| `Na` | `TMath::Na()` | 6.02214199e+23 | Avogadro's number |
| `R` | `TMath::R()` | 8.314472e+7 | Ideal gas constant (erg/mol/K) |

**Backend restrictions:**
- `inf` and `nan` are **not supported in numexpr** output — attempting `to_numexpr()` on an expression containing them raises an error
- All other named constants convert to their numeric values in numexpr/Python output

```python
import formulate

expr = formulate.from_root("x / c_light + pi")
print(list(expr.named_constants))  # ['c_light', 'pi']
print(expr.to_numexpr())           # numeric values substituted for c_light and pi
```

## Limitations and Pitfalls

1. **Operator precedence trap in numexpr**: In numexpr, `&` and `|` bind *less* tightly than comparisons, which is the opposite of Python's built-in bitwise operators and contrary to what most physicists expect. The expression `pt > 5 & eta < 2.5` is parsed as `pt > (5 & eta) < 2.5`, not `(pt > 5) & (eta < 2.5)`. **Always parenthesize boolean sub-expressions**: `(pt > 5) & (eta < 2.5)`.

2. **XOR cannot go to ROOT**: `a ^ b` is valid numexpr/Python but has no ROOT TFormula equivalent. `to_root()` raises `NotImplementedError`.

3. **`inf` and `nan` cannot go to numexpr**: These constants exist only in the ROOT backend. `to_numexpr()` raises an error on expressions containing them.

4. **Matrix/array indexing is not supported in numexpr**: ROOT indexing syntax `arr[i][j]` cannot be translated. Use Python-level indexing outside the expression string.

5. **No `from_python()` parser**: formulate only parses ROOT and numexpr dialects. Python/NumPy is an output format only.

6. **No ternary operator**: Neither ROOT's nor Python's ternary conditional is supported.

7. **No user-defined functions**: Only the built-in function set is recognised. Calls to custom functions raise `ParseError`.

8. **Short constant aliases removed in v1.0.1**: The single-letter aliases `c`, `h`, `k`, `e` were removed. Use `c_light`, `h_planck`, `k_boltzmann`, `eminus`/`eplus` instead. Code written against older versions will get `ParseError` on these names.

9. **Deeply nested expressions**: The Lark parser has a default recursion limit. Extremely deep nesting (hundreds of levels) may hit Python's recursion limit.

10. **ROOT-style array indexing**: `x[0]` or `x[i]` in TFormula branch expressions is not translatable to numexpr. Use awkward-array slicing instead.

## Integration with Scikit-HEP

formulate is designed to interoperate with the broader Scikit-HEP stack:

### uproot + formulate

```python
import uproot
import formulate
import numexpr as ne

# Open a ROOT file
with uproot.open("analysis.root") as f:
    tree = f["DecayTree"]

    # Parse a ROOT cut and discover required branches
    cut = formulate.from_root("B_PT > 2000 && TMath::Abs(B_ETA) < 4.5")
    branches = list(cut.variables)

    # Load only the needed arrays
    arrays = tree.arrays(branches, library="np")
    mask = ne.evaluate(cut.to_numexpr(), local_dict=dict(zip(branches, [arrays[b] for b in branches])))
    print(f"Pass rate: {mask.mean():.3%}")
```

### awkward-array + formulate

```python
import awkward as ak
import formulate

# formulate discovers which columns are needed
expr = formulate.from_root("TMath::Sqrt(Mu_PX**2 + Mu_PY**2)")
print(list(expr.variables))  # ['Mu_PX', 'Mu_PY']

# Use with awkward arrays via numpy
import numpy as np
result = np.sqrt(ak.to_numpy(muons["Mu_PX"])**2 + ak.to_numpy(muons["Mu_PY"])**2)
```

### coffea + formulate

```python
import formulate

# Convert ROOT cuts from a cut catalogue to numexpr for coffea processors
cut_catalogue = {
    "signal_region": "B_BPVIPCHI2 < 25 && B_BPVVCHI2NDOF < 9 && B_PT > 2000",
    "sideband":      "B_MM > 5500 || B_MM < 5000",
}

for region, cut_str in cut_catalogue.items():
    ast = formulate.from_root(cut_str)
    print(f"{region}: {ast.to_numexpr()}")
    print(f"  needs: {list(ast.variables)}")
```

### hist + formulate

```python
import formulate

# Build axis labels from expression
expr = formulate.from_root("TMath::Log10(B_BPVIPCHI2)")
python_label = expr.to_python()  # Use as axis label in hist
```

## Bundled Resources

### scripts/convert_expression.py

Single-expression conversion and inspection tool. Parses one expression from the command line, converts it to any target format, and optionally shows variables, constants, and the raw AST.

```bash
python scripts/convert_expression.py \
    --from-root "TMath::Sqrt(px**2 + py**2)" \
    --to-numexpr

python scripts/convert_expression.py \
    --from-numexpr "(pt > 5) & (eta < 2.5)" \
    --to-root \
    --show-variables \
    --show-named-constants

python scripts/convert_expression.py \
    --from-root "5*pi + TMath::Sqrt(A**2 + B**2)" \
    --to-python \
    --show-ast
```

### scripts/batch_convert.py

Converts all expressions in a JSON or CSV file. Accepts `--from-format` and `--to-format`. Writes output as JSON or CSV with both original and converted forms. Reports conversion failures without aborting the whole batch and prints a summary (success/failure counts).

```bash
python scripts/batch_convert.py \
    expressions.json \
    --from-format root \
    --to-format numexpr \
    --output converted.json

python scripts/batch_convert.py \
    cuts.csv \
    --from-format root \
    --to-format numexpr \
    --output converted.csv
```

### scripts/ast_inspector.py

Deep inspection tool. Parses an expression and prints a pretty-formatted view of its full AST tree, lists all variables, named constants, and unnamed constants, and attempts conversion to all three backends — marking those that fail and why.

```bash
python scripts/ast_inspector.py \
    --from-root "B_PT > 2000 && TMath::Abs(B_ETA) < 4.5 && !B_HASMUON"

python scripts/ast_inspector.py \
    --from-numexpr "a ^ b | c"
```

### references/api_reference.md

Complete API documentation for all public functions, the AST class hierarchy, properties, methods, and the `ParseError` exception. Includes CLI usage and quick-lookup operator tables.

### references/expression_syntax.md

Side-by-side syntax reference: operator mapping table, function availability per backend, named constant table, and a collection of common HEP analysis patterns with their ROOT and numexpr equivalents.

## Additional Resources

- **formulate GitHub**: https://github.com/scikit-hep/formulate
- **formulate documentation**: https://formulate.readthedocs.io/
- **Scikit-HEP ecosystem**: https://scikit-hep.org/
- **uproot** (read/write ROOT files from Python): https://github.com/scikit-hep/uproot5
- **awkward-array** (jagged/irregular arrays): https://github.com/scikit-hep/awkward
- **coffea** (columnar HEP analysis framework): https://github.com/CoffeaTeam/coffea
- **hist** (histogram library): https://github.com/scikit-hep/hist
- **numexpr documentation**: https://numexpr.readthedocs.io/
- **ROOT TFormula reference**: https://root.cern/doc/master/classTFormula.html

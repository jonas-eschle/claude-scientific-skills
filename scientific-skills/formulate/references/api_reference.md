# formulate API Reference

Quick-access reference for all public APIs in the `formulate` library (scikit-hep/formulate).

---

## Public Functions

### `formulate.from_root(expression: str) -> AST`

Parse a ROOT TFormula expression string and return a typed AST.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `expression` | `str` | A ROOT TFormula expression, e.g. `"TMath::Sqrt(px**2 + py**2)"` |

**Returns** — an `AST` object (immutable, reusable).

**Raises** — `formulate.ParseError` if the expression cannot be parsed.

**Example**

```python
import formulate

expr = formulate.from_root("TMath::Sqrt(X_PX**2 + X_PY**2 + X_PZ**2)")
```

---

### `formulate.from_numexpr(expression: str) -> AST`

Parse a numexpr expression string and return a typed AST.

**Parameters**

| Name | Type | Description |
|---|---|---|
| `expression` | `str` | A numexpr expression, e.g. `"(pt > 5) & (eta < 2.5)"` |

**Returns** — an `AST` object (immutable, reusable).

**Raises** — `formulate.ParseError` if the expression cannot be parsed.

**Example**

```python
import formulate

cut = formulate.from_numexpr("(X_PT > 5) & ((Mu_NHits > 3) | (Mu_PT > 10))")
```

---

## AST Class

The `AST` class is the return type of both parse functions. It is an immutable node tree representing the parsed expression.

### Output Methods

#### `AST.to_root() -> str`

Emit the expression in ROOT TFormula syntax.

**Raises** if the AST contains constructs that have no ROOT equivalent (e.g. XOR `^`).

```python
expr = formulate.from_numexpr("(pt > 5) & (eta < 2.5)")
print(expr.to_root())   # '((pt > 5) && (eta < 2.5))'
```

---

#### `AST.to_numexpr() -> str`

Emit the expression in numexpr syntax.

**Raises** if the AST contains constructs that have no numexpr equivalent (e.g. `inf`, `nan`).

```python
expr = formulate.from_root("TMath::Sqrt(px**2 + py**2)")
print(expr.to_numexpr())  # 'sqrt(((px ** 2) + (py ** 2)))'
```

---

#### `AST.to_python() -> str`

Emit the expression in Python/NumPy syntax.  Uses `and` / `or` / `not` for logical operators, `np.sqrt` etc. for math functions.

```python
expr = formulate.from_root("TMath::Sqrt(px**2 + py**2)")
print(expr.to_python())   # 'sqrt(((px ** 2) + (py ** 2)))'
```

---

### Introspection Properties

All three properties return `OrderedSet` instances preserving the order in which symbols first appear in the expression.

#### `AST.variables` → `OrderedSet[str]`

The set of free symbolic variable names referenced by the expression.  Named constants (e.g. `pi`, `exp1`) are **not** included here; they appear in `named_constants`.

```python
expr = formulate.from_root("A + pi * B")
list(expr.variables)  # ['A', 'B']
```

---

#### `AST.named_constants` → `OrderedSet[str]`

The set of built-in named physical/mathematical constants referenced by the expression.

```python
expr = formulate.from_root("x / c_light + pi")
list(expr.named_constants)  # ['c_light', 'pi']
```

---

#### `AST.unnamed_constants` → `OrderedSet[float | int]`

The set of raw numeric literals that appear in the expression.

```python
expr = formulate.from_root("2.5 * x + 100")
list(expr.unnamed_constants)  # [2.5, 100]
```

---

## ParseError Exception

```python
formulate.ParseError
```

Raised by `from_root()` and `from_numexpr()` when the input string cannot be parsed.

### Attributes

| Attribute | Type | Description |
|---|---|---|
| `.lark_error` | `lark.ParseError` or `None` | The underlying parse error from the Lark grammar engine. Useful for detailed diagnostics. |

### Usage

```python
try:
    expr = formulate.from_root("TMath::UnknownFunc(x)")
except formulate.ParseError as e:
    print(f"Parse failed: {e}")
    if e.lark_error:
        print(f"Lark detail: {e.lark_error}")
```

---

## CLI Reference

The `formulate` package ships a command-line tool installed as `formulate` on `$PATH`.

### Synopsis

```
formulate --from-root EXPR --to-numexpr
formulate --from-root EXPR --to-python
formulate --from-numexpr EXPR --to-root
formulate --from-numexpr EXPR --to-python
```

### Flags

| Flag | Description |
|---|---|
| `--from-root EXPR` | Parse EXPR as ROOT TFormula |
| `--from-numexpr EXPR` | Parse EXPR as numexpr |
| `--to-root` | Emit in ROOT TFormula |
| `--to-numexpr` | Emit in numexpr |
| `--to-python` | Emit in Python/NumPy |

### Examples

```bash
# Convert a momentum formula
formulate --from-root "TMath::Sqrt(px**2 + py**2)" --to-numexpr

# Convert a selection cut
formulate --from-numexpr "(pt > 5) & (eta < 2.5)" --to-root
```

---

## Operator Quick-Lookup Table

| Operation | ROOT | numexpr | Python |
|---|---|---|---|
| Add | `a + b` | `a + b` | `a + b` |
| Subtract | `a - b` | `a - b` | `a - b` |
| Multiply | `a * b` | `a * b` | `a * b` |
| Divide | `a / b` | `a / b` | `a / b` |
| Power | `a**b` | `a**b` | `a**b` |
| Unary minus | `-a` | `-a` | `-a` |
| Equal | `a == b` | `a == b` | `a == b` |
| Not equal | `a != b` | `a != b` | `a != b` |
| Less | `a < b` | `a < b` | `a < b` |
| Less/equal | `a <= b` | `a <= b` | `a <= b` |
| Greater | `a > b` | `a > b` | `a > b` |
| Greater/equal | `a >= b` | `a >= b` | `a >= b` |
| Logical AND | `a && b` | `a & b` | `a and b` |
| Logical OR | `a \|\| b` | `a \| b` | `a or b` |
| Logical NOT | `!a` | `~a` | `not a` |
| XOR | *(none)* | `a ^ b` | `a ^ b` |
| Bitwise AND | `a & b` | `a & b` | `a & b` |
| Bitwise OR | `a \| b` | `a \| b` | `a \| b` |

---

## Function Quick-Lookup Table

| Math function | ROOT | numexpr | Python |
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
| Sinh | `sinh(x)` | `sinh(x)` | `sinh(x)` |
| Cosh | `cosh(x)` | `cosh(x)` | `cosh(x)` |
| Tanh | `tanh(x)` | `tanh(x)` | `tanh(x)` |
| Natural log | `log(x)` | `log(x)` | `log(x)` |
| Log base 10 | `log10(x)` | `log10(x)` | `log10(x)` |
| Exponential | `exp(x)` | `exp(x)` | `exp(x)` |
| Floor | `floor(x)` | `floor(x)` | `floor(x)` |
| Ceiling | `ceil(x)` | `ceil(x)` | `ceil(x)` |
| Power | `pow(x, n)` | `x**n` | `x**n` |
| Sign | `TMath::Sign(x)` | `where(x<0,-1,1)` | `sign(x)` |
| Min | `min(a, b)` | `where(a<b,a,b)` | `min(a,b)` |
| Max | `max(a, b)` | `where(a>b,a,b)` | `max(a,b)` |

---

## Named Constants Table

| Constant | ROOT form | Value | Description |
|---|---|---|---|
| `pi` | `TMath::Pi()` | 3.14159265358979 | π |
| `exp1` | `TMath::E()` | 2.71828182845905 | Euler's number e |
| `tau` | `TMath::TwoPi()` | 6.28318530717959 | 2π |
| `inf` | — | +∞ | Positive infinity (ROOT output only) |
| `nan` | — | NaN | Not-a-Number (ROOT output only) |
| `c_light` | `TMath::C()` | 2.99792458e+10 | Speed of light in vacuum (cm/s) |
| `h_planck` | `TMath::H()` | 6.62606896e-27 | Planck's constant (erg·s) |
| `k_boltzmann` | `TMath::K()` | 1.3806504e-16 | Boltzmann constant (erg/K) |
| `eminus` | `TMath::Qe()` | 4.80320427e-10 | Electron charge (esu) |
| `eplus` | — | 4.80320427e-10 | Positron charge (esu) |
| `sigma` | `TMath::Sigma()` | 5.6704e-5 | Stefan-Boltzmann constant |
| `Na` | `TMath::Na()` | 6.02214199e+23 | Avogadro's number |
| `R` | `TMath::R()` | 8.314472e+7 | Ideal gas constant (erg/mol/K) |

**Note:** `inf` and `nan` are available only in ROOT-dialect parsing and ROOT output. They cannot be emitted by `to_numexpr()`.

---

## Known Conversion Limitations

| Situation | Error type | Notes |
|---|---|---|
| `a ^ b` → ROOT | `NotImplementedError` or similar | XOR has no ROOT TFormula equivalent |
| `inf` or `nan` → numexpr | `NotImplementedError` or similar | numexpr does not support these as literals |
| Array indexing `arr[i][j]` → numexpr | `NotImplementedError` | Use Python-level indexing instead |
| User-defined function call | `ParseError` | Only built-in function set is supported |
| Ternary conditional | `ParseError` | Not supported in any backend |

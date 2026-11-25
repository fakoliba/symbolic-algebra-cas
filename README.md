# Exact Symbolic Algebra and Differentiation

A compact symbolic algebra system using exact rational coefficients, canonical expression trees, simplification, and multivariable differentiation.

This repository is a standalone Python project. It uses the Python standard library and is designed to work offline.

## Project goals

- Represent constants, variables, sums, products, integer powers, sin, cos, and ln as expression nodes.
- Use fractions.Fraction for exact rational coefficients.
- Normalize operand order and simplify common identities and constant expressions.
- Differentiate supported expressions symbolically with respect to a selected variable.
- Evaluate expressions numerically within documented domains for validation.

## Design boundaries

- Keep parsing, expression representation, simplification, differentiation, and evaluation separate.
- Make canonicalization deterministic so equivalent supported forms compare consistently.
- Report unsupported operations and invalid function domains explicitly.
- Limit the system to a documented subset rather than claiming general-purpose computer algebra.

## Verification plan

The test suite will use deterministic inputs and local temporary files only. It will not require internet access, external services, or third-party packages. Key checks include:

- Exact expected derivatives for constants, variables, sums, products, integer powers, and supported functions.
- Equivalent supported expressions normalize to the same canonical form.
- Seeded multivariable expressions agree with numerical derivative checks away from singularities.
- Invalid logarithm and power domains produce clear errors.

## Run tests

From the repository root:

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

## Project structure

```text
src/symbolic_cas/    Python package
tests/               Automated tests
docs/                Detailed specification and design notes
```

The project is licensed under the [MIT License](LICENSE).

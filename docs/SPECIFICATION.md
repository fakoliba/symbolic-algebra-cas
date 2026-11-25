# Exact Symbolic Algebra and Differentiation — Specification

## Purpose

A compact symbolic algebra system using exact rational coefficients, canonical expression trees, simplification, and multivariable differentiation.

## Functional scope

- Represent constants, variables, sums, products, integer powers, sin, cos, and ln as expression nodes.
- Use fractions.Fraction for exact rational coefficients.
- Normalize operand order and simplify common identities and constant expressions.
- Differentiate supported expressions symbolically with respect to a selected variable.
- Evaluate expressions numerically within documented domains for validation.

## Design constraints

- Keep parsing, expression representation, simplification, differentiation, and evaluation separate.
- Make canonicalization deterministic so equivalent supported forms compare consistently.
- Report unsupported operations and invalid function domains explicitly.
- Limit the system to a documented subset rather than claiming general-purpose computer algebra.

## Test plan

- Exact expected derivatives for constants, variables, sums, products, integer powers, and supported functions.
- Equivalent supported expressions normalize to the same canonical form.
- Seeded multivariable expressions agree with numerical derivative checks away from singularities.
- Invalid logarithm and power domains produce clear errors.

## Offline requirements

All core behavior and tests must run locally with Python's standard library. Test data is generated or embedded in the test suite. No network access is required.

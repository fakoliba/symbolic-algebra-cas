# Exact Symbolic Algebra System

Build an offline symbolic algebra tool in Python that parses mathematical expressions, represents exact rational polynomials canonically, differentiates them, substitutes values, and checks polynomial identities. The implementation uses only the Python standard library, including `fractions.Fraction`.

## Project goals

- Parse a documented expression language with variables, rational constants, sums, products, integer powers, and selected functions.
- Represent multivariable polynomials sparsely with a stable variable and monomial ordering.
- Normalize equivalent polynomial expressions to one canonical form with exact rational coefficients.
- Compute partial derivatives and substitutions without converting exact values to floats.
- Simplify supported rational expressions while retaining conditions that describe excluded denominator values.
- Evaluate expressions numerically and report domain errors explicitly.
- Provide a readable formatter and a small command-line interface.

## Hard engineering challenge

Build a deterministic canonical form for multivariable polynomials and preserve domain restrictions while simplifying rational expressions. Equivalent supported polynomials must compare structurally after normalization; cancellation must not silently erase points where the original denominator was zero. Derivative and substitution results must remain exact.

## Verification

Test exact derivatives and identities, parser precedence, canonical-form stability, substitutions, and domain guards. Compare symbolic derivatives with numerical finite differences on seeded points away from singularities, and verify that simplification never evaluates an expression at a disallowed point.

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

See [the specification](docs/SPECIFICATION.md) for milestones, acceptance criteria, and exclusions. Licensed under the [MIT License](LICENSE).

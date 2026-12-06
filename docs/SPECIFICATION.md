# Exact Symbolic Algebra System — Specification

## Goal

Implement a small but coherent computer algebra system that makes exact symbolic transformations auditable. Support a well-defined mathematical subset and clearly report expressions outside it.

## Functional scope

1. **Parser and expression model:** tokenize and parse numeric literals, identifiers, unary signs, `+`, `-`, `*`, `/`, integer powers, parentheses, and selected calls (`sin`, `cos`, `ln`). Preserve source spans for parse errors.
2. **Exact values:** represent rational constants with `fractions.Fraction`; avoid float conversion in parsing, simplification, polynomial arithmetic, and differentiation.
3. **Sparse polynomial core:** support multivariable monomials using exponent tuples under a documented variable ordering. Combine like terms, remove zero coefficients, and use deterministic canonical ordering for structural equality and stable output.
4. **Expression normalization:** convert supported polynomial expressions to the sparse canonical form. Apply documented identities for constants, zero/one, signs, and integer powers. Enforce expansion/term limits with explicit errors rather than exhausting memory.
5. **Differentiation:** compute partial derivatives for the supported polynomial and function subset, including product, power, and chain rules where defined. Preserve exact coefficients.
6. **Rational expressions and domains:** represent numerator/denominator expressions and retain nonzero-denominator conditions from the original expression. Simplification may reduce supported common factors but must keep the original domain guard, so simplifying `x/x` does not make the value at `x=0` valid.
7. **Substitution and evaluation:** support simultaneous variable substitution, exact polynomial evaluation for rational inputs, and numeric evaluation for supported transcendental functions. Reject division by zero, invalid logarithms, and unsupported powers clearly.
8. **User interface:** provide a stable formatter and a small local CLI for parse, simplify, differentiate, substitute, and evaluate operations.

## Hard engineering challenge

Design canonical sparse multivariate polynomial operations that remain deterministic across parse order, then layer domain-aware rational simplification on top. The system must prove supported polynomial identities by comparing exact normal forms while preserving excluded inputs from original denominators through simplification and substitution.

## Milestones

1. Define grammar, source spans, expression nodes, and exact literal parsing.
2. Implement sparse monomial/polynomial arithmetic and canonical formatting.
3. Add simplification, variable ordering, expansion limits, and polynomial identity checks.
4. Add partial differentiation, simultaneous substitution, and exact evaluation.
5. Add rational domain guards, selected function rules, numerical cross-checks, and CLI.

## Acceptance criteria

- Equivalent supported polynomial forms, regardless of operand order or grouping, normalize to the same deterministic representation.
- Exact rational coefficients survive arithmetic, differentiation, substitution, and exact evaluation.
- Partial derivatives match hand-derived cases for sums, products, powers, and supported functions.
- Simultaneous substitutions use original bindings consistently and do not cascade accidentally unless explicitly requested.
- Rational simplification preserves the original denominator's excluded domain points, including cancellation cases.
- Unsupported forms, invalid domains, and expansion-limit violations produce specific errors with source context.
- Seeded numerical checks agree with symbolic derivatives within a documented tolerance away from singularities.
- CLI output is stable for equivalent inputs and can run without network access.

## Constraints and exclusions

Use Python's standard library only. Keep polynomials and rational functions within documented degree/term limits. General-purpose factorization, arbitrary transcendental identities, symbolic integration, Gröbner bases, matrices, units, and unbounded expansion are out of scope. State approximation behavior for floating-point transcendental evaluation.

## Test approach

Use `unittest` with exact expected `Fraction` coefficients, generated bounded polynomials, parser/error cases, and temporary CLI subprocesses. Check canonicalization idempotence, arithmetic identities, derivative rules, domain preservation after simplification, and numerical derivative comparisons at seeded nonsingular points.

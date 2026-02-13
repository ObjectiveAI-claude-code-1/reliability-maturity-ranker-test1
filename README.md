# Reliability Maturity Ranker

A sophisticated ObjectiveAI function that ranks candidate software libraries by production readiness and stability for a given project context.

## Overview

The Reliability Maturity Ranker evaluates libraries across seven critical dimensions that determine whether code is suitable for production systems:

1. **Track Record**: How long has the library been in active, continuous production use?
2. **Version Stability**: Does it follow semantic versioning and manage breaking changes responsibly?
3. **Bug Density & Responsiveness**: Are issues triaged and fixed promptly by maintainers?
4. **Test Coverage**: Does the library maintain comprehensive test suites with active CI/CD?
5. **Edge Case Handling**: Does it gracefully handle nulls, concurrency, large datasets, and other edge cases?
6. **Production Adoption**: Is it used by significant, demanding projects in production?
7. **Regression Discipline**: When bugs are fixed, are regression tests added to prevent recurrence?

## Function Type

`vector.function` - Accepts multiple candidate libraries and returns a probability distribution ranking them by reliability.

## Inputs

### context (string)
A description of the project's requirements and stability constraints. Examples:
- "Medical device system requiring zero downtime and regulatory compliance"
- "Early-stage startup building an MVP with rapid iteration expected"
- "High-frequency trading system with millions of transactions per hour"
- "Content management system with long-lived production deployments"

The context is crucial because reliability requirements vary significantly by use case.

### items (array of strings or composites)
An array of 2+ candidate libraries to evaluate. Each item can be:
- A text description (library name, README excerpt, documentation)
- A composite array of text descriptions

## Outputs

Returns a probability distribution (array of scores summing to ~1.0) where each score represents the comparative production readiness of the corresponding library input.

Higher scores indicate greater reliability and suitability for production use in the specified context.

## Implementation

The function uses 8 vector completion tasks that evaluate each dimension:

1. **Track Record Assessment** - Evaluates release history, maintainer longevity, and ecosystem adaptation
2. **Version Stability Assessment** - Evaluates semver adherence and breaking change management
3. **Bug Handling Assessment** - Evaluates issue triage speed and maintainer responsiveness
4. **Test Coverage Assessment** - Evaluates test comprehensiveness and CI/CD health
5. **Edge Case Handling Assessment** - Evaluates defensive programming and robustness
6. **Production Adoption Assessment** - Evaluates quality of adoption by demanding users
7. **Regression Discipline Assessment** - Evaluates learning culture and test suite growth
8. **Holistic Readiness Assessment** - Synthesizes all dimensions with context awareness

Each task produces a normalized probability score for the ranked libraries. The function averages across all tasks to produce the final distribution.

## Example Usage

**Medical Device Context:**
```
context: "Medical device system requiring zero downtime and handling life-critical data"
items: [
  "Rust library with 8-year track record, zero breaking changes since v1.0, 95% test coverage, formal verification, used in pacemakers",
  "Python library v0.7.3 with weekly releases, frequent API changes, 60% coverage, limited production use"
]
```

Expected output: First library scores much higher (~0.85+) due to exceptional track record, stability, and regression discipline combined with critical context.

**Startup MVP Context:**
```
context: "Early-stage startup prioritizing speed to market, expecting rapid iteration"
items: [
  "v0.8.0 library with monthly releases, breaking changes but migration guides, 50% coverage, 200+ startup users",
  "v12.4.3 stable library with strict semver, 92% coverage, Fortune 500 adoption, conservative pace"
]
```

Expected output: More balanced scoring; startup context values velocity and community over maturity, so the first library may score comparably despite lower maturity.

## Key Design Decisions

1. **Comparative Ranking**: The function ranks libraries relative to each other, not against absolute reliability standards
2. **Context-Aware**: Evaluation weights shift based on project requirements (medical device vs. prototype)
3. **Multidimensional**: No single dimension is disqualifying; synthesis considers trade-offs
4. **Transparent Criteria**: Each dimension is explicitly evaluated with clear criteria
5. **Learning Orientation**: Regression discipline is weighted heavily, as it represents institutional learning

## Test Coverage

The function includes 19 diverse test inputs covering:
- Critical systems (medical devices, financial trading)
- Speed-focused contexts (startup MVPs)
- Domain-specific requirements (crypto, HFT, real-time streaming)
- Ecosystem survival (platform/language migration)
- Mixed signals (popular but degrading libraries)
- Extreme contexts (very new libraries, abandoned projects)

## Philosophy

Reliability is not a feature to be advertised but a quality to be demonstrated through:
- Sustained engineering discipline over many years
- Transparent stewardship and communication
- The accumulated weight of time, testing, and learning
- Proven adoption in demanding production environments

The Reliability Maturity Ranker helps teams make informed dependency decisions by systematically evaluating these signals.

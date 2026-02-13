# ESSAY_TASKS: Reliability Maturity Ranker

This document describes the key tasks that the **Reliability Maturity Ranker** function must perform to evaluate and compare the production readiness and stability of software libraries. Each task corresponds to one of the seven dimensions of reliability maturity identified in ESSAY.md, plus a holistic assessment task.

---

## Task 1: Evaluate Track Record and Active Production Use

**Dimension:** Track Record - The Weight of Time

**Purpose:** Assess how long the library has been in continuous, active production use and whether it has survived ecosystem evolution.

**What to evaluate:**
- Release history continuity: Are there regular releases over years, or sporadic bursts followed by abandonment?
- Maintainer commitment longevity: Have core maintainers been involved for extended periods, or is there high turnover?
- Survival through ecosystem shifts: Has the library successfully adapted to major platform, language, or dependency upgrades?
- Evidence of production deployment: Are there public testimonials, case studies, or blog posts from companies using this in production?
- Distinction between "old" and "battle-tested": Is the library actively maintained and deployed, or merely old and stagnant?

**Rating scale:** 
- Minimal: New library (<1 year) with no production testimonials
- Limited: 1-2 years with some production use
- Moderate: 2-4 years with regular releases and some production adoption
- Strong: 4+ years with continuous releases and documented production use
- Exceptional: 5+ years with sustained maintainer commitment, documented survival through ecosystem shifts, and broad production adoption

---

## Task 2: Evaluate Version Stability and Semantic Versioning Discipline

**Dimension:** Version Stability - The Discipline of the Contract

**Purpose:** Assess whether the library follows semantic versioning, manages breaking changes responsibly, and provides stable APIs.

**What to evaluate:**
- Semantic versioning adherence: Does the library follow semver faithfully, or introduce breaking changes in minor/patch versions?
- Breaking change frequency: How often does the major version increment? Frequent major versions signal instability.
- Pre-1.0 status: If the library is version 0.x.y, how long has it been in that state? Is there a roadmap to 1.0?
- Migration path quality: When breaking changes occur, are migration guides, deprecation warnings, and transition periods provided?
- API surface stability: Does the public API churn frequently (functions added/removed/renamed), or has it stabilized?
- Changelog discipline: Is there a comprehensive, well-maintained changelog categorizing changes by type and impact?

**Rating scale:**
- Poor: No semver, frequent unannounced breaking changes, poor or absent changelog
- Weak: Inconsistent semver adherence, frequent major version bumps, unclear migration paths
- Moderate: Generally follows semver with occasional lapses, reasonable breaking change frequency, basic changelog
- Strong: Strict semver adherence, infrequent breaking changes with excellent migration guides, detailed changelog
- Excellent: Exemplary version discipline with multi-version deprecation support, comprehensive changelog, and stable API over years

---

## Task 3: Evaluate Bug Density and Maintainer Responsiveness

**Dimension:** Bug Density and Responsiveness - The Health of the Feedback Loop

**Purpose:** Assess how the project handles bugs—triage speed, resolution time, backlog health, and communication quality.

**What to evaluate:**
- Issue triage speed: How quickly are new issues acknowledged, labeled, and categorized?
- Critical bug resolution time: When production-impacting bugs are reported, how quickly are fixes or workarounds provided?
- Issue backlog trajectory: Is the open issue count stable, growing slowly, or exploding?
- Issue quality and process: Are there issue templates, reproduction requirements, and clear contribution processes?
- Maintainer communication: Do maintainers provide status updates, workarounds, and timelines for complex bugs?
- Security vulnerability response: Are CVEs addressed swiftly and seriously?
- Open/closed issue ratio: Is the project keeping up with bug reports, or falling behind?

**Rating scale:**
- Poor: Issues ignored for weeks/months, growing backlog, no maintainer engagement, slow security response
- Weak: Slow triage (days to weeks), growing backlog, inconsistent communication
- Moderate: Issues triaged within days, stable backlog, some communication, acceptable bug fix cadence
- Strong: Issues triaged within 24-48 hours, shrinking or stable backlog, good communication, rapid critical bug fixes
- Excellent: Issues triaged within hours, transparent communication, proactive bug hunting, exemplary security response

---

## Task 4: Evaluate Test Coverage and CI/CD Infrastructure

**Dimension:** Test Coverage - The Safety Net's Integrity

**Purpose:** Assess the comprehensiveness, quality, and rigor of the library's test suite and continuous integration infrastructure.

**What to evaluate:**
- Coverage breadth and depth: Are tests spread across the entire API surface? Are edge cases, error paths, and boundary conditions tested?
- Test type diversity: Does the suite include unit, integration, property-based, and performance regression tests?
- CI/CD health: Is continuous integration consistently green? Is it frequently broken or flaky?
- CI comprehensiveness: Does CI test across multiple platforms, language versions, and dependency configurations?
- Test quality signals: Is there evidence of mutation testing or other measures proving tests catch real bugs?
- Testing culture: Do contribution guidelines emphasize testing? Are PRs rejected without tests?

**Rating scale:**
- Poor: Minimal or absent tests, no CI, or perpetually broken CI
- Weak: Basic tests covering happy paths only, flaky CI, single platform testing
- Moderate: Good coverage with some edge case testing, stable CI, multi-platform testing
- Strong: Comprehensive test suite with edge cases, multiple test types, robust multi-environment CI
- Excellent: Exemplary test culture with mutation testing, property-based tests, performance regression testing, and bulletproof CI

---

## Task 5: Evaluate Edge Case Handling and Defensive Programming

**Dimension:** Edge Case Handling - The Measure of Defensive Programming

**Purpose:** Assess whether the library handles unusual inputs, extreme conditions, concurrency, and boundary cases gracefully.

**What to evaluate:**
- Null/undefined handling: Does the library crash on null inputs, or handle them gracefully with clear errors?
- Concurrency safety: Is the library thread-safe where claimed? Are there race conditions under concurrent access?
- Large dataset behavior: Does performance degrade gracefully, or does the library crash at scale?
- Character encoding robustness: Does it correctly handle Unicode, combining characters, RTL text, emoji, etc.?
- Boundary value handling: Empty arrays, single elements, maximum integers, extreme values?
- Resource cleanup: Are file handles, connections, and resources properly cleaned up, even in error paths?
- Timeout and retry behavior: For network-facing libraries, are there sensible defaults and transient failure handling?
- Error message quality: Are error messages diagnostic and actionable, or cryptic?

**Rating scale:**
- Poor: Crashes on edge cases, no concurrency safety, poor error messages, resource leaks
- Weak: Handles some edge cases but many gaps, unclear concurrency guarantees, mediocre errors
- Moderate: Handles common edge cases, documented concurrency behavior, reasonable error messages
- Strong: Robust edge case handling across most dimensions, strong concurrency safety, excellent errors
- Excellent: Defensive programming throughout, exemplary handling of all edge case categories, bulletproof resource management

---

## Task 6: Evaluate Production Adoption by Demanding Organizations

**Dimension:** Production Adoption - The Wisdom of the Crowd (Filtered)

**Purpose:** Assess whether the library is used by significant, demanding projects in production environments, indicating collective vetting.

**What to evaluate:**
- Quality of adopters: Is the library used by large, serious organizations with demanding requirements?
- Domain relevance: Is adoption happening in domains similar to the user's context?
- Depth of integration: Is the library in critical paths, or used peripherally?
- Duration of adoption: Have organizations been using the library for years, or just recently?
- Public endorsement strength: Are there blog posts, conference talks, case studies, or active contributions from adopters?
- Transitive endorsement: Do other widely-used libraries depend on this one?
- Production scale evidence: Are there testimonials about handling significant load, data volume, or criticality?

**Rating scale:**
- Minimal: No visible production adoption or only hobby projects
- Limited: Some production use but primarily in non-critical contexts or by small organizations
- Moderate: Documented production use by several organizations in relevant domains
- Strong: Adopted by multiple demanding organizations with public endorsements and long-term use
- Exceptional: Widely adopted by top-tier organizations in mission-critical systems with strong public endorsements

---

## Task 7: Evaluate Regression Discipline and Learning Culture

**Dimension:** Regression Discipline - The Learning Organization

**Purpose:** Assess whether the project treats bugs as learning opportunities by adding regression tests and documenting root causes.

**What to evaluate:**
- Regression test addition: When bugs are fixed, are tests added that would have caught them?
- Root cause documentation: Do bug fix commits explain *why* the bug occurred, not just *what* changed?
- Pattern recognition: When similar bugs recur, does the project identify and address systemic causes?
- Test suite growth: Does the test suite grow meaningfully over time, capturing learned lessons?
- Release regression prevention: Are there processes to prevent previously fixed bugs from reappearing?
- Learning artifacts: Are there post-mortems, documented lessons, or architecture decision records?

**Rating scale:**
- Poor: Bugs fixed without regression tests, no root cause analysis, same bugs recur
- Weak: Occasional regression tests, minimal documentation, weak learning feedback loop
- Moderate: Most bug fixes include regression tests, some root cause documentation
- Strong: Consistent regression test addition, good root cause documentation, growing test suite
- Excellent: Exemplary learning culture with comprehensive regression testing, root cause analysis, pattern recognition, and monotonically increasing robustness

---

## Task 8: Holistic Production Readiness Assessment

**Dimension:** Integrated Assessment - Synthesizing All Dimensions

**Purpose:** Provide an overall judgment of production readiness that considers fatal flaws, compensating strengths, trajectory, and contextual fit.

**What to evaluate:**
- Fatal flaw detection: Does any single dimension represent a disqualifying weakness for the given context?
- Compensating strength analysis: Can exceptional performance in one area compensate for weakness in another?
- Reliability trajectory: Is the library becoming more reliable over time (improving tests, stabilizing API, reducing bugs) or less reliable (growing backlog, slowing releases, losing maintainers)?
- Context alignment: Given the user's stated context (medical device, startup MVP, trading system, etc.), how well does this library's reliability profile match the requirements?
- Risk profile: What is the worst-case failure scenario, and how likely is it?
- Dimension synergies: Do strengths compound (track record + regression discipline) or do weaknesses amplify (poor stability + poor testing)?

**Rating scale:**
- Not Production Ready: Fatal flaws or negative trajectory make this unsuitable for the stated context
- Risky: Significant weaknesses with unclear trajectory; use only with heavy mitigation
- Adequate: Acceptable for the context but with notable trade-offs and monitoring needs
- Production Ready: Solid across most dimensions with acceptable risk profile for the context
- Exceptionally Reliable: Outstanding across all dimensions with compounding strengths and perfect context fit

---

## Implementation Notes

Each task will be implemented as a `vector.completion` task that:
1. Receives the library item (text, image, video, or composite) and the user's context
2. Evaluates the specific dimension according to the criteria above
3. Selects one of the rating scale options (poor/weak/moderate/strong/excellent or similar)
4. Returns a normalized score that contributes to the final probability distribution

The eight tasks together provide comprehensive coverage of all reliability maturity dimensions identified in the essay, enabling informed comparative ranking of candidate libraries for production use.

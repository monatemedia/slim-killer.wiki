# Build philosophy

Slim Killer follows twelve rules in two parts. They come from two PHP courses by Monate
Media. The short form is in
[`BUILD_PHILOSOPHY.md`](https://github.com/monatemedia/slim-killer/blob/main/BUILD_PHILOSOPHY.md),
which is the version that counts. Each page below explains one rule in depth: why it
exists, where it shows in the code today, and when not to apply it.

## Part one: wiring

How components are connected. From *PHP 8.5 OOP Mastery*
([course page](https://oop.monatemedia.com/)). These rules always apply.

1. [[Config and the container belong at the entry point|Rule-1-Config-at-the-entry-point]]
2. [[Test behaviours, not layouts|Rule-2-Test-behaviours-not-layouts]]
3. [[The type system is a security layer|Rule-3-Types-as-a-security-layer]]
4. [[Favour composition over inheritance|Rule-4-Composition-over-inheritance]]
5. [[Objects either hold state or perform work, rarely both|Rule-5-State-or-work-rarely-both]]
6. [[Read the failing test before reading the code|Rule-6-Read-the-failing-test-first]]

## Part two: modelling

What the components should be, and when that effort is worth it. From *Advanced Domain
Architecture & Tactical DDD* ([course page](https://ddd.monatemedia.com/)). Rule 7 decides
whether the rest apply.

7. [[Ceremony must be paid for|Rule-7-Ceremony-must-be-paid-for]]
8. [[The dependency rule points inward|Rule-8-The-dependency-rule-points-inward]]
9. [[Make illegal states unrepresentable|Rule-9-Illegal-states-unrepresentable]]
10. [[The aggregate is a consistency boundary|Rule-10-Small-aggregates]]
11. [[Speak the client's words, exactly|Rule-11-Speak-the-clients-words]]
12. [[A failure the business can predict is not exceptional|Rule-12-Predictable-failures-are-typed]]

Rule 11 has two companion pages: the [[Glossary]] and [[Writing for clients]].

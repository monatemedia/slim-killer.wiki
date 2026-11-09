# Rule 6: Read the failing test before reading the code

*Part one: wiring.* When a test fails, read what it expected before you open the code.

The short form of every rule is in [`BUILD_PHILOSOPHY.md`](https://github.com/monatemedia/slim-killer/blob/main/BUILD_PHILOSOPHY.md), which is the version that
counts. This page is the long form: why, where it shows today, and when not to use it.

## Why

The failing test is the most precise description of the problem you will get. Reading the
code first invites guessing; reading the test first tells you exactly what was promised
and broken.

## Where it shows in Slim Killer

- The branch scripts run the [[quality gates|Glossary#quality-gates]] (Pint, PHPStan,
  Pest) before anything is merged. A failure stops the merge and prints the expectation.
- Because of [[Rule 2|Rule-2-Test-behaviours-not-layouts]], a failing test name is
  already a sentence: "it refuses the setup page without a valid link".

## When not to apply it

When a test itself is wrong (the requirement changed), fix the test first, in its own
commit, and say why.

## Words

Quality gates. See [[Glossary]].

## Learn more

*PHP 8.5 OOP Mastery*, Rule 6 in its [course philosophy](https://github.com/monatemedia/php8.5-oop-mastery-course/blob/main/COURSE_PHILOSOPHY.md), taught in [module 5, testing and TDD](https://github.com/monatemedia/php8.5-oop-mastery-course/tree/main/module-5-testing-and-tdd). [Course page](https://oop.monatemedia.com/).

---

[[Build philosophy]]

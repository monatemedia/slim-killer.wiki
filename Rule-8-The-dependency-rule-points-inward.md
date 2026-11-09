# Rule 8: The dependency rule points inward

*Part two: modelling.* Business rules do not depend on the outside world: not the database, not HTTP, not the clock.

The short form of every rule is in [`BUILD_PHILOSOPHY.md`](https://github.com/monatemedia/slim-killer/blob/main/BUILD_PHILOSOPHY.md), which is the version that
counts. This page is the long form: why, where it shows today, and when not to use it.

## Why

Rules that read the clock or the database directly cannot be tested without controlling
the clock or the database. Passing the outside world in (the current time, the data)
keeps the rules testable and portable.

## Where it shows in Slim Killer

- The clock is always passed in: [`src/Support/Clock.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Support/Clock.php). Welcome links, setup
  links, sessions, throttling and two-factor codes all ask the injected clock, so tests
  move time with [`tests/Fakes/SteppingClock.php`](https://github.com/monatemedia/slim-killer/blob/main/tests/Fakes/SteppingClock.php) instead of waiting.
- The test anyone can run: read the `use` statements at the top of a domain file. If it
  imports anything infrastructural, the rule is broken.

## When not to apply it

Where [[Rule 7|Rule-7-Ceremony-must-be-paid-for]] says "do not model", there is no domain
layer to protect. Passing the clock in is still worth it everywhere: it costs one
constructor parameter.

## Words

Domain, infrastructure, clock. See [[Glossary]].

## Learn more

*Advanced Domain Architecture & Tactical DDD*, Rule 1 in its [course philosophy](https://github.com/monatemedia/php8.5-domain-architecture/blob/main/COURSE_PHILOSOPHY.md), taught in [module 3, persistence without leakage, and proved by the capstone's import scan in module 6](https://github.com/monatemedia/php8.5-domain-architecture/tree/main/module-3-persistence-without-leakage). [Course page](https://ddd.monatemedia.com/).

---

[[Build philosophy]]

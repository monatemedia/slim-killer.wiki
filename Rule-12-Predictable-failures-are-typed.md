# Rule 12: A failure the business can predict is not exceptional

*Part two: modelling.* Expected rule-breaking gets its own named exception and a clear message. Real breakdowns are handled differently.

The short form of every rule is in [`BUILD_PHILOSOPHY.md`](https://github.com/monatemedia/slim-killer/blob/main/BUILD_PHILOSOPHY.md), which is the version that
counts. This page is the long form: why, where it shows today, and when not to use it.

## Why

"This email address already has an account" and "the database is gone" are different
kinds of problem. Handling both with `catch (\Exception)` turns every problem into
"something went wrong", and the person cannot do anything about it.

## Where it shows in Slim Killer

- Named failures: [`src/Auth/UserAlreadyExists.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/UserAlreadyExists.php),
  [`src/Auth/InvalidEmailAddress.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/InvalidEmailAddress.php), [`src/Setup/SetupLinkNotSaved.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Setup/SetupLinkNotSaved.php). Each
  carries its data, and the message the person reads is written where it is shown.
- Expected outcomes are not exceptions at all: a wrong password or an expired welcome link
  is a normal answer with its own page.

## When not to apply it

Inside a [[spike|Glossary#spike]], a plain exception is fine. The rule is for core.

## Words

Domain exception, boundary. See [[Glossary]].

## Learn more

*Advanced Domain Architecture & Tactical DDD*, Rule 5 in its [course philosophy](https://github.com/monatemedia/php8.5-domain-architecture/blob/main/COURSE_PHILOSOPHY.md), taught in [module 4, domain exception trees](https://github.com/monatemedia/php8.5-domain-architecture/tree/main/module-4-domain-exception-trees). [Course page](https://ddd.monatemedia.com/).

---

[[Build philosophy]]

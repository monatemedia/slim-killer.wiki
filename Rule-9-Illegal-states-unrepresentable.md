# Rule 9: Make illegal states unrepresentable

*Part two: modelling.* An object cannot be made in an invalid state. Changes happen through named operations that may refuse.

The short form of every rule is in [`BUILD_PHILOSOPHY.md`](https://github.com/monatemedia/slim-killer/blob/main/BUILD_PHILOSOPHY.md), which is the version that
counts. This page is the long form: why, where it shows today, and when not to use it.

## Why

Validation after the fact is a request; validation in the constructor is a guarantee. If
an invalid object cannot exist, no code anywhere needs to check for one.

## Where it shows in Slim Killer

- [`src/Auth/EmailAddress.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/EmailAddress.php): `EmailAddress::from('not an email')` throws. There is
  no invalid email address object.
- [`src/Auth/Role.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/Role.php): a role is one of two values, never a string.
- [`src/Auth/PasswordPolicy.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/PasswordPolicy.php): the one rule (length, and typed the same twice) is
  checked in one place.

## When not to apply it

Plain records with no rules (a content entry's fields) do not need this. The schema
already says what is valid; see [[Rule 7|Rule-7-Ceremony-must-be-paid-for]].

## Words

Value object, invariant. See [[Glossary]].

## Learn more

*Advanced Domain Architecture & Tactical DDD*, Rule 2 in its [course philosophy](https://github.com/monatemedia/php8.5-domain-architecture/blob/main/COURSE_PHILOSOPHY.md), taught in [module 1, domain modelling](https://github.com/monatemedia/php8.5-domain-architecture/tree/main/module-1-domain-modelling). [Course page](https://ddd.monatemedia.com/).

---

[[Build philosophy]]

# Rule 3: The type system is a security layer

*Part one: wiring.* Types stop the wrong kind of value at the door, before it becomes a bug or a security hole.

The short form of every rule is in [`BUILD_PHILOSOPHY.md`](https://github.com/monatemedia/slim-killer/blob/main/BUILD_PHILOSOPHY.md), which is the version that
counts. This page is the long form: why, where it shows today, and when not to use it.

## Why

Slim Killer takes untrusted input from forms, uploads and webhooks. Every value that is
checked once, at the edge, and then carried as a precise type cannot be wrong later. A
`string $role` accepts "admn"; a `Role $role` accepts only the roles that exist.

## Where it shows in Slim Killer

- `declare(strict_types=1);` in every PHP file, and PHPStan at level 8 in the
  [[quality gates|Glossary#quality-gates]].
- Enums for anything with a fixed set of values: [`src/Auth/Role.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/Role.php) (site owner,
  administrator), [`src/Doctor/Status.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Doctor/Status.php) (PASS, WARN, FAIL, INFO).
- [`src/Auth/EmailAddress.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/EmailAddress.php): an email address is checked and normalised once,
  when it is made, so the rest of the code never sees an invalid one.

## When not to apply it

Inside one small private function, a plain `string` or `array` is fine. The rule is about
values that cross a boundary: from a form, from the database, from another class.

## Words

Value object, boundary. See [[Glossary]].

## Learn more

*PHP 8.5 OOP Mastery*, Rule 3 in its [course philosophy](https://github.com/monatemedia/php8.5-oop-mastery-course/blob/main/COURSE_PHILOSOPHY.md), taught in [module 2, advanced types](https://github.com/monatemedia/php8.5-oop-mastery-course/tree/main/module-2-advanced-types). [Course page](https://oop.monatemedia.com/).

---

[[Build philosophy]]

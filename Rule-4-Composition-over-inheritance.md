# Rule 4: Favour composition over inheritance

*Part one: wiring.* Build behaviour by combining small objects, not by extending classes.

The short form of every rule is in [`BUILD_PHILOSOPHY.md`](https://github.com/monatemedia/slim-killer/blob/main/BUILD_PHILOSOPHY.md), which is the version that
counts. This page is the long form: why, where it shows today, and when not to use it.

## Why

Inheritance ties a child to every detail of its parent, including details nobody meant to
share. Composition ties an object only to the interface it uses. For Slim Killer this is
also the upgrade promise: a client site changes behaviour by binding its own
implementation, never by extending a core class that may change in the next release.

## Where it shows in Slim Killer

- The host checker is a list of small checks ([`src/Doctor/PhpCheck.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Doctor/PhpCheck.php) and
  [`src/Doctor/HostCheck.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Doctor/HostCheck.php)), combined by [`src/Doctor/Doctor.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Doctor/Doctor.php). Nothing
  extends anything.
- `hammer` is a list of commands ([`src/Console/Command.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Console/Command.php)), combined by
  [`src/Console/Application.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Console/Application.php).
- Signing in is several small pieces ([`src/Auth/PasswordHasher.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/PasswordHasher.php),
  [`src/Auth/Totp.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/Totp.php), [`src/Auth/SignInThrottle.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/SignInThrottle.php)) used together by one
  action.

## When not to apply it

Extending a framework's base class is sometimes required (an exception extends
`RuntimeException`). That is an "is-a" relationship, and it is fine.

## Words

Interface, binding. See [[Glossary]].

## Learn more

*PHP 8.5 OOP Mastery*, Rule 4 in its [course philosophy](https://github.com/monatemedia/php8.5-oop-mastery-course/blob/main/COURSE_PHILOSOPHY.md), taught in [lesson 1.4, composition over inheritance](https://github.com/monatemedia/php8.5-oop-mastery-course/tree/main/module-1-oop-building-blocks/lesson-1.4-composition-over-inheritance). [Course page](https://oop.monatemedia.com/).

---

[[Build philosophy]]

# Rule 5: Objects either hold state or perform work, rarely both

*Part one: wiring.* An object either holds data and protects it, or does a job and remembers nothing. Not both.

The short form of every rule is in [`BUILD_PHILOSOPHY.md`](https://github.com/monatemedia/slim-killer/blob/main/BUILD_PHILOSOPHY.md), which is the version that
counts. This page is the long form: why, where it shows today, and when not to use it.

## Why

An object that holds data and also does work is hard to test (you must set up its data to
test its work) and hard to trust (its work can change its data in the middle of a
request). Keeping the two apart makes each one simple.

## Where it shows in Slim Killer

- Data: [`src/Auth/User.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/User.php) and [`src/Doctor/CheckResult.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Doctor/CheckResult.php) are read-only
  values.
- Work: [`src/Auth/UserRepository.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/UserRepository.php) reads and writes users;
  [`src/Doctor/Doctor.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Doctor/Doctor.php) runs checks. Neither keeps anything between calls.
- The one deliberate exception: [`src/Http/Session/Session.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Http/Session/Session.php) holds one visitor's
  session data and tracks its own changes, because that is what a session is.

## When not to apply it

Some objects really are both, like a session or a stream. Keep them few and say so in the
class comment.

## Words

Value object, service. See [[Glossary]].

## Learn more

*PHP 8.5 OOP Mastery*, Rule 5 in its [course philosophy](https://github.com/monatemedia/php8.5-oop-mastery-course/blob/main/COURSE_PHILOSOPHY.md), taught in [module 6, object lifecycle and state](https://github.com/monatemedia/php8.5-oop-mastery-course/tree/main/module-6-object-lifecycle-and-state). [Course page](https://oop.monatemedia.com/).

---

[[Build philosophy]]

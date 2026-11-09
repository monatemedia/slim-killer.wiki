# Rule 2: Test behaviours, not layouts

*Part one: wiring.* Tests say what the system does, in sentences a person could check. They do not test how the code is arranged.

The short form of every rule is in [`BUILD_PHILOSOPHY.md`](https://github.com/monatemedia/slim-killer/blob/main/BUILD_PHILOSOPHY.md), which is the version that
counts. This page is the long form: why, where it shows today, and when not to use it.

## Why

A test that checks structure (a private method was called, a class has a property) breaks
every time the code is tidied, while the behaviour stays correct. People then stop
trusting the tests. A test that checks behaviour only fails when the behaviour is wrong,
so a red test always means something.

## Where it shows in Slim Killer

- [`tests/Unit/Http/SignInTest.php`](https://github.com/monatemedia/slim-killer/blob/main/tests/Unit/Http/SignInTest.php) drives the control panel like a browser
  ([`tests/Fakes/Browser.php`](https://github.com/monatemedia/slim-killer/blob/main/tests/Fakes/Browser.php)): welcome link, password, two-factor, dashboard, sign
  out, sign in again. It checks what a person would see, not which classes ran.
- Test names read as sentences: "it refuses a code that was already used", "it stops
  guessing: after five wrong passwords even the right one waits".
- Fakes replace the outside world: [`tests/Fakes/FakeHttpClient.php`](https://github.com/monatemedia/slim-killer/blob/main/tests/Fakes/FakeHttpClient.php) instead of
  GitHub, [`tests/Fakes/SteppingClock.php`](https://github.com/monatemedia/slim-killer/blob/main/tests/Fakes/SteppingClock.php) instead of the real time.

## When not to apply it

Some things only have a shape, not a behaviour: a template's HTML, a generated file. Test
the one part that matters (the field is there, no inline styles) rather than the whole
page.

## Words

Behaviour, fake, quality gates. See [[Glossary]].

## Learn more

*PHP 8.5 OOP Mastery*, Rule 2 in its [course philosophy](https://github.com/monatemedia/php8.5-oop-mastery-course/blob/main/COURSE_PHILOSOPHY.md), taught in [module 5, testing and TDD](https://github.com/monatemedia/php8.5-oop-mastery-course/tree/main/module-5-testing-and-tdd). [Course page](https://oop.monatemedia.com/).

---

[[Build philosophy]]

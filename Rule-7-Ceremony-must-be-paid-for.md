# Rule 7: Ceremony must be paid for

*Part two: modelling.* Domain modelling costs every reader something. Use it only where the business rules are hard enough to pay for it.

The short form of every rule is in [`BUILD_PHILOSOPHY.md`](https://github.com/monatemedia/slim-killer/blob/main/BUILD_PHILOSOPHY.md), which is the version that
counts. This page is the long form: why, where it shows today, and when not to use it.

## Why

Value objects, aggregates and exception trees make code safer where the rules are
complicated, and slower to read everywhere. The domain course puts this rule first on
purpose: most of a content system is forms over files, and modelling it heavily only
adds indirection.

## Where it shows in Slim Killer

| Area | Model it? |
|---|---|
| Content editing (forms over Markdown files) | **No.** Schema in, file out. |
| Users and sign-in | **Lightly.** [`src/Auth/Role.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/Role.php) and [`src/Auth/EmailAddress.php`](https://github.com/monatemedia/slim-killer/blob/main/src/Auth/EmailAddress.php), no aggregates. |
| The publish pipeline (releases, switching, rollback) | **Yes**, when it is built: a release must not go live before it is checked. |
| Catalogue mode (products and enquiries) | **No.** A product is content: a page with photos. Card payments go to Shopify. |

The full table is in [`BUILD_PHILOSOPHY.md`](https://github.com/monatemedia/slim-killer/blob/main/BUILD_PHILOSOPHY.md).

## When not to apply it

This rule is the gate for Rules 8 to 12. Where it says "no", the other modelling rules do
not apply, and plain code is the right answer.

## Words

Ceremony, domain, invariant. See [[Glossary]].

## Learn more

*Advanced Domain Architecture & Tactical DDD*, Rule 6 in its [course philosophy](https://github.com/monatemedia/php8.5-domain-architecture/blob/main/COURSE_PHILOSOPHY.md), taught in [module 0, when and when not](https://github.com/monatemedia/php8.5-domain-architecture/tree/main/module-0-when-and-when-not). [Course page](https://ddd.monatemedia.com/). Slim Killer puts it first, as the gate.

---

[[Build philosophy]]

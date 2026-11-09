# Rule 11: Speak the client's words, exactly

*Part two: modelling.* One name for each idea, used the same way in conversation, code, documents and the control panel.

The short form of every rule is in [`BUILD_PHILOSOPHY.md`](https://github.com/monatemedia/slim-killer/blob/main/BUILD_PHILOSOPHY.md), which is the version that
counts. This page is the long form: why, where it shows today, and when not to use it.

## Why

When developers and clients use different words for the same thing, things get lost in
translation, and two developers can know the same idea by different names. Using the
client's words in code lets the client read it back and say where it is wrong. The domain
course calls this the *ubiquitous language*.

## Where it shows in Slim Killer

- The [[Glossary]] is this rule written down. Every term Slim Killer uses is there, with
  the client's word where it differs and the words we avoid. A new term goes into the
  glossary before it is used.
- [[Writing for clients]] applies the same idea to everything a client reads: short
  sentences, one instruction at a time, one word for one meaning, based on the ASD-STE100
  Simplified Technical English rules.
- Clients see **Save**, **Publish** and **Live**, never "commit", "build" or "deploy".

Two gaps were found and closed when the glossary was first written: welcome links were
called `Invites` in code (now `WelcomeLinks`), and signing in lived at `/cp/login` (now
`/cp/sign-in`, with `SignInAction`, `SignInThrottle` and `/cp/sign-out`). The database
tables were renamed with them, by a new migration.

## When not to apply it

Developer-only words (container, binding, webhook) do not need a client word. They still
get one meaning, in the [[Glossary]].

## Words

Every word in the [[Glossary]].

## Learn more

*Advanced Domain Architecture & Tactical DDD*, Rule 4 in its [course philosophy](https://github.com/monatemedia/php8.5-domain-architecture/blob/main/COURSE_PHILOSOPHY.md), taught in [lesson 0.2, ubiquitous language and bounded contexts](https://github.com/monatemedia/php8.5-domain-architecture/tree/main/module-0-when-and-when-not/lesson-0.2-ubiquitous-language). [Course page](https://ddd.monatemedia.com/).

---

[[Build philosophy]]

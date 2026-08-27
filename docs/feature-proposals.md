# Feature Proposal Procedure

Documentation is a first-class deliverable. Every feature ships with its
documentation, and the documentation is written *before* the code whenever
the requirements are clear enough.

This document defines how a feature moves from idea to delivered:

## 1. Open an issue to discuss the feature

Every feature starts as a GitHub issue. The issue must describe:

- the problem or need the feature addresses;
- any known constraints (platform, performance, security);
- acceptance criteria the maintainers agree on before work begins.

The issue is the single source of truth for *why* the feature exists.

## 2. Write the documentation page and mark it Pending

Before (or alongside) implementation, add a wiki page documenting the
feature, marked with a **Pending** status. The page records:

- the feature's purpose and behaviour;
- the design decisions made in the issue discussion;
- links back to the issue number.

Documentation is a high priority: a feature is not "in progress" until its
documentation exists in some form.

## 3. Write tests; revise the documentation as requirements evolve

Tests are written against the documented behaviour. As requirements evolve:

- update the tests;
- update the wiki page **in the same change**;
- keep the issue thread updated with any deviations from the original plan.

A change that moves the documented behaviour without updating the
documentation is incomplete.

## 4. Implement; revise the documentation as necessary

Implementation follows the tests. Any refinement discovered during
implementation (edge cases, performance constraints, changed behaviour) is
reflected in:

- the wiki page (remove **Pending**, mark the feature **Implemented** once
  the behaviour matches the docs);
- the tests;
- the issue thread.

## 5. Comment thoroughly, referencing the issue and wiki

Every implementation file and test file carries comments that reference the
issue and the wiki page:

```ruby
# Implements feature proposal #<issue> — see
# https://github.com/sam/harbor/wiki/<Feature-Page>
```

Comments explain *why* the code exists, not just what it does. If a comment
and the wiki disagree, one of them is wrong — fix the documentation first,
then the code.

## Definition of Done

A feature is delivered when:

- the issue is closed with the delivered behaviour matching what it promised;
- the wiki page exists, is accurate, and is no longer **Pending**;
- tests cover the documented behaviour;
- code and tests reference the issue and wiki page.

Documentation is not the finishing touch — it is part of every step.
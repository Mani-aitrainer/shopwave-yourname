<!--
SYNC IMPACT REPORT (temporary: remove before committing)
Version change: none (unfilled template) → 1.0.0
Modified principles: none (first adoption)
Added sections: Principles I-VI, Technology & Deployment Constraints, Development Workflow,
  Governance
Removed sections: none
Not in CLAUDE.md, added from the ratification request:
  - III: writing tests first (CLAUDE.md only gives the test command)
  - Governance: tech-lead-approved PR and semantic versioning
Not in CLAUDE.md or the request, added because the Spec Kit workflow requires it:
  - Governance: PR reviews check compliance
Follow-up TODOs: none
-->

# ShopWave Constitution

## Core Principles

### I. One Plain Page

- ShopWave MUST remain a single page built with plain HTML and jQuery 3.7.
- Frameworks, bundlers and build steps MUST NOT be added.
- `index.html` MUST contain markup only, with no inline JS.

### II. Business Rules in Pure Modules

- Business rules MUST live in pure UMD modules with no DOM access, as in `js/cart.js`.
- `js/app.js` MUST only wire the DOM to those modules.

**Rationale**: Pure UMD modules run in both Node and the browser, so rules can be tested without a
page.

### III. Test-First Business Rules

- Tests for a new or changed business rule MUST be written before its implementation.
- Every `tests/*.test.js` file MUST pass when run with `node`.

### IV. Whole-Rupee Money

- Money MUST be stored and calculated as whole rupees (integers).
- Money MUST be formatted only in the UI, with `rupees()`.

### V. Safe DOM, Trusted Prices

- DOM MUST be built with `$("<tag>").text(value)`. `.html()` MUST NOT be used with user input.
- Prices MUST be read from the `PRODUCTS` catalogue, never from DOM attributes.

**Rationale**: User input rendered as HTML can run as script, and anyone can edit DOM attributes in
the browser.

### VI. One Event per Action, No PII

- Every new user action MUST log exactly one `snake_case` event through
  `ShopLogger.info|warn|error`.
- The event MUST be added to `docs/event-schema.md` in the same change.
- PII (email, phone, address or name) MUST NOT be logged. PIN code is allowed because delivery
  analytics needs it.

## Technology & Deployment Constraints

- The site runs from S3 and logs to AWS CloudWatch. CloudWatch logging needs HTTPS, so deploy with
  `infra/deploy-cloudfront.sh`.
- `js/config.js` is written by `infra/setup-aws.sh`.
- `js/cloudwatch-logger.js` handles Cognito and SigV4, and MUST be edited with care.

## Development Workflow

- Run locally with `python -m http.server 8080`, then open http://localhost:8080.
- Run the cart tests with `node tests/cart.test.js`, or open `tests/index.html`.

## Governance

- **Amendments**: Changes to this constitution MUST be made through a pull request approved by the
  tech lead.
- **Versioning**: This document follows semantic versioning:
  - MAJOR: a principle is removed or redefined incompatibly.
  - MINOR: a principle or section is added or materially expanded.
  - PATCH: wording is clarified without changing meaning.
- **Compliance**: Pull request reviews MUST check changes against these principles.
- **Guidance**: `CLAUDE.md` holds day-to-day development guidance.

**Version**: 1.0.0 | **Ratified**: 2026-12-26 | **Last Amended**: 2026-12-26

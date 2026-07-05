# Changelog

All notable changes to the `product-instructions-document` plugin are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] - 2026-07-05

### Changed
- Clarified that refactors are a nuance, not a blanket skip — a refactor that establishes a new invariant is capturable.
- Redefined product-vs-technical classification to hinge on **who can act on the rule**, not on whether its effect is user-visible.
- Required the future-coupling gate question and its yes/no answer to be stated on the record before any PID file is written.
- Clarified that `build_readme.py` lives in the skill's own `scripts/` directory and should receive the project's `pid/` path explicitly.
- Added a filled template example, a navigational-anchors exception to the abstraction rule, and a self-containment test to the writing rules.

## [0.1.0] - 2026-05-09

### Added
- Initial release of the `product-instructions-document` skill and plugin.

# Changelog

## 2.0.0

- **[BREAKING]** Require [QsSwift](https://github.com/techouse/qs-swift) `2.0.0` (aligns `Request.parseQsQuery(options:)` with Node `qs` `6.17.2` decoding semantics, including `allowDots` `a.[b]` and non-ASCII dot handling, ISO-8859-1 numeric-entity `U+FFFD` replacement, and updated repeated/mixed-key merge and overflow behavior).
- Move CI `SwiftLint` to `ubuntu-latest` and expand the test matrix to Swift `6.3` / `6.4` (Linux) and Xcode `27.0` / Swift `6.4` (macOS).

## 1.0.0

- Initial Vapor request parsing helper: `Request.parseQsQuery(options:)`.

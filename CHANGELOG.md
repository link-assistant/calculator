# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- changelog-insert-here -->









































































## [0.24.1] - 2026-11-28

### Added
- Case study `docs/case-studies/issue-227` for parity with every calculator on natural-language math: requirement inventory, method, initial measurement on 3055 corpus rows, silent-wrong-answer families, error classes, solution options, component evaluation, the 18 sub-issue specifications (#229 to #246) with their blocker graph, and the progress re-check on the 13975-row corpus (#227).
- `experiments/issue-227/create-sub-issues.mjs`: idempotently files the sub-issues, attaches them to #227 and registers their blocked-by dependencies.

### Fixed
- Recognize the golden ratio and related named constants in arithmetic across the 23 scientific corpus languages. Preserve SI units for the speed of light and the Avogadro constant.

## [0.24.0] - 2026-10-12

### Added
- General dimensional unit algebra: values carry a dimension vector (length, mass, time, current, temperature, amount, luminosity, information, angle, currency) and an exact scale; `*`, `/`, powers and roots combine dimensions, addition and comparison require equal dimensions (`10m × 10m` = `100 m^2`, `(5 volts) / (2 ohms)` = `2.5 A`, `1 mph * 1 hour` = `1 mi`, `sqrt(2m)` is an error).
- A data-driven unit database in `data/units/` with SI base and derived units, all SI prefixes (including `µ`/`μ`/`u`), binary prefixes, Imperial/US, electrical, information, angle and temperature units, plus English and Russian aliases (`feet`, `metres`, `м`, `км`, `ч`).
- Unit expressions such as `m/s`, `m⋅s−1`, `m·s⁻¹`, `m s^-1`, `km per hour`, `kg·m²/s²` and `kg / (m^-2 s^2)`, as quantities and as conversion targets.
- Compound quantities `5 feet 10 inches`, `1 meter 20 cm` and `6'2"`.
- Affine temperatures: `20 celsius` is `293.15 K`, `25 °C in °F` is `77 °F`, and arithmetic on `°C`/`°F` is rejected as in Numbat.

### Changed
- `m` after a number is the metre and `min` the minute; `5m` reads as minutes only in an explicit time context (`5m in s`, `1h + 5m`, `now + 5m`).
- Products of compound units that were previously rejected (`5 kg * 9.8 m/s^2`) now evaluate, and `meters` is displayed as `m`.

## [0.23.6] - 2026-10-11

### Fixed
- CI no longer fails pushes to `main` because an upstream dependency released after the pull request merged; dependency freshness now blocks pull requests only and warns on push. Updated the stale dependencies and the audit findings.
- The Playwright end-to-end suite runs in CI again, with its eight broken tests fixed, and the web lint script runs `oxlint` instead of a missing ESLint setup.
- A failed job can no longer hide behind skipped dependants: every workflow ends with a pipeline-status gate that also fails on jobs killed by their timeout.
- Corpus refresh pull requests opened without `CORPUS_REFRESH_TOKEN`, and manual release pull requests, now get CI through a dispatched `checks` run instead of an approval-pending run that never started, and changes to `.github/actions/` trigger the jobs that use them.
- Workflows are hardened (read-only default permissions, pinned runners and third-party actions, no persisted checkout credentials, no template injection) and linted by actionlint and zizmor; a new security workflow runs cargo audit, npm audit, CodeQL and dependency review.
- `cargo package` no longer warns about experiment examples that are not part of the published crate.
- Markdown and HTML links are checked by lychee, with transient failures re-checked and Web Archive replacements suggested, and checkouts no longer print git's default-branch hint.
- Pull requests are also checked for committed credentials (secretlint) and re-tested on a fresh merge with the current `main`, so a semantic merge conflict fails the pull request instead of `main`.
- Releases prove the crates.io token can publish before pushing the version bump to `main`, so a revoked token can no longer leave `main` bumped on a version crates.io never received.
- Required documents and the sections other files link to (for example `CONTRIBUTING.md#competitor-coverage`) are checked on every pull request.
- Pull requests that change only Python or shell scripts or `web/package.json` now count as code changes, so they need a changelog fragment and run lint, build and the web tests; the CI Python scripts are linted with ruff.

## [0.23.5] - 2026-10-11

### Changed
- Refresh imported open-source calculator assertions and their upstream revision provenance.

## [0.23.4] - 2026-10-08

### Fixed
- Keep exact percentage values and percentage display; adding or subtracting a percentage adjusts the left amount and repeated adjustments compound.
- Support percentage questions, increases, discounts, ratios, fraction and multiplier conversions, and English, Russian, Chinese, and Japanese percentage phrases from the arithmetic vocabulary.
- Preserve percent-of calculations, modulo words, and comma grouping in mixed decimal/grouped percentage quantities; compare equivalent percent and decimal displays in competitor coverage.
- Support proportional percentage questions such as `20% is 500, what is 750` and `if 20 is 30%, what is 60%`.

## [0.23.3] - 2026-10-08

### Added
- Expand calculator documentation coverage with attributed, reproducible examples and source audits for 15 products.

### Fixed
- Clear date, exchange-rate and locale-dependent documentation answers and bound competitor probes in CI.

## [0.23.2] - 2026-10-08

### Fixed
- Resolve thousands grouping and decimal commas in the lexer before a successfully parsed expression can return a silently wrong result. Support mixed decimal/grouping conventions, Swiss apostrophes, and Indian grouping while retaining function argument commas and numeric-date parsing.
- Preserve measured values with absolute uncertainty (`12,3 ± 4,5`) and German million/billion abbreviations (`1,08 Mrd. km/h`).
- Compare compact competitor result displays such as `300k` numerically and retain the participant-count unit in the corpus expectation.
- Preserve space-grouped fractions and underscore/space grouping, parse radix literals numerically, and report scale overflow without panicking. Document the required fend `1,1` compatibility exception.
- Reject unsupported compound-unit powers, functions, and mixed-unit algebra instead of silently discarding their units.

## [0.23.1] - 2026-10-08

### Added
- Expand the scientific natural-language benchmark to 23 languages with at least 50 distinct expressions per language, all 12 required constructs, licensed Wikipedia and open-access paper samples, reproducible import scripts, and automated corpus validation (#232).

## [0.23.0] - 2026-10-08

### Added
- Reproducible open-source calculator corpus refresh with pinned upstream commit dates and licenses, new Insect, kalker, Hurmet and SpeedCrunch extractors, and math.js function/unit assertions.
- Weekly workflow that proposes upstream corpus updates through a pull request.

## [0.22.1] - 2026-10-08

### Added
- Gate CI on competitor expression coverage and upload the regenerated report, with a weekly coverage gap issue containing source and language summaries.

### Fixed
- Read coverage baselines before regenerating them, and detect worsening statuses and removed corpus expressions.

### Changed
- Refresh web dependencies and Rust lockfile entries to satisfy the existing dependency freshness CI gate.

## [0.22.0] - 2026-10-03

### Changed
- Updated `num-bigint` to 0.5 and `thiserror` to 2.0, and refreshed `Cargo.lock` (#223).
- `num-rational` no longer enables its `num-bigint` feature, which pinned `num-bigint` 0.4.

### Fixed
- Publishing to crates.io failed with `413 Payload Too Large` because a stray wasm-pack archive was packaged; the crate now ships an explicit `include` list (#223).
- `scripts/publish-crate.mjs` reported success when `cargo publish` failed, so 0.21.0 was never published (#223).

### Fixed
- `35usd- 200cny- 1hkd` failed with "Cannot convert HKD to USD: No exchange rate available" (#224). The latest rate of every `data/currency/*.lino` file is now bundled at build time, so HKD, AUD, CAD, SEK, KRW and the other ECB currencies convert without a live rate fetch; live rates still take precedence.
- Uppercase `SEK` is now the Swedish krona instead of German `sek` (seconds); lowercase `sek` stays seconds unless a currency conversion target is given.
- The CLI no longer loops forever at end of input, and accepts an expression as command-line arguments (`link-calculator "1 HKD in USD"`).

### Fixed
- `n!` / `factorial(n)` is computed exactly with big integers (`30!` used to return `0`, `25!` was rounded) (#222).
- Function results outside the decimal range (e.g. `exp(70)`) now report an overflow error instead of silently returning `0`.
- Unary minus binds looser than `^`: `-2^2` is `-4` (was `4`), matching standard notation; `2^-1` and `(-2)^2` are unchanged.

### Added
- `evaluate_function_values` evaluates a function on `Value` arguments, using exact arithmetic where available.

### Added

- Spelled numbers and operator words as a data-driven front end (issue #222):
  `data/words/arithmetic-words.lino` lists number words, scale words and
  operator phrases for English, Russian, Hindi, Chinese and Spanish, so
  `two plus two`, `шесть умножить на семь`, `दस बटा दो`, `二十三加五` and
  `10 dividido por 2` evaluate directly. Compound numbers (`one hundred
  twenty-three`, `сто двадцать три`, `三百二十`) are composed exactly.
  Adding a language only needs new lines in the data file.
- `≠`, `≤` and `≥` work as comparison operators.

### Changed

- The English operator words (`plus`, `times`, `multiplied by`, …) moved
  from the lexer into the same data file. All-uppercase currency codes such as
  `ONE` or `DOS` keep their currency meaning.

### Added

- CI job `Dependency Freshness` (`scripts/check-dependency-freshness.mjs`)
  fails when a direct Rust or web dependency is behind its latest release or
  `cargo update` has pending lockfile updates, unless the blocker is documented
  with an issue URL (a `Cargo.toml` comment, or `dependencyBlockers` in
  `package.json`) (issue #223).
- The Build job fails when the packaged `.crate` would exceed the 10 MiB
  crates.io upload limit, which had blocked the v0.20.4..v0.21.0 releases.

### Fixed

- Exact values smaller than the 28-digit decimal range (for example `10^-40` or `2^-100`) are shown in scientific notation instead of `0`.

### Changed

- Web app dependencies updated to their latest releases (React 19, Vite 8, Vitest 5, TypeScript 7, i18next 26, KaTeX 0.19, links-notation 0.22, lino-objects-codec 0.8, jsdom 30, …); `vite-plugin-top-level-await` and `@types/katex` are no longer needed (#223).
- CI runs on Node.js 24, since several updated web packages require Node.js 22 or newer (#223).

## [0.21.0] - 2026-09-15

### Added

- Support natural-language arithmetic aliases such as `plus`, `times`, `multiplied by`, `divided by`, and `mod`.
- Support shared open-calculator and scientific notation: decimal exponents,
  digit separators, Unicode operators/roots/superscripts, implicit
  multiplication, parenthesis-free unary functions, and natural root/power
  phrases.
- Add a primary-source competitor compatibility audit and executable example corpus.

### Fixed

- Parse numbers grouped with common typographic spaces, including narrow no-break space, while rejecting malformed digit groups.
- Parse time-first date expressions with a trailing timezone and apply timezone offsets exactly once in every supported word order.

## [0.20.12] - 2026-08-13

### Fixed
- Parse dates followed by the Russian year marker, e.g. `17 августа 2026 года - 180 дней` (#215)

## [0.20.11] - 2026-08-11

### Fixed
- Parse compact dates followed by a time, such as `08Aug2026 22:35 - now` (#211)

## [0.20.10] - 2026-08-11

### Fixed
- Parse dates followed by a time without a comma, such as `08 Aug 2026 22:35`, `2026-08-08 22:35 UTC` and `08 Aug 2026 22:35 - now` (#212)

## [0.20.9] - 2026-08-04

### Fixed
- Recognize the Russian ruble abbreviation `руб` (and `рубл`) as RUB, so expressions like `20000 руб + 120000 руб + 25000 рублей` calculate instead of failing with "cannot add 'руб' and 'RUB'" ([#209](https://github.com/link-assistant/calculator/issues/209)).
- Accept a trailing dot on abbreviated units (`руб.`, `кг.`), which previously raised `Unexpected character '.'`.

## [0.20.8] - 2026-07-24

### Added
- Support ordinal dates with optional `of` and natural `days between` / `days to` time-span queries.

## [0.20.7] - 2026-07-16

### Fixed
- Interpret bare four-digit years as January 1 dates in datetime subtraction, enabling expressions such as `(now - 2023) in months`.

## [0.20.6] - 2026-07-16

### Added
- Support `today` as a timezone-aware current-date keyword in date arithmetic.

## [0.20.5] - 2026-07-03

### Fixed
- Parse comma-decimal numbers such as `82,6172 / 100` using supported locale number conventions and expose ambiguous comma-number interpretations.

## [0.20.4] - 2026-06-28

### Fixed
- Hardened CI/CD jobs that generate commits on `main` against non-fast-forward push races by serializing main-writer jobs and retrying pushes after `git pull --rebase`.
- Removed avoidable CI warning noise by pinning `wasm-pack`, using Cargo's native registry token environment variable, setting Git's default initial branch in Actions, and documenting the expected Vite bundle threshold.

## [0.20.3] - 2026-06-25

### Fixed
- Treat date-difference durations as numeric day/hour counts when dividing by currency expressions.

## [0.20.2] - 2026-06-25

### Fixed
- Treat raw date-difference durations as day-count numbers when divided by scalars, and allow explicit conversion to duration units or unitless numbers.

## [0.20.1] - 2026-06-20

### Fixed
- Show the grouped-denominator interpretation for chained division and multiplication such as `253 / 16 * 3`.

### Fixed
- Fixed duration division so compatible time units produce a unitless ratio, such as `8 hours / 30 minutes = 16`.

## [0.20.0] - 2026-06-17

### Fixed
- `now-12:30` and similar `DateTime - DateTime` subtractions no longer collapse a
  negative difference to `0 seconds`; the signed duration is now returned
  (issue #185).

### Added
- The web app now interprets `now` and timezone-less times (e.g. `12:30`) in the
  user's local timezone by default, so `now-12:30` matches the wall clock.
  Times with an explicit timezone (e.g. `12:30 UTC`) are still honored as given.
- New `Calculator::set_timezone_offset(offset_minutes)` and
  `Calculator::clear_timezone_offset()` WASM/library methods to control the
  local timezone offset used when resolving `now` and bare times.

## [0.19.0] - 2026-06-12

### Added
- Added comparison syntax for `<`, `>`, `<=`, `>=`, `!=`, `==`, `compare A and B`, and `A vs B`.

## [0.18.2] - 2026-06-12

### Fixed
- Added regression coverage for structured `*` placeholder equation results and derivation traces.

## [0.18.1] - 2026-06-12

### Fixed
- Added regression coverage for compact placeholder equations, mixed placeholder
  equations, and additional named-variable school equation shapes.

## [0.18.0] - 2026-06-12

### Fixed
- Recognize Russian abbreviated month names such as `июл` in full date expressions.

### Added
- Recognize numeric date literals inside expressions, e.g. `15.10.2025 + 180 days`
  and `15/10/2025 + 180 days`. Dot- (`DD.MM.YYYY`, `YYYY.MM.DD`), slash-, and
  dash-separated dates in day-first, month-first, and ISO orderings are now
  parsed as dates instead of arithmetic (issue #166).

### Fixed
- Stop rejecting `15.10.2025 + 180 days` with "Unexpected trailing input
  '.2025'" and stop silently evaluating numeric dates such as `15/10/2025` and
  `2021-02-08` as division/subtraction. A strict 4-digit-year + valid-calendar
  guard keeps ordinary arithmetic (`2026 - 1 - 22`, `1/3 * 3`, `10/2`,
  `3.14 + 2.86`) untouched.

### Fixed
- Reject bare or dangling decimal points such as `2. 3`, `2+2. 3+3`, `2.`,
  and `. 3` as recoverable parse errors instead of looping during tokenization
  until the process aborts from memory allocation failure (issue #168).

### Fixed
- Recognize Russian `от` in percent-of expressions such as `38% от 100к`.

### Fixed
- Localized calculation steps and generated issue-report reproduction steps instead of showing raw English text in non-English languages.

### Added
- Added web test coverage and CI execution for translation key parity across supported languages.

### Added
- Support `?` and operand-position `*` as single-unknown placeholders in
  supported linear equations, with structured equation-solution results and
  derivation steps.
- Support symbolic solutions for linear equations with multiple variables, such
  as `x + y = 10` -> `x = 10 - y`, including detailed step-by-step derivations.
- Support exact real rational roots for single-variable polynomial equations
  with nonnegative integer powers, including quadratic and higher-power cases
  such as `x^2 = 4` -> `x = -2 or x = 2`.

## [0.17.2] - 2026-05-20

### Fixed
- Treat adjacent SI number suffixes such as `19k` and `19к` as numeric multipliers before parsing following units.

## [0.17.1] - 2026-05-17

### Added
- Solved simple single-variable linear equations such as `x*2 = 123`.

## [0.17.0] - 2026-05-17

### Added
- Added binary `%` remainder parsing for math-like infix expressions.

### Fixed
- Rejected trailing tokens after a complete parsed expression instead of silently accepting only a valid prefix.
- Rejected accidental unitless arithmetic with arbitrary custom-unit text such as `2 + 2 please`.

## [0.16.0] - 2026-05-16

### Added
- Expanded the public Rust library surface so downstream crates (such as
  [`formal-ai`](https://github.com/link-assistant/formal-ai)) can drive
  `link-calculator` end-to-end without crossing any `pub(crate)` or private
  boundaries (#156).
  - `Calculator::calculate_with_value` — a single call that returns the
    parsed `Expression`, the structured `Value`, the per-step explanation
    list, and the Links Notation re-encoding, so no information produced
    during evaluation is lost when consuming the library as a Rust crate.
  - `Calculator::parser` / `Calculator::parser_mut` — borrow the underlying
    `ExpressionParser` to reuse its parse cache and primitives.
  - `ExpressionParser::evaluate_with_steps`,
    `ExpressionParser::evaluate_expr`,
    `ExpressionParser::evaluate_expr_with_steps`,
    `ExpressionParser::apply_binary_op`,
    `ExpressionParser::evaluate_integrate`,
    `ExpressionParser::evaluate_at`, and
    `ExpressionParser::evaluate_expr_with_var` are now `pub`, with
    documentation explaining the downstream-consumer use case.
  - `grammar::evaluate_power` is re-exported at the `grammar` module level
    so callers can apply the same power semantics as the evaluator.
  - The `utils` module is promoted to `pub`, and `generate_issue_link` plus
    `truncate` are re-exported at the crate root.
- `examples/library_consumer.rs` — a runnable example modelled on the
  `formal-ai` use case, demonstrating both the high-level
  `calculate_with_value` API and the lower-level `ExpressionParser`
  primitives.
- `tests/issue_156_library_surface_tests.rs` — 19 outside-the-crate
  integration tests asserting that the full pipeline (parse → plan →
  evaluate-with-steps → re-encode as LINO) is reachable through public
  APIs only.
- Case study at `docs/case-studies/issue-156/` documenting requirements,
  options considered, and the chosen fix.

## [0.15.5] - 2026-05-09

### Fixed
- Show UTC and browser-local equivalents for timezone-aware datetime results such as `12:30 по МСК`.

## [0.15.4] - 2026-05-09

### Fixed
- Parse Russian colon-time MSK expressions like `11:00 по МСК`.

## [0.15.3] - 2026-05-09

### Fixed
- Parse Russian `N по мск` time expressions as Moscow time instead of a custom unit.

## [0.15.2] - 2026-05-07

### Fixed
- Fixed milliseconds (ms) to seconds conversion not being recognized (e.g., `300000 ms in seconds`)

## [0.15.1] - 2026-05-06

### Fixed
- Support `N% of X` syntax, interpreting it as `(N/100) * X` (e.g. `8% of $50` now correctly returns `$4`)

## [0.15.0] - 2026-04-26

### Added
- Added a reusable issue-report URL builder that accepts caller-supplied repositories, diagnostics, labels, environment details, and reproduction steps.

### Fixed
- Export `load_rates_from_consolidated_lino` via WASM bindings so the web worker can load historical CBR rates from local `.lino` files. Previously this method was missing from the WASM binary, causing all dated RUB currency conversions (e.g., `22822 рублей в рупиях на 11 апреля 2026`) to silently fail with "No exchange rate available" even though the rate data existed locally.

## [0.14.3] - 2026-04-26

### Fixed
- Historical currency conversions now use the latest available prior rate when the requested date has no exact rate row.

## [0.14.2] - 2026-04-26

### Fixed

- Use historical CBR `.lino` rates for dated RUB conversions instead of falling back to the latest current rate.

## [0.14.1] - 2026-04-25

### Fixed
- Temporal modifier (`at <date>`) is now correctly applied to unit conversion expressions (e.g. `22822 RUB as INR at Apr 11, 2026` now uses the historical exchange rate for that date instead of the current rate). Fixes #136.
- Russian preposition "на" (meaning "at/on" for dates) is now recognized as the temporal `at` keyword, enabling expressions like `22822 рублей в рупиях на 11 апреля 2026` to use historical rates correctly.

## [0.14.0] - 2026-04-18

### Added
- Support postfix `!` factorial notation (e.g., `63!`, `5!`, `(3+2)!`). Fixes #132.

## [0.13.3] - 2026-04-18

### Fixed
- Parse Russian partial date subtraction such as `18 апреля - 28 марта` as a date interval.

## [0.13.2] - 2026-04-06

### Added
- Automatically update all documentation screenshots after each release via CI/CD
- All screenshots are now taken as full page captures for complete visibility
- Use `browser-commander` for all browser control in the screenshot pipeline

## [0.13.1] - 2026-04-06

### Fixed
- Fixed date arithmetic for months and years to use proper calendar semantics instead of
  fixed-second approximations (e.g. `17 February 2027 - 6 months` now correctly returns
  `2026-08-17` instead of `2026-08-21`). The day-of-month is now preserved, with clamping
  to the last day of the month when needed (e.g. `31 January + 1 month = 28 February`).
- Fixed duration unit display to use full English words (`months`, `years`, `days`, etc.)
  instead of abbreviations (`mo`, `y`, `d`, etc.) in calculation steps and lino notation.

## [0.13.0] - 2026-04-05

### Fixed
- Fixed parsing of Russian-language date arithmetic expressions like `17 февраля 2027 - 6 месяцев` (issue #125)
- Added Russian month names (all grammatical cases) to datetime recognition and parsing
- Added Russian duration unit names to all grammatical cases: месяц/месяца/месяцев (months), день/дня/дней (days), неделя/недели/недель (weeks), час/часа/часов (hours), год/года/лет (years)
- Fixed `try_parse_datetime_from_tokens` to try progressively shorter token prefixes when datetime parsing fails, enabling better backtracking
- Added support for date formats without commas: `Feb 17 2027` and `17 February 2027`

## [0.12.0] - 2026-04-05

### Added
- Added support for Kazakhstani Tenge (KZT) currency conversion, including KZT to RUB and RUB to KZT exchange rates

## [0.11.1] - 2026-03-29

### Fixed
- Remove spurious `(expression "...")` alternative interpretations for function calls that caused parse errors when selected (#121)
- Include all alternative interpretations in bug report for better issue reporting

## [0.11.0] - 2026-03-28

### Added
- Arbitrary-precision integer arithmetic using BigInt-based Rational numbers
- Exact computation for integer exponentiation (e.g., `10^100` now returns all 101 digits exactly)
- Numbers beyond the i128 range (~1.7×10^38) are now representable without loss of precision

## [0.10.0] - 2026-03-28

### Added
- Standalone DateTime expressions now auto-refresh to show dynamically updated "Time since" or "Time until" countdown display (#45)

## [0.9.2] - 2026-03-28

### Added
- Timezone conversion support: expressions like "6 PM GMT as MSK" now convert times between named timezones
- 80+ timezone abbreviations supported (MSK, ICT, WITA, BRT, EAT, NZST, and many more)
- Half-hour and 45-minute timezone offsets: IST (+5:30), NPT (+5:45), ACST (+9:30)
- Time expressions without colon now recognized: "6 PM", "6 PM GMT", "9 AM PST"

### Fixed
- Time expressions like "6 PM GMT" previously dropped the timezone and returned just "6 PM"
- "GTM" typo now handled as "GMT" (Greenwich Mean Time)
- Timezone abbreviation names now displayed in results (e.g., "MSK") instead of raw offsets (e.g., "+03:00")

## [0.9.1] - 2026-03-28

### Fixed
- Fixed switching between alternative interpretations hiding all other interpretations (issue #113). When clicking an alternative interpretation (e.g., switching from `(2 + (3 * 4))` to `((2 + 3) * 4)`), all interpretation options now remain visible so users can switch back and forth to compare results.

## [0.9.0] - 2026-03-28

### Added
- Added multilingual mass unit aliases for all 7 app languages (Russian, Chinese, Hindi, Arabic, German, French) — e.g., "кг" (kg), "г" (g), "тонна" (ton), "公斤" (kg), "किलोग्राम" (kg), "كيلوغرام" (kg), and many more including all grammatical forms
- Added Unicode combining mark support in the lexer for scripts like Devanagari (Hindi) and Arabic where diacritical marks are integral parts of words

### Fixed
- Fixed compilation error in `number_grammar.rs` where `DurationUnit::parse` returned wrong type

## [0.8.5] - 2026-03-28

### Added
- Vietnamese Dong (VND) currency support: Russian names (донг/донгов/...), English (dong/dongs), Vietnamese (đồng), ₫ symbol, and ISO code
- VND routed to Central Bank of Russia (CBR) rate source for accurate VND↔RUB conversions
- Default USD↔VND fallback rate for offline usage
- CBR-only currencies (VND and 26 others) now properly routed to CBR instead of ECB

### Fixed
- Expression "2340000 донгов СРВ в рублях" now correctly converts Vietnamese Dong to Russian Rubles (#116)

## [0.8.4] - 2026-03-23

### Fixed
- Fixed "Calculation failed" message flashing briefly when opening URL-loaded expressions that require exchange rate fetching (issue #111)

## [0.8.3] - 2026-03-23

### Fixed
- Fixed datetime arithmetic with duration-unit expressions (e.g., `now - 10 days`, `now + 2 hours`) that previously resulted in "Cannot subtract number from datetime" errors

### Fixed
- Fixed compilation error (E0308: mismatched types) in duration unit parsing that was breaking all CI/CD workflows

## [0.8.2] - 2026-03-22

### Fixed
- Calculation plan no longer fetches unnecessary ECB rates for expressions involving only RUB, crypto, and USD currencies (#102)

## [0.8.1] - 2026-03-22

### Fixed
- Fixed currency rates CI/CD pipeline: migrated Frankfurter API to `api.frankfurter.dev/v1`, set proper User-Agent header to avoid CDN 403 blocks, added error detection for silent failures
- Upgraded GitHub Actions from Node.js 20 to Node.js 24 (`actions/checkout@v6`, `actions/setup-python@v6`)

### Changed
- Currency rates update schedule changed from weekly to daily (weekdays at 17:00 UTC)

### Added
- Unit ambiguity detection: expressions like `19 ton` now show both metric ton (mass) and Toncoin (TON cryptocurrency) as alternative interpretations
- Contextual unit resolution: `19 ton in usd` automatically selects crypto, `19 ton in kg` selects mass
- `Unit::is_same_category()` method for checking unit type compatibility

### Fixed
- `19 ton` no longer produces only the cryptocurrency interpretation; both mass and crypto alternatives are surfaced (#104)

## [0.8.0] - 2026-03-21

### Changed
- Introduced plan→execute architecture: `calculator.plan(expr)` parses the expression and determines required rate sources (ECB, CBR, CoinGecko) from the AST before execution. This replaces the previous TypeScript string heuristic with authoritative Rust-based detection.
- The worker now sends the plan to the UI immediately, showing the expression interpretation while rate sources are being fetched.

### Fixed
- Fixed currency conversion failing on page load when expression is loaded from URL. Expressions containing currencies (e.g., RUB, TON, USD) would show "No exchange rate available" because rates hadn't been fetched yet. The worker now awaits required rate sources before executing.

### Added
- `ARCHITECTURE.md` documenting the plan→execute pipeline, rate sources, module structure, and data flow.
- `Calculator::plan()` WASM API for planning calculations without executing them.
- `Calculator::execute()` WASM API (equivalent to `calculate()`, named for clarity in the pipeline).
- `Expression::collect_currencies()` for extracting currency codes from the parsed AST.
- `RateSource` enum and `CalculationPlan` struct in the Rust core.

## [0.7.0] - 2026-03-21

### Added
- Enhanced display format for time expressions like "UTC time", "current UTC time", "EST time": now shows as `('current UTC time': 2026-03-02 20:40:13 UTC (+00:00))` with outer parentheses, timezone name, and offset
- Support for all known timezone abbreviations in "X time" and "time X" patterns (e.g., "EST time", "PST time", "JST time")
- `is_live_time` flag in `CalculationResult` to indicate expressions that represent the current time and should auto-refresh
- Reactive auto-refresh in the web frontend: time expressions update every second when `is_live_time` is true

## [0.6.0] - 2026-03-02

### Added
- Cache expression results in `localStorage` for instant page loads. Cached results are keyed by expression and app version, so stale entries are automatically invalidated after an upgrade.
- LRU-style eviction caps the cache at 50 entries, keeping `localStorage` usage bounded.

## [0.5.3] - 2026-03-02

## Added

- Multilingual currency conversion expressions are now supported across all 7 languages
  the calculator UI supports (English, Russian, Chinese, Hindi, Arabic, German, French).
  Fixes #75.

  - **Russian** (Русский): The preposition "в" (meaning "in/into") is recognized as a
    conversion keyword (e.g., `1000 рублей в долларах`). All Russian grammatical cases
    for major currencies are supported: рубль/рублей/рублях (RUB), доллар/долларах (USD),
    евро (EUR), фунт/фунтах (GBP), юань/юанях (CNY), иена/иенах (JPY), рупия/рупиях (INR).

  - **French** (Français): The preposition "en" (meaning "in/into") is recognized as a
    conversion keyword (e.g., `1000 dollars en euros`). French currency names are supported:
    dollar/dollars (USD), euro/euros (EUR), livre/livres (GBP), yen/yens (JPY),
    franc/francs (CHF), yuan/yuans (CNY), rouble/roubles (RUB), roupie/roupies (INR),
    plus extended forms like "dollar américain", "livre sterling", "franc suisse",
    "rouble russe", "roupie indienne".

  - **Chinese** (中文): Conversion keywords "换成" (exchange into), "兑换成", "转换为",
    "兑成", "转为" are recognized (e.g., `1000 美元 换成 欧元`). Chinese currency names
    are supported: 美元/美金 (USD), 欧元 (EUR), 英镑 (GBP), 日元/日圆 (JPY),
    瑞士法郎/法郎 (CHF), 人民币/元/块 (CNY), 卢布 (RUB), 卢比/印度卢比 (INR).

  - **Hindi** (हिन्दी): The postposition "में" (meaning "in") is recognized as a
    conversion keyword (e.g., `1000 डॉलर में यूरो`). Hindi currency names are supported:
    डॉलर (USD), यूरो (EUR), पाउंड (GBP), येन (JPY), फ्रैंक (CHF), युआन (CNY),
    रूबल (RUB), रुपया/रुपये/रुपयों (INR).

  - **Arabic** (العربية): The preposition "إلى" (meaning "to/into") is recognized as a
    conversion keyword (e.g., `1000 دولار إلى يورو`). Arabic currency names are supported:
    دولار/دولارات (USD), يورو (EUR), جنيه/جنيهات (GBP), ين (JPY),
    فرنك (CHF), يوان (CNY), روبل (RUB), روبية/روبيات (INR).

  - **German** (Deutsch): Uses the same "in" preposition as English (no change needed).
    German currency names are supported: Dollar/Dollars (USD), Euro/Euros (EUR),
    Pfund/Pfund Sterling (GBP), Yen (JPY), Franken/Schweizer Franken (CHF),
    Yuan (CNY), Rubel/Rubeln (RUB), Rupie/Rupien (INR).

## [0.5.2] - 2026-03-02

### Fixed
- Currency conversion steps now always show the exchange rate source, effective date, and exact rate value for `as`/`in`/`to` unit conversion expressions (e.g. `1 ETH in EUR`, `100 USD as EUR`)
- Previously, the rate metadata was only shown in steps for arithmetic currency expressions (e.g. `0 RUB + 1 USD`), but was silently omitted for direct unit-conversion syntax
- Both fiat-to-fiat (USD→EUR) and crypto-to-fiat (ETH→USD, ETH→EUR via cross-rate) conversions are now covered uniformly

### Fixed
- Fixed parsing of time expressions that start with a number followed by a colon, such as `11:59pm EST on Monday, January 26th`. Previously these returned just the number (e.g. `11`); now they are correctly parsed as datetime values. Fixes #23.

### Added
- Universal on-screen keyboard for mathematical expression input (issue #48)
  - Collapsed by default, toggled by a button below the input field
  - Includes digit keys (0-9), basic operators (+, −, ×, ÷), parentheses, power (^), and percent (%)
  - Includes math function shortcut keys: sin, cos, tan, ln, log, √
  - Includes mathematical constants: π (pi), e
  - Backspace key to delete the last character or selected text
  - Calculate (=) button to trigger evaluation
  - Keyboard inserts text at the current cursor position in the input field
  - Full internationalization (i18n) support in 7 languages

## [0.5.1] - 2026-03-02

### Fixed

- Improved Links Notation for indefinite integrals to be more explicit and unambiguous. The differential variable is now shown as `(differential of (x))` and the multiplication between the integrand and differential is made explicit. For example, `integrate cos(x) dx` now produces `(integrate ((cos (x)) * (differential of (x))))` instead of `(integrate (cos (x)) dx)`.

## [0.5.0] - 2026-03-01

### Added
- Support for `=` as an equality check operator in expressions (e.g., `1 * (2 / 3) = (1 * 2) / 3` returns `true`)
- Previously, using `=` in an expression would throw `Parse error: Unexpected character '=' at position N`
- Both sides of the equality are evaluated and compared, returning `true` or `false`

## [0.4.1] - 2026-02-28

### Fixed
- Clicking an alternative interpretation now triggers recalculation instead of only visually highlighting the selected button
- Unified `.lino-alt-button` appearance with `.lino-value`: consistent font-family, font-size, text color in dark mode, and larger gap between items

## [0.4.0] - 2026-02-27

### Fixed
- Function calls now render in proper links notation: `integrate(x^2, x, 0, 3)` → `(integrate ((x ^ 2) x 0 3))` instead of keeping mathematical notation
- Power expressions now wrap in parentheses with spaces: `2^3` → `(2 ^ 3)` instead of `2^3`
- All compound expressions are now wrapped in outer `()` in links notation for consistency
- Zero-argument functions render as `(pi)` instead of bare `pi`
- Indefinite integrals use proper lino in symbolic results: `(integrate (x ^ 2) dx)`

### Added
- Alternative interpretation support for ambiguous expressions
  - Expressions with mixed operator precedence show alternative groupings (e.g., `2 + 3 * 4` shows both `(2 + (3 * 4))` and `((2 + 3) * 4)`)
  - Function calls show both links notation and traditional mathematical notation
- UI allows clicking between alternative interpretations with visual selection indicator
- New examples for expressions with multiple interpretations

## [0.3.0] - 2026-02-26

### Added
- Support `now` keyword in expressions, e.g. `(Jan 27, 8:59am UTC) - (now UTC)` (issue #34)
- Support `until <datetime>` syntax for countdown durations, e.g. `until Jan 27, 11:59pm UTC` (issue #23)
- Parse timezone abbreviations (EST, PST, CET, etc.) in datetime expressions (issue #23)
- Parse ordinal date suffixes (1st, 2nd, 3rd, 26th) and strip day names (Monday, Tuesday, etc.) (issue #23)
- Support `UTC time`, `time UTC`, `current time`, and `current UTC time` inputs (issue #68)
- Show "Time since" / "Time until" elapsed/remaining duration for standalone datetime inputs (issue #45)
- Wrap standalone datetime values in parentheses in links notation (issue #45)

## [0.2.1] - 2026-02-26

### Fixed
- Fixed `deploy-after-release` CI/CD job failing with 409 Conflict when uploading the GitHub Pages artifact (issue #78)
  - Root cause: `actions/upload-pages-artifact` always uses the artifact name `github-pages` by default. When both `deploy-pages` and `deploy-after-release` jobs run in the same workflow, the second upload fails because the name is already taken.
  - Fix: pass `name: github-pages-after-release` to `upload-pages-artifact` and `artifact_name: github-pages-after-release` to `deploy-pages` in the `deploy-after-release` job, so it uses a unique artifact name.

## [0.2.0] - 2026-02-26

### Added

- Added `deploy-after-release` CI/CD job that rebuilds and redeploys the web app with the correct version immediately after auto-release bumps `Cargo.toml` (fixes version display in web footer)
- Added crates.io badge to README

### Fixed

- Fixed web app footer showing stale version (e.g., `v0.1.0`) after a release: the WASM now gets recompiled with the updated `CARGO_PKG_VERSION` after each version bump, so the deployed web app always displays the current release version
- Fixed `scripts/version-and-commit.mjs` not updating `Cargo.lock` after bumping the version in `Cargo.toml`, which caused `cargo package --list` to fail with "files in the working directory contain changes that were not yet committed"
- Fixed CI/CD badge URL in README to match the actual workflow name

## [0.1.1] - 2026-02-26

### Fixed

- Fixed auto-release pipeline never committing version bumps to git (issue #78)
  - Root cause: `command-stream`'s `$` has `errexit: false` by default, so `git diff --cached --quiet` never threw an exception even when there were staged changes
  - Fix: replaced `try/catch` approach with explicit `diffResult.code === 0` check in `scripts/version-and-commit.mjs`
- Cleaned up accumulated changelog fragments that were never committed to git
- Updated `CHANGELOG.md` with all accumulated changes
- Added case study analysis in `docs/case-studies/issue-78/`

## [0.2.0] - 2026-02-25

### Added
- Changeset-style fragment format with frontmatter for specifying version bump type
- New `get-bump-type.mjs` script to automatically determine version bump from fragments
- Automatic version bumping on merge to main based on changelog fragments
- Detailed documentation for the changelog fragment system in `changelog.d/README.md`

### Changed
- Updated `collect-changelog.mjs` to strip frontmatter when collecting fragments
- Updated `version-and-commit.mjs` to handle frontmatter in fragments
- Enhanced release workflow to automatically determine bump type from changesets

### Changed
- Add `detect-changes` job with cross-platform `detect-code-changes.mjs` script
- Make lint job independent of changelog check (runs based on file changes only)
- Allow docs-only PRs without changelog fragment requirement
- Handle changelog check 'skipped' state in dependent jobs
- Exclude `changelog.d/`, `docs/`, `experiments/`, `examples/` folders and markdown files from code changes detection

### Fixed
- Fixed README.md to correctly reference Node.js scripts (`.mjs`) instead of Python scripts (`.py`)
- Updated project structure in README.md to match actual script files in `scripts/` directory
- Fixed example code in README.md that had invalid Rust with two `main` functions

### Added

- Added crates.io publishing support to CI/CD workflow
- Added `release_mode` input with "instant" and "changelog-pr" options for manual releases
- Added `--tag-prefix` and `--crates-io-url` options to create-github-release.mjs script
- Added comprehensive case study documentation for Issue #11 in docs/case-studies/issue-11/

### Changed

- Changed changelog fragment check from warning to error (exit 1) to enforce changelog requirements
- Updated job conditions with `always() && !cancelled()` to fix workflow_dispatch job skipping issue
- Renamed manual-release job to "Instant Release" for clarity

### Fixed

- Fixed deprecated `::set-output` GitHub Actions command in version-and-commit.mjs
- Fixed workflow_dispatch triggering issues where lint/build/release jobs were incorrectly skipped

### Fixed

- Fixed changelog fragment check to validate that a fragment is **added in the PR diff** rather than just checking if any fragments exist in the directory. This prevents the check from incorrectly passing when there are leftover fragments from previous PRs that haven't been released yet.

### Changed

- Converted shell scripts in `release.yml` to cross-platform `.mjs` scripts for improved portability and performance:
  - `check-changelog-fragment.mjs` - validates changelog fragment is added in PR diff
  - `git-config.mjs` - configures git user for CI/CD
  - `check-release-needed.mjs` - checks if release is needed
  - `publish-crate.mjs` - publishes package to crates.io
  - `create-changelog-fragment.mjs` - creates changelog fragments for manual releases
  - `get-version.mjs` - gets current version from Cargo.toml

### Added

- Added `check-version-modification.mjs` script to detect manual version changes in Cargo.toml
- Added `version-check` job to CI/CD workflow that runs on pull requests
- Added skip logic for automated release branches (changelog-manual-release-*, changeset-release/*, release/*, automated-release/*)

### Changed

- Version modifications in Cargo.toml are now blocked in pull requests to enforce automated release pipeline

### Added

- Added support for `CARGO_REGISTRY_TOKEN` as alternative to `CARGO_TOKEN` for crates.io publishing
- Added case study documentation for Issue #17 (yargs reserved word and dual token support)

### Changed

- Updated workflow to use fallback logic: `${{ secrets.CARGO_REGISTRY_TOKEN || secrets.CARGO_TOKEN }}`
- Improved publish-crate.mjs to check both `CARGO_REGISTRY_TOKEN` and `CARGO_TOKEN` environment variables
- Added warning message when neither token is set

### Added
- New `scripts/rust-paths.mjs` utility for automatic Rust package root detection
- Support for both single-language and multi-language repository structures in all CI/CD scripts
- Configuration options via `--rust-root` CLI argument and `RUST_ROOT` environment variable
- Comprehensive case study documentation in `docs/case-studies/issue-19/`

### Changed
- Updated all release scripts to use the new path detection utility:
  - `scripts/bump-version.mjs`
  - `scripts/check-release-needed.mjs`
  - `scripts/collect-changelog.mjs`
  - `scripts/get-bump-type.mjs`
  - `scripts/get-version.mjs`
  - `scripts/publish-crate.mjs`
  - `scripts/version-and-commit.mjs`

### Changed

- **check-release-needed.mjs**: Now checks crates.io API directly instead of git tags to determine if a version is already released. This prevents false positives where git tags exist but the package was never actually published to crates.io.

### Added

- **CI/CD Troubleshooting Guide**: New documentation at `docs/ci-cd/troubleshooting.md` covering common issues like skipped jobs, false positive version checks, publishing failures, and secret configuration.

- **Enhanced Error Handling in publish-crate.mjs**: Added specific detection and helpful error messages for authentication failures, including guidance on secret configuration and workflow setup.

- **Case Study Documentation**: Added comprehensive case study at `docs/case-studies/issue-21/` analyzing CI/CD failures from browser-commander repository (issues #27, #29, #31, #33) with timeline, root causes, and lessons learned.

### Fixed

- **Prevent False Positive Version Checks**: The release workflow now correctly identifies unpublished versions by checking crates.io instead of relying on git tags, which can exist without the package being published.

### Added
- Implement Link Calculator with Rust WebAssembly core
- Grammar-based expression parser supporting arithmetic operations (+, -, *, /)
- DateTime parsing with multiple formats (ISO, US, European, month names)
- Currency support with exchange rates and temporal awareness
- Links notation representation for all expressions
- Step-by-step calculation explanations
- Issue prefill links for unrecognized input
- React frontend with Web Worker for async WASM calculations
- GitHub Actions CI/CD pipeline for testing and GitHub Pages deployment
- Currency database with historical exchange rates in links-notation format

### Fixed
- Fixed error "Cannot add duration and datetime" when adding a duration to a datetime (issue #8)
  - The expression `(Jan 27, 8:59am UTC) - (Jan 25, 12:51pm UTC) + (Jan 25, 12:51pm UTC)` now works correctly
  - Addition of Duration + DateTime is now supported (previously only DateTime + Duration worked)

### Fixed
- Fixed settings dropdown menu appearing behind calculator card due to CSS stacking context issue (#10)

### Added
- Full i18n (internationalization) support for error messages in all 7 languages (English, Russian, Chinese, Hindi, Arabic, German, French)
- Error information with translation keys (`error_info`) in `CalculationResult` for frontend localization
- Calculation step translation keys (`steps_i18n`) for future step-by-step translation support
- GitHub issue report localization - issue titles and report content are now translated to the user's selected language
- New translation sections: `errors` (16 error types), `steps` (15 step types), `issueReport` (19 labels), and `common` (3 common terms)

### Changed
- Links notation interpretation is now displayed before the result value in the UI (similar to Wolfram Alpha layout)
- Error messages in the UI are now translated using i18n keys when available, with fallback to raw error messages
- `CalculatorError` now includes `to_error_info()` method that provides translation keys and interpolation parameters
- GitHub issue URL generation now accepts an optional translation function for localized reports

### Fixed
- Error messages were previously displayed in English only - now they respect the user's language preference

### Added
- Natural integral notation support: `integrate sin(x)/x dx` now parses correctly
- Symbolic integration results for common functions (sin, cos, exp, polynomials, sin(x)/x -> Si(x))
- LaTeX formula rendering using KaTeX for mathematical expressions
- Canvas-based function plotting for integral visualizations
- New `IndefiniteIntegral` expression type for symbolic integrals
- New `MathRenderer` and `FunctionPlot` React components

### Changed
- Examples in the calculator UI now include `integrate sin(x)/x dx`
- `CalculationResult` extended with `latex_input`, `latex_result`, `is_symbolic`, and `plot_data` fields

### Fixed
- Issue #3: "integrate sin(x)/x dx" no longer returns "Parse error: Unexpected identifier: integrate"

### Added
- Exchange rate transparency: show source, date, and fetch time for currency conversions
- Real-time exchange rate fetching from official Central Bank APIs (ECB via frankfurter.dev, CBR via cbr.ru)
- WASM bindings for `fetch_exchange_rates` and `fetch_historical_rates` functions
- Exchange rate loading indicator in the web UI
- E2E tests for currency conversion with real rates

### Changed
- Currency calculations now display exchange rate info in calculation steps
- CurrencyDatabase now tracks the last used rate information for transparency

### Added
- New Rational type for exact fractional arithmetic using `num-rational` crate
- Repeating decimal detection algorithm for proper display of fractions
- Extended ValueKind enum with Rational variant for symbolic computation

### Fixed
- Expression `(1/3)*3` now correctly returns `1` instead of `0.9999999999999999...`
- All fractional expressions like `(2/3)*3`, `(1/6)*6`, `(1/7)*7` now return exact results
- Reduced excessive parentheses in links notation output

### Added
- Native support for advanced mathematical functions computed in Rust/WebAssembly:
  - Trigonometric functions: `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `sinh`, `cosh`, `tanh`
  - Logarithmic functions: `ln`, `log`, `log2`, `log10`, `exp`
  - Math functions: `sqrt`, `cbrt`, `abs`, `floor`, `ceil`, `round`, `pow`, `factorial`
  - Numerical integration: `integrate(expr, var, lower, upper)` using Simpson's rule
  - Mathematical constants: `pi()`, `e()`
  - Angle conversion: `deg()`, `rad()`
  - Min/max functions with variable arguments
  - Power operator `^` for exponentiation
- Domain error handling for invalid inputs (e.g., `sqrt(-1)`, `ln(-1)`)
- Unknown function error messages for unsupported function names

### Changed
- Consolidated currency exchange rate data from 22,147 individual `.lino` files into 41 single files per currency pair
- Changed data format from individual date-based files (`data/currency/{from}/{to}/{date}.lino`) to consolidated files (`data/currency/{from}-{to}.lino`)
- Updated `download_historical_rates.py` script to generate consolidated format
- Added `consolidate_rates.py` script to migrate existing data to new format

### Added
- New `load_rates_from_consolidated_lino()` method in Calculator for loading the consolidated format
- New `parse_consolidated_lino_rates()` WASM binding for parsing consolidated format in web app

### Fixed
- Fixed .lino rate file parser to support the new format (`conversion:` as root, `rates:` for data section)
- The parser now correctly handles both the new format and the legacy format (`rates:` as root, `data:` for data section)

### Changed
- Updated `load_rates_from_consolidated_lino()` to support both new and legacy .lino formats
- Updated `parse_consolidated_lino_rates()` WASM binding to support both formats
- Added read-only `currency_db()` accessor to ExpressionParser for testing

### Added
- Added tests for new .lino format parsing
- Added test to verify historical rates can be loaded and retrieved from the database

### Fixed
- Fixed extra parentheses in Links notation for datetime subtraction expressions (issue #30). The output now correctly uses 2 outer parentheses instead of 3: `((datetime1) - (datetime2))` instead of `(((datetime1) - (datetime2)))`.

### Changed
- Add path filters to CI workflow (`ci.yml`) to only trigger on changes to `src/`, `tests/`, `data/`, `scripts/`, `web/`, `Cargo.toml`, `Cargo.lock`, and `.github/workflows/ci.yml`
- Add path filters to deploy workflow (`deploy.yml`) to only trigger on changes to `src/`, `data/`, `web/`, `Cargo.toml`, `Cargo.lock`, and `.github/workflows/deploy.yml`
- Add path filters to release workflow (`release.yml`) to only trigger on changes to `src/`, `tests/`, `data/`, `scripts/`, `web/`, `Cargo.toml`, `Cargo.lock`, and `.github/workflows/release.yml`
- This prevents CI/CD from running unnecessarily on documentation-only changes, changelog fragments, or other non-code files (like `CLAUDE.md`)

### Fixed
- Exchange rates fetched from API are now actually applied to the Calculator (fixes issue #18)
- Worker now calls `update_rates_from_api` method after fetching rates, replacing hardcoded fallback rates
- Removed suspicious hardcoded 89.5 USD/RUB rate from data/currency/usd-rub.lino

### Added
- New WASM method `update_rates_from_api(base, date, rates_json)` on Calculator class
- Integration tests for API rate updates

### Fixed
- Currency API fetch now works in Web Worker context (fixes the root cause of issue #18)
- The `fetch_json` function now uses `js_sys::global()` to detect and use either `Window` or `WorkerGlobalScope` context
- Previously, `web_sys::window()` returned `None` in Web Workers, causing silent API fetch failures

### Changed
- Added `WorkerGlobalScope` feature to web-sys dependency in Cargo.toml

### Added
- Browser history support: Each new calculation is now added to browser history, allowing users to navigate between calculations using the browser's back and forward buttons

### Changed
- Replaced unofficial fawazahmed0/currency-api with official Central Bank APIs:
  - European Central Bank (ECB) via frankfurter.dev for most currencies
  - Central Bank of Russia (CBR) via cbr.ru for RUB rates
- Updated currency rate source attribution throughout the codebase to reflect official sources

### Added
- GitHub Actions workflow for weekly automated currency rate updates from Central Banks
- Manual trigger support for on-demand rate updates

### Fixed
- EUR-CNY rate now sourced from ECB instead of unofficial API

### Changed

- Rebranded to "Link.Calculator" with new SVG logo and updated tagline "Free open-source calculator dedicated to public domain"
- Renamed "System" theme option to "Auto" for clarity
- Added "Automatic" option as first choice in language selector for auto-detection
- Moved input interpretation section before the result section and renamed it to "Input"
- Removed "Expression" label from input field for cleaner UI
- Changed input field from reactive updates to calculate-on-command: now requires clicking equals button or pressing Enter
- Disabled manual resize indicator on textarea (auto-resize only)

### Added

- Calculate button (=) in the input field to trigger computation
- Enter key support to submit calculation
- Preferred currency setting with major fiat currencies and top 10 cryptocurrencies
- Computation time display showing how long calculations take
- Window resize handler for textarea auto-resize

### Added
- Examples section showing 6 random examples from a centralized examples.lino file
- React unit tests for App.tsx component (23 new tests covering branding, input, settings, examples, and footer)
- USE-CASES.md documentation with screenshots of calculator features
- CI/CD workflow for auto-updating screenshots when web code changes
- New data/examples.lino file containing categorized calculator examples (arithmetic, currency, datetime, functions, integration)
- E2E screenshot generation tests for documentation

### Changed
- Updated E2E tests to use explicit calculation trigger (Enter key or button click) instead of reactive calculation
- Examples are now randomly selected from examples.lino on each page load for variety

### Changed
- Replace standard base64 URL encoding with URL-safe base64url encoding (RFC 4648 Section 5)
- URLs now use only `a-zA-Z0-9`, `-`, and `_` characters, avoiding URL encoding issues with `+`, `/`, and `=`

### Added
- Auto-calculate when expression is loaded from URL (calculation triggered immediately on page load)
- Backward compatibility: old base64 URLs are automatically redirected to new base64url format
- Prevent duplicate browser history entries when same expression is recalculated

### Added
- Data size unit conversions support: KB, MB, GB, TB, PB (SI decimal) and KiB, MiB, GiB, TiB, PiB (IEC binary), plus bit variants (b, Kb, Mb, etc.)
- `as` keyword for unit conversion syntax: `741 KB as MB`, `741 KB as mebibytes`, `741 KiB as MiB`
- Arithmetic with data size units: `(500 KB + 241 KB) as MB`
- Cross-standard conversions between SI and IEC systems (e.g., `1 GiB as GB`)
- Full-name unit support: `kilobytes`, `mebibytes`, `gibibytes`, etc.
- Case study for issue #55 at `docs/case-studies/issue-55/case-study.md`

### Added
- Cryptocurrency price conversions via CoinGecko API (free tier, no API key required):
  - Expressions: `19 ton in usd`, `19 ton to usd`, `19 ton as usd`, `19 ton in dollars`
  - Natural language crypto names: `toncoin`, `bitcoin`, `ethereum`, `solana`, `dogecoin`, etc.
  - Supports TON, BTC, ETH, BNB, SOL, XRP, ADA, DOGE, DOT, LTC, LINK, UNI and more
  - `in` and `to` keywords for unit conversion (in addition to existing `as`)
- Mass/weight unit conversions: `10 tons to kg`, `1 kg as pounds`, `1000 g as kg`
  - Units: milligrams (mg), grams (g), kilograms (kg), metric tons/tonnes (t), pounds (lb), ounces (oz)
  - Full-name aliases: `grams`, `kilograms`, `tonnes`, `pounds`, `ounces`
  - Disambiguation: singular `ton` = TON cryptocurrency; plural `tons`/`tonnes` = metric mass unit

### Added
- Support for currency symbol prefix notation: `$10`, `€5`, `£3`, `₽100`, `₹10` are now parsed as `10 USD`, `5 EUR`, `3 GBP`, `100 RUB`, `10 INR` respectively (fixes #51)
- Russian language currency name support: grammatical case forms of рубль (→ RUB) and рупия (→ INR) (fixes #52)
- INR (Indian Rupee) to the default currency database with USD→INR exchange rate (86.5) (fixes #53)
- USD triangulation for cross-currency conversions (e.g. RUB↔INR via USD bridge) when no direct rate exists (fixes #53)

### Added
- Support for the percentage operator (`%`): expressions like `3% * 50` are now parsed as `0.03 * 50 = 1.5`

### Fixed

- Add support for UF (Unidad de Fomento, ISO 4217: CLF) currency unit #20
  - `2 UF + 1 USD` now correctly converts between CLF and USD using default exchange rates
  - Both `UF` and `CLF` are recognized as the Chilean Unidad de Fomento
  - Natural language names ("unidad de fomento", "unidad fomento") are also supported
  - Added default USD/CLF exchange rate (1 USD ≈ 0.022 CLF, i.e. 1 CLF ≈ 45 USD)
  - Added historical rate data file `data/currency/usd-clf.lino`

### Fixed

- Fixed auto-release pipeline not bumping version when a git tag already existed from a previous partial release (version-and-commit.mjs now uses Cargo.toml as source of truth instead of git tags)
- Fixed changelog fragments not being deleted after collection in auto-release, causing duplicate release attempts on every push
- Fixed tag force-update to allow retrying a failed release without manual tag deletion
- Fixed changelog fragment check not requiring fragments for web/ frontend changes
- Fixed code change detection not recognizing TypeScript (.ts, .tsx), CSS, and HTML files as code changes requiring changelog entries

### Changed
- Serve CBR (Central Bank of Russia) RUB exchange rate data via GitHub Pages
- CORS fallback: when direct CBR API is blocked in browser, use locally-cached `.lino` files from GitHub Pages
- Updated `update-currency-rates.yml` to publish CBR rates as `.lino` files to `data/currency/`
- RUB conversions now always have recent official rates (up to 1 week old via CDN)

### Fixed
- Fix CI npm registry 403 errors by pinning `command-stream@0.9.4` and `lino-arguments@0.2.5` in all scripts
- When `use-m` loads packages by version (not `@latest`), it skips the `npm show` registry call that was causing 403 errors in GitHub Actions CI

## [0.1.0] - 2025-01-XX

### Added

- Initial project structure
- Basic example functions (add, multiply, delay)
- Comprehensive test suite
- Code quality tools (rustfmt, clippy)
- Pre-commit hooks configuration
- GitHub Actions CI/CD pipeline
- Changelog fragment system (similar to Changesets/Scriv)
- Release automation (GitHub releases)
- Template structure for AI-driven Rust development

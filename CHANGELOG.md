# Changelog

## 1.1.0 (23 December 2026)

- Ready for pandas 4: `dayofweek` (deprecated) replaced with `day_of_week`, so the tests run without warnings.
- Licence metadata as an SPDX expression, which setuptools requires from February 2027.
- Dependency audits with pip-audit, CodeQL static analysis and weekly Dependabot updates; a security policy.
- CI and the daily refresh on current versions of the GitHub Actions they use.

## 1.0.0 (18 October 2026)

First release.

- Daily counts per complaint type and borough aggregated server-side from NYC Open Data, with two years of history.
- What was unusual: complaint types furthest from their normal level for that weekday.
- A map of every located request from the latest complete day, weekly volumes, each type's seasonal shape, and
  closure speed by agency and complaint type.
- A daily workflow that refreshes the data and the static dashboard.

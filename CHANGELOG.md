# Changelog

All notable changes to `mobile-bottom-nav` will be documented in this file.

## v1.4.2 - 2026-12-02

### What's Changed

* chore(deps): bump shivammathur/setup-php from 2.37.2 to 2.40.0 by @dependabot[bot] in https://github.com/hammadzafar05/mobile-bottom-nav/pull/11
* chore(deps): bump stefanzweifel/changelog-updater-action from 1.12.0 to 1.13.3 by @dependabot[bot] in https://github.com/hammadzafar05/mobile-bottom-nav/pull/14
* chore(deps): bump stefanzweifel/git-auto-commit-action from 7.2.0 to 7.2.1 by @dependabot[bot] in https://github.com/hammadzafar05/mobile-bottom-nav/pull/12

**Full Changelog**: https://github.com/hammadzafar05/mobile-bottom-nav/compare/v1.4.1...v1.4.2

## v1.4.1 - 2026-07-29

### What's Changed

* Docs/link mobile preset by @hammadzafar05 in https://github.com/hammadzafar05/mobile-bottom-nav/pull/9
* fix: stop enforcing a Filament floor, recommend it instead by @hammadzafar05 in https://github.com/hammadzafar05/mobile-bottom-nav/pull/10

**Full Changelog**: https://github.com/hammadzafar05/mobile-bottom-nav/compare/v1.4.0...v1.4.1

## Unreleased

- Fixed: the test matrix no longer includes Laravel 11 or `prefer-lowest`. Composer 2.10's advisory
  blocking refuses every EOL Laravel 11 release, so those jobs could never install; `prefer-lowest`
  selected versions inside published advisories for the same reason. `composer require` now passes
  `--dev`, keeping `orchestra/testbench` in `require-dev`.
- Changed: the readme now recommends Filament `4.13.3+` or `5.8.3+` instead of `4.11.5+` / `5.6.5+`.
  Four further advisories were published after that note landed — an app-based MFA bypass when
  recovery codes are enabled (CVE-2026-77567), reuse of MFA codes after a newer one was accepted
  (CVE-2026-84306), password validity disclosure for accounts denied panel access
  (CVE-2026-84307), and MFA management actions without password reauthentication
  (CVE-2026-104181). Those first patch in 4.12.0 / 5.7.0, 4.12.6 / 5.7.6, 4.12.5 / 5.7.5 and
  4.13.3 / 5.8.3 respectively, so 4.13.3 / 5.8.3 is the first release in each major that covers all
  of them. The `^4.0 || ^5.0` constraint is deliberately unchanged: this plugin touches none of the
  affected code, and which framework patch level you run is your application's decision.
- Changed: bumped `stefanzweifel/git-auto-commit-action` to 7.2.1 in the two workflows that commit
  generated changes, keeping it pinned to a full commit SHA.
- Fixed: the readme's security-policy link points at `SECURITY.md`, not the non-existent
  `.github/SECURITY.md`.
- Added: a scheduled `composer audit` workflow, separate from the `prefer-lowest` test matrix so
  old dev versions do not create false alarms. `composer.json` now follows the Laravel package
  skeleton's `minimum-stability: stable` (with `prefer-stable: true`) and declares the Composer
  schema.
- Added: fluent getters for every plugin option, matching Filament's panel-plugin guide so
  per-panel configuration can be read through `MobileBottomNav::get()`.
- Added: a dedicated Filament 4 CI lane. The existing matrix resolves 5.x from the
  `^4.0 || ^5.0` constraint, so both majors are now verified explicitly. Tests and PHPStan pass on
  Filament 4.17.4 and 5.12.4, and the Alpine `sidebar` store and the two CSS selectors the view
  depends on exist in both.
- Changed: the inline `<style>` block is wrapped in `@once`, avoiding duplicate CSS when the render
  hook fires more than once. The no-op `FilamentAsset::register([], ...)` call was removed; the bar
  ships no compiled assets.
- Hardened: badge colours are validated before interpolation into a CSS custom property, and
  `javascript:`, `vbscript:` and `data:` URLs are dropped at render time. `getUrl()` and
  `getBadgeColor()` still return the raw values, so existing integrations are unchanged.
- Changed: Dependabot no longer requests a missing `dependencies` label, caps open PRs at five, and
  ignores major `orchestra/testbench` updates to match the deliberate PHP 8.2 / Laravel 11-12 dev
  matrix.
- Changed: `SECURITY.md` now documents supported versions and private vulnerability reporting.
- Added: a pointer to
  [`filament-mobile-preset`](https://github.com/hammadzafar05/filament-mobile-preset), which
  bundles this plugin with mobile-first defaults for the rest of the panel.
- Fixed: `* text=auto eol=lf` in `.gitattributes`, so Windows clones stop reporting Pint
  `line_ending` failures on files that are already clean in the repository.

## v1.4.0 - 2026-07-28

- Added: `->hideSidebarToggle()`, which hides Filament's redundant topbar hamburger while the
  bottom navigation bar is on screen, since the bar's own "More" button already opens the sidebar.
  Only applied when the bar actually rendered and the "More" button is enabled, so the sidebar
  always stays reachable. Opt out with `->hideSidebarToggle(false)`, which is needed if you run
  `->moreButton(false)`.
- Bumped `actions/checkout` from 7.0.0 to 7.0.1
  ([#7](https://github.com/hammadzafar05/mobile-bottom-nav/pull/7)).

**Full Changelog**: https://github.com/hammadzafar05/mobile-bottom-nav/compare/v1.3.1...v1.4.0

## v1.3.1 - 2026-07-16

**Full Changelog**: https://github.com/hammadzafar05/mobile-bottom-nav/compare/v1.3...v1.3.1

## 1.3.0 - 2026-07-11

- Fixed: auto-discovery mode (`extractFromNavigation()`, used when `->items()` is not called)
  previously re-sorted all navigation items globally by their raw `navigationSort` value, ignoring
  which navigation group each item belonged to. Since `navigationSort` is only meaningful *within* a
  group, this could surface an unrelated page ahead of a consuming app's actual primary navigation.
  The bottom nav now follows the exact order Filament's own sidebar renders (group order, then
  sort order within each group), matching what a user would see scanning the real sidebar top to
  bottom.

## 1.0.2 - 2026-02-24

- Rewrote README for clarity — removed unnecessary custom theme and `@source` setup instructions (plugin uses inline CSS, not Tailwind utility classes)
- Added light and dark mode screenshots
- Updated description to reflect Filament v4 and v5 support

## 1.0.1 - 2025-XX-XX

- Added support for Filament v4

## 1.0.0 - 2025-XX-XX

- Initial release

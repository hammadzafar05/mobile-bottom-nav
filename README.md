# Mobile Bottom Navigation for Filament

[![Latest Version on Packagist](https://img.shields.io/packagist/v/hammadzafar05/mobile-bottom-nav.svg?style=flat-square)](https://packagist.org/packages/hammadzafar05/mobile-bottom-nav)
[![GitHub Tests Action Status](https://img.shields.io/github/actions/workflow/status/hammadzafar05/mobile-bottom-nav/run-tests.yml?label=tests&style=flat-square)](https://github.com/hammadzafar05/mobile-bottom-nav/actions?query=workflow%3Arun-tests+branch%3Amain)
[![Total Downloads](https://img.shields.io/packagist/dt/hammadzafar05/mobile-bottom-nav.svg?style=flat-square)](https://packagist.org/packages/hammadzafar05/mobile-bottom-nav)

A thumb-friendly mobile bottom navigation bar for Filament panels. Automatically extracts items from your Filament navigation and renders a fixed bottom bar on mobile viewports — with full support for dark mode, safe-area insets, badges, and sidebar integration.

**Supports Filament v4 and v5.**

## Screenshots

#### Light Mode
![Light Mode](art/screenshot-light.png)

#### Dark Mode
![Dark Mode](art/screenshot-dark.png)

## Installation

```bash
composer require hammadzafar05/mobile-bottom-nav
```

That's it. No custom theme or additional CSS configuration is required.

> **Filament 4.13.3+ or 5.8.3+ is recommended.** Earlier releases in both majors are covered by
> [published advisories](https://github.com/filamentphp/filament/security/advisories), including an
> unauthenticated temporary file upload on auth pages (CVE-2026-48500) and a series of multi-factor
> authentication weaknesses. Four further advisories landed after 4.11.5 / 5.6.5; 4.13.3 / 5.8.3 is
> the first release in each major that covers all of them. This plugin works with any 4.x or 5.x,
> so the constraint stays `^4.0 || ^5.0` — which framework patch level you run is your application's
> decision. `composer audit` will tell you where you stand.

## Usage

Register the plugin in your panel provider:

```php
use Hammadzafar05\MobileBottomNav\MobileBottomNav;

public function panel(Panel $panel): Panel
{
    return $panel
        ->plugins([
            MobileBottomNav::make(),
        ]);
}
```

The plugin automatically extracts your top navigation items and displays them in a bottom bar on mobile screens. On desktop, it stays hidden.

## Configuration

All configuration is optional and done via a fluent API.

### Navigation Limit & More Button

By default, the plugin shows 2 navigation items + a "More" button that opens the sidebar. You can adjust the total number of slots:

```php
MobileBottomNav::make()
    ->fromNavigation(5)     // 4 nav items + 1 More button
```

To disable the "More" button entirely:

```php
MobileBottomNav::make()
    ->fromNavigation(4)     // 4 nav items, no More button
    ->moreButton(false)
```

### Sidebar Toggle

While the bottom bar is on screen, its "More" button already opens the sidebar, so Filament's own topbar hamburger is redundant — the plugin hides it below `1024px` by default. It is only hidden when the bar actually rendered *and* the "More" button is enabled, so the sidebar always stays reachable.

If you disable the "More" button, keep the hamburger:

```php
MobileBottomNav::make()
    ->moreButton(false)
    ->hideSidebarToggle(false)
```

Hiding the hamburger is the one place this plugin reaches beyond the bar itself. If you want the rest of the panel to match (tables that stack instead of scrolling sideways, action buttons within thumb reach, modals that open as slide-overs), [`filament-mobile-preset`](https://github.com/hammadzafar05/filament-mobile-preset) bundles this plugin together with defaults for those.

### Custom Items

Provide your own items instead of extracting from the navigation registry:

```php
use Hammadzafar05\MobileBottomNav\MobileBottomNav;
use Hammadzafar05\MobileBottomNav\MobileBottomNavItem;

MobileBottomNav::make()
    ->items([
        MobileBottomNavItem::make('Home')
            ->icon('heroicon-o-home')
            ->activeIcon('heroicon-s-home')
            ->url('/admin')
            ->isActive(fn () => request()->is('admin')),
        MobileBottomNavItem::make('Inbox')
            ->icon('heroicon-o-inbox')
            ->url('/admin/inbox')
            ->badge(5, 'danger'),
        MobileBottomNavItem::make('Profile')
            ->icon('heroicon-o-user')
            ->url('/admin/profile'),
    ])
```

### Conditional Visibility

Items support conditional visibility:

```php
MobileBottomNavItem::make('Admin')
    ->icon('heroicon-o-shield-check')
    ->url('/admin/settings')
    ->visible(fn () => auth()->user()?->isAdmin())
```

### All Options

| Method | Default | Description |
|--------|---------|-------------|
| `fromNavigation(int $limit)` | `3` | Total number of bottom bar slots (includes the "More" button if enabled) |
| `items(array $items)` | `null` | Provide custom `MobileBottomNavItem` instances (disables auto-extraction) |
| `moreButton(bool $enabled)` | `true` | Show/hide the "More" button that opens the sidebar |
| `moreButtonLabel(string $label)` | `'More'` (translatable) | Customize the "More" button label |
| `hideSidebarToggle(bool $condition)` | `true` | Hide Filament's topbar sidebar toggle on mobile while the bottom bar is visible (only applied when the "More" button is enabled) |
| `renderHook(string $hook)` | `PanelsRenderHook::BODY_END` | Change which Filament render hook is used |

### Publishing Views

If you need to customize the Blade template:

```bash
php artisan vendor:publish --tag="mobile-bottom-nav-views"
```

## Testing

```bash
composer test
```

## Related

This bar fixes navigation, and deliberately nothing else. On a phone your tables still scroll sideways, action buttons still sit at the far edge of the screen, and modals still open as centred dialogs.

[`filament-mobile-preset`](https://github.com/hammadzafar05/filament-mobile-preset) bundles this plugin together with defaults for those, for panels that want the whole thing to feel mobile-first. Same author, same no-build-step approach.

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

## Contributing

Please see [CONTRIBUTING](.github/CONTRIBUTING.md) for details.

## Security Vulnerabilities

Please review [our security policy](SECURITY.md) on how to report security vulnerabilities.

## Credits

- [Hammad Zafar](https://github.com/hammadzafar05)
- [All Contributors](../../contributors)

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.

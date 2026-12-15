---
title: Blazorise 2.4.5 - SVG Charts and Material Improvements
description: Blazorise 2.4.5 fixes SVG Charts axis and styling issues, improves Material dropdown animations, and resolves several Material component bugs.
permalink: /news/release-notes/245
canonical: /news/release-notes/245
image-url: img/v245.jpg
image-title: Blazorise 2.4.5 - SVG Charts and Material Improvements
author-name: Mladen Macanović
author-image: /assets/img/authors/mladen.png
category: News
posted-on: 2026-12-15
read-time: 2 min
---

# Blazorise 2.4.5 - SVG Charts and Material Improvements

Blazorise **2.4.5** is another maintenance update for the 2.4 release, with fixes and improvements across SVG Charts and the Material provider.

As with previous maintenance releases, these changes come from issues reported by developers using Blazorise in their applications. We recommend updating to the latest version for better stability and more consistent component behavior.

## Highlights

### SVG Charts Fixes

This release fixes two issues affecting **SVG Charts**.

The first involved axis tick calculations in `SvgBarChart` and `SvgColumnChart`. When setting a maximum axis value, an additional tick could sometimes appear beyond the configured limit. This has been corrected so the axis respects the specified maximum.

We also fixed an issue with custom CSS classes introduced in the previous release. When using `Class` to style chart series and annotations, custom styling could disappear after the chart was rendered again, for example when updating data, changing a date range, or toggling series visibility.

Custom styles are now preserved across chart updates, making it more reliable to control chart appearance through CSS.

### Material Dropdown Animation Improvements

We improved how **Dropdown** and **BarDropdown** menus open and close in the Material provider.

Previously, menus used a scaling animation that could make items appear crowded together before reaching their final positions.

The new animation reveals the menu while keeping its items in place, with a small fade-in effect for each item. It also handles menus that open above their trigger when there isn't enough space below.

BarDropdown uses the same behavior for floating menus, while inline and nested menus have animations better suited to their layouts.

The result is a smoother and more natural menu experience.

### Material Component Fixes

Several smaller issues in the Material provider have also been resolved.

Autocomplete now correctly displays its clear button and applies validation border colors for error, warning, and success states.

We also fixed Card background styling so rounded corners are preserved when using background colors on card headers and bodies.

These changes bring Material component behavior closer to the other Blazorise providers.

---

Blazorise 2.4.5 is a small update, but it fixes several issues that could affect the appearance and behavior of applications using SVG Charts and Material.

## Full Changelog

All changes included in **2.4.5**:

- [#6920](https://github.com/Megabit/Blazorise/issues/6920) SvgBarChart: setting the Max value sometimes adds a tick after the maximum
- [#6921](https://github.com/Megabit/Blazorise/issues/6921) Material background not rounded on a Card
- [#6924](https://github.com/Megabit/Blazorise/issues/6924) Material Autocomplete doesn't show clear button
- [#6930](https://github.com/Megabit/Blazorise/pull/6930) Material: fix the validation border on single-select Autocomplete
- [#6932](https://github.com/Megabit/Blazorise/pull/6932) Material: improve Dropdown and BarDropdown animations
- [#6928](https://github.com/Megabit/Blazorise/issues/6928) SVG Charts custom styling disappears on re-rendering

## Upgrading

Blazorise **2.4.5** is a recommended maintenance update for applications already running Blazorise 2.4.

Simply update your Blazorise NuGet packages to version **2.4.5**. No migration steps or breaking changes are required.

If you encounter any issues after upgrading, please report them through our GitHub issue tracker.

## Thank you & commercial support

Thank you to everyone who reported issues and helped us improve the framework. Your feedback helps us find and fix problems that appear in real applications.

For commercial licensing and support:  
[Blazorise Commercial](pricing "Link to Blazorise Commercial")

Your support helps us continue developing and maintaining Blazorise.
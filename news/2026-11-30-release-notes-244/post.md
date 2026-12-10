---
title: Blazorise 2.4.4 - Report Designer Translations and SVG Charts Customization
description: Blazorise 2.4.4 completes Report Designer translations, adds Class and Style support to SVG Charts, and fixes Gantt, NumericPicker, Slider, and DataGrid issues.
permalink: /news/release-notes/244
canonical: /news/release-notes/244
image-url: img/v244.jpg
image-title: Blazorise 2.4.4 - Report Designer Translations and SVG Charts Customization
author-name: Mladen Macanović
author-image: /assets/img/authors/mladen.png
category: News
posted-on: 2026-11-30
read-time: 2 min
---

# Blazorise 2.4.4 - Report Designer Translations and SVG Charts Customization

Blazorise **2.4.4** is our latest maintenance release in the 2.4 series, bringing a mix of bug fixes, usability improvements, and new customization options.

As with our previous maintenance releases, these changes are based on feedback from developers using Blazorise in their applications. We recommend updating to the latest version for a more stable and consistent experience.

## Highlights

### Report Designer Translations Completed

The **Report Designer** had some missing translations, which meant parts of the interface could still appear in English even when another language was selected.

We reviewed the translations, corrected wording that did not fit the Report Designer, and filled in the missing entries across all supported languages. This includes updated French translations and ensures the designer uses more consistent labels throughout its interface.

### More Customization for SVG Charts

We've added support for `Class` and `Style` parameters to **SVG Charts components**, including series such as `SvgLineSeries`.

This makes it easier to apply your own CSS classes and inline styles, and to keep chart styling separate from application logic. Developers who use CSS or SCSS to control their application's appearance now have more flexibility when customizing SVG Charts.

### Other Component Fixes

This update also includes a few fixes for common workflows. **Gantt** now has additional hooks for formatting the grouped month header and toolbar date range. **NumericPicker** no longer stops working in the reported case where it appears inside a lazy-loaded Modal on the same page as CodeEditor.

For **FluentUI2**, Slider now updates its visual position when its value is changed from code. We also fixed **DataGrid** editing so pressing Enter to select an Autocomplete item does not submit the form when `SubmitFormOnEnter` is disabled.

---

Blazorise 2.4.4 is a small update, but it makes the Report Designer more consistent across languages and gives SVG Charts users more control over styling.

## Full Changelog

All changes included in **2.4.4**:

- [#6903](https://github.com/Megabit/Blazorise/issues/6903) Gantt missing hooks for display formats
- [#6901](https://github.com/Megabit/Blazorise/issues/6901) Modal with lazy loading on the same page as CodeEditor breaks NumericPicker
- [#6911](https://github.com/Megabit/Blazorise/pull/6911) Reporting: complete Report Designer translations across all languages
- [#6912](https://github.com/Megabit/Blazorise/pull/6912) Slider: fix updates for FluentUI2 provider
- [#6900](https://github.com/Megabit/Blazorise/pull/6900) DataGrid: prevent unintended Enter submissions when SubmitFormOnEnter is disabled
- [#6899](https://github.com/Megabit/Blazorise/issues/6899) Add Class and Style support to SVG Charts components

## Upgrading

Blazorise **2.4.4** is a recommended maintenance update for applications running Blazorise 2.4.

Update your Blazorise NuGet packages to version **2.4.4**. No additional migration steps are required for these fixes.

If you find a regression or unexpected behavior after upgrading, please report it through our GitHub issue tracker.

## Thank you & commercial support

Thank you to everyone who reported issues, suggested changes, and helped improve this release. Your feedback helps us make Blazorise better with each update.

For commercial licensing and support:  
[Blazorise Commercial](pricing "Link to Blazorise Commercial")

Your support helps us continue developing and maintaining Blazorise.
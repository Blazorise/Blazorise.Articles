---
title: Announcing Blazorise 2.5 - Bura
description: Blazorise 2.5 focuses on improving existing components, replacing older dependencies, refreshing UI providers, and making everyday interactions more reliable.
permalink: /news/release-notes/250
canonical: /news/release-notes/250
image-url: img/v250.jpg
image-title: Announcing Blazorise 2.5 - Bura
author-name: Mladen Macanović
author-image: /assets/img/authors/mladen.png
category: News
posted-on: 2026-12-14
read-time: 12 min
pinned: true
---

# Blazorise 2.5 - Release Notes

Some text here

{% youtube lN_MSyrq6-U %}

## Key Blazorise 2.5 Highlights

Here are the changes that best represent this release:

- **Theming**: heme Sharing Across Render Modes

## Upgrading from 2.4.x to 2.5

Update all **Blazorise.*** package references to **2.5**.

```cs
<PackageVersion Include="Blazorise" Version="2.4.*" />
<PackageVersion Include="Blazorise.Bootstrap5" Version="2.4.*" />
```

Change them to:

```cs
<PackageVersion Include="Blazorise" Version="2.5.0" />
<PackageVersion Include="Blazorise.Bootstrap5" Version="2.5.0" />
```

### Bootstrap 6 Provider (Experimental)

Bootstrap 6 brings significant changes to how components are styled and how they interact with the browser. We wanted to give Blazorise developers an opportunity to explore these changes early, without having to rewrite their existing applications or learn a different component API.

The new experimental Bootstrap 6 provider takes advantage of native Bootstrap components, CSS variables, and modern browser capabilities while keeping the familiar Blazorise API.

One particularly interesting change is the use of the native HTML `dialog` element for components such as Modal and Offcanvas. Instead of implementing much of the focus management and layering ourselves, we can now rely on capabilities already provided by the browser. Blazorise remains responsible for managing component state, events, and cancellation.

This is also in line with our ongoing effort to rely more on native browser capabilities wherever it makes sense, reducing the amount of custom logic we need to maintain.

The provider currently targets **Bootstrap 6 Alpha 2** and will continue to evolve alongside Bootstrap itself. As both are still under development, we consider the provider experimental for now.

### Reduced Motion

Until now, animation behavior in Blazorise could vary between CSS providers, particularly when users had reduced motion enabled in their browser or operating system.

Rather than leaving this behavior entirely up to the underlying CSS framework, we wanted to make it an explicit and consistent part of the Blazorise configuration.

The new `ReducedMotion` option gives developers control over whether applications respect the user's system preference, always reduce motion, or continue using normal animations regardless of the system preference.

This is an important accessibility improvement for users who experience discomfort or distraction from animations. It also allows developers to define a consistent animation policy across their entire application, regardless of the CSS provider they use.

The default value is `ReducedMotionMode.Never`, preserving the existing animation behavior and avoiding unexpected visual changes when upgrading.

### Divider Improvements

One of our ongoing goals is to make Blazorise components feel as natural as possible within each supported CSS framework.

Previously, Divider styling was shared across all providers. While this simplified the implementation, it also limited how closely the component could follow the visual conventions of each framework.

We have now moved Divider styling into the individual providers, giving each one control over its appearance, colors, spacing, and typography.

Although this is a relatively small change, it helps make applications feel more visually consistent. Sharing a common component API does not necessarily mean that every provider should render components in exactly the same way.

### Theme Sharing Across Render Modes

Managing themes in Blazor Web Apps is now easier, especially when working with different render modes.

Previously, applications often needed to wrap each interactive root in a separate `ThemeProvider` to make theme settings available. With the new `AddBlazoriseTheme` registration, themes can now be shared across render mode boundaries, reducing setup and keeping the appearance consistent throughout the application.

`ThemeProvider` can also use the registered theme without requiring an explicit `Theme` parameter. When theme settings change, calling `ThemeHasChanged()` updates subscribed components automatically.

This makes it easier to manage application-wide themes without repeating configuration across different parts of your Blazor application.

### FilePicker File Binding Improvements

FilePicker now supports two-way file binding through `@bind-Files`, making it easier to manage attachments in forms where users need to return and continue working later.

Previously, FilePicker was mainly focused on selecting new files. Now applications can also preload existing attachments, so users can reopen a form and see files they previously added. The bound list stays in sync as files are selected, removed, or cleared.

Preloaded files can contain just metadata for files already stored on the server, or include their content through `Data` or `StreamFactory`. This also makes it possible to restore locally cached files and upload them later, which is useful for drafts and workflows where users don't submit everything at once.

For larger files, `StreamFactory` allows content to be read in chunks and provides a fresh stream for each upload attempt, without keeping the entire file in memory.

Applications remain responsible for storing and restoring files, but FilePicker now handles the UI and binding needed to make these workflows much easier to build.

### DataGrid Loading Improvements

**DataGrid** now gives you more control over how loading is displayed, making it easier to keep the interface clear while data is being fetched or refreshed.

With the new `LoadingDisplayMode` parameter, you can choose between three behaviors. **Overlay** keeps existing rows and pagination visible behind a translucent loading layer, **Replace** displays loading content instead of the rows, and **None** disables the loading indicator entirely.

Both Overlay and Replace automatically show a compact, localized spinner when no custom `LoadingTemplate` is provided. If you already use a custom loading template, DataGrid now centers it automatically.

The default behavior remains unchanged, so existing applications continue to work as before. Updated documentation and examples show how to use the new loading options.

### DataGrid Named Column Aggregates

**DataGrid** now supports aggregates for calculated columns, making it easier to display totals and summaries even when a column isn't directly bound to a data field.

Previously, aggregates relied on field names, which made it difficult to summarize calculated columns or show different aggregates for columns using the same field.

With the new `Name` parameter on columns and `ColumnName` on aggregates, you can now target a specific column directly. This allows you to display different summaries for the same underlying data or calculate totals for columns that use custom templates and calculated values.

Named columns take priority when matching aggregates, while existing field-based aggregates continue to work as before. No changes are required for applications using the current approach.

### DataGrid Accessibility Improvements

**DataGrid** is now easier to use with a keyboard or screen reader, with improvements to sorting, pagination, and visual feedback across supported UI providers.

Users can now **sort columns and navigate between pages using the keyboard**, without relying on a mouse. Screen readers also receive clearer information about the current sort direction and pagination controls, making it easier to understand and navigate the data.

We improved hover and focus states so users can more easily see which elements they're interacting with. Page selectors now include localized labels, making pagination more accessible across different languages.

Alongside these changes, we fixed pager alignment and refined pagination styling in **FluentUI2** and **AntDesign**, keeping the experience more consistent across providers.

### DataGrid Deferred Filtering

**DataGrid** now supports **deferred filtering**, giving users more control over when filters are applied.

Previously, changing a filter would immediately refresh the results. This could lead to unnecessary data requests, especially when users needed to configure filters across several columns.

With deferred filtering, users can adjust multiple filters first and then apply them all at once. This keeps the displayed data unchanged while filters are being configured, making the experience smoother and reducing unnecessary server requests.

To enable it, set `FilterApplyMode="DataGridFilterApplyMode.Deferred"` and call `ApplyFilters()` from your own button when the user is ready. Both filter rows and filter menus are supported.

The existing immediate filtering behavior remains the default, so current applications continue to work without changes.

### DataGrid Date Comparison Improvements

**DataGrid** now gives you more control over how date and time values are compared when filtering, sorting, and grouping.

Previously, these operations used the full date and time value. This could make common scenarios difficult, such as filtering all records from a particular day or grouping records by date when their timestamps were different.

With the new `DateComparisonMode.DateOnly` option, DataGrid can compare just the calendar date while keeping the original timestamps unchanged. Users can filter entire days or date ranges, group records by day, and sort dates without considering the time.

Each operation can be configured independently through `FilterComparisonMode`, `SortComparisonMode`, and `GroupComparisonMode`. For example, you can group records by day while still sorting them by their full timestamp.

All three options default to `DateTime`, so existing applications continue to behave as before.

### Bar Theming Improvements

Customizing Bar colors is now more flexible, with new theming support for both horizontal and vertical navigation.

Previously, Bar theming was mainly focused on vertical layouts. With the new `ThemeBarOptions.ColorScope` option, you can choose whether custom colors apply to horizontal bars, vertical bars, or both. This makes it easier to keep navigation consistent across top menus, sidebars, and other application layouts.

Theming now covers backgrounds, hover and active states, brand elements, and dropdown menus. The `ThemeContrast` option also lets you choose between light and dark color palettes, helping maintain readable navigation across different themes.

We also improved Material Bar theming in both orientations and fixed smaller visual issues in AntDesign and Material, including hover underline positioning and sidebar badge alignment.

### DragHandle Component

The new `DragHandle` component gives users a dedicated area for dragging items, making drag-and-drop interfaces easier to use when items contain buttons, inputs, or other interactive elements.

Previously, making an entire item draggable could interfere with normal interactions, especially when users wanted to select text, click a button, or edit a field. With `DragHandle`, dragging starts only from the designated handle, leaving the rest of the item fully interactive.

The drag cursor also appears only when hovering over an enabled handle, making it clearer where users can start dragging. Existing draggable items without handles continue to work as before.

This is especially useful for **sortable lists, cards, and form builders**, where dragging and interacting with item content need to work together.

### FileInput Localization

**FileInput** now provides a more consistent experience across languages and UI providers, making file uploads feel more natural in multilingual applications.

The browse button and default **“No file selected”** message now follow the application's selected language. When users switch languages, these labels update automatically without requiring the component to be recreated. Custom placeholders continue to work as before, and selected filenames are displayed once files are chosen.

We also improved **Tailwind FileInput styling** to better match other Blazorise input components. File inputs now use consistent heights, spacing, typography, and size options, fixing the extra height that could make them look out of place in forms and input groups.

These improvements also apply to **FilePicker**, which uses FileInput internally. The native file selection dialog itself continues to follow the browser or operating system's language.

### More Control Over Validation Styling

One of the things we wanted to improve with validation was to make its rendering behavior more explicit. Previously, inputs could display validation borders automatically, even when developers had not declared any visual feedback for that particular validation state.

While this was convenient, it also meant that Blazorise was making assumptions about how developers wanted their forms to look. Not every form needs a green border around every valid input, and sometimes highlighting only the fields that require attention is enough.

We believe we have found a good balance between convenience and explicit control. Inputs using data annotations or pattern validation now display validation borders based on the feedback components you declare. Adding `ValidationError` gives you error-only styling, while `ValidationWarning` and `ValidationSuccess` enable their respective visual states. An empty feedback component is enough if you only want the border without a message.

Custom `Validator` and `AsyncValidator` callbacks take a slightly different approach. Since developers explicitly assign a validation status through `e.Status`, we respect that decision and render the corresponding border.

The idea is to reduce implicit behavior without introducing unnecessary configuration. What you declare in your markup, or explicitly set in your validation logic, determines how the input is rendered.

**Upgrade note:** If your existing annotation- or pattern-based forms rely on automatic validation borders, add the corresponding feedback components to preserve their previous appearance. The validation rules and results remain unchanged.
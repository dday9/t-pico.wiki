# Themes and Palettes

T'Pico includes 20 color palettes, each supporting light and dark color schemes.

The framework uses modern CSS features such as OKLCH, `light-dark()`, and CSS custom properties to manage colors without Sass or JavaScript.

Each palette is distributed as a complete stylesheet, making it easy to change the appearance of a website without modifying its HTML or CSS.

## Color Palettes

T'Pico includes the following palettes:

- Amber
- Azure (default)
- Blue
- Cyan
- Fuchsia
- Green
- Grey
- Indigo
- Jade
- Lime
- Orange
- Pink
- Pumpkin
- Purple
- Red
- Sand
- Slate
- Violet
- Yellow
- Zinc

These palettes are based on the color system from Pico CSS v2.1.1, adapted to T'Pico's modern CSS architecture.

### Selecting a Palette

The default stylesheet uses Azure:

```html
<link rel="stylesheet" href="/css/t-pico.min.css">
```

To use a different palette, simply change the filename.

For example, Jade:

```html
<link rel="stylesheet" href="/css/t-pico.jade.min.css">
```

Or Pumpkin:

```html
<link rel="stylesheet" href="/css/t-pico.pumpkin.min.css">
```

All additional palette distributions follow the naming convention:

```text
t-pico.{palette}.min.css
```

Each distribution includes the entire framework and its selected palette. You do not need to include `t-pico.base.css` or any other stylesheets separately.

**Only load one T'Pico distribution at a time.** Loading multiple palettes simultaneously may cause unexpected color overrides.

## Light and Dark Themes

Every T'Pico palette supports both light and dark color schemes.

The framework uses the CSS `color-scheme` property together with `light-dark()` to select the appropriate colors.

### Automatic Theme

By default, T'Pico follows the user's operating system color preference.

No additional markup is required:

```html
<html lang="en">
```

When the operating system prefers a dark color scheme, T'Pico uses its dark theme. Otherwise, it uses the light theme.

You can also explicitly request automatic behavior:

```html
<html lang="en" data-theme="auto">
```

Both approaches allow T'Pico to follow the system preference.

### Light Theme

To force the light theme, set `data-theme="light"` on the root element:

```html
<html lang="en" data-theme="light">
```

The light theme remains active regardless of the user's operating system preference.

### Dark Theme

To force the dark theme:

```html
<html lang="en" data-theme="dark">
```

The dark theme remains active regardless of the system preference.

### Theme Selection Summary

| Configuration | Behavior |
|---|---|
| No `data-theme` attribute | Follows system preference |
| `data-theme="auto"` | Follows system preference |
| `data-theme="light"` | Always light |
| `data-theme="dark"` | Always dark |

Changing the color scheme does not require loading another CSS file.

T'Pico's default theme behavior is implemented entirely in CSS.

## How the Color System Works

T'Pico separates its color system into three concepts:

1. **Primitive colors** define reusable shades.
2. **Palette variables** select which shades represent the primary accent in each theme.
3. **Semantic colors** provide the final values used by elements and components.

This separation allows the framework to share the same component styles across every palette.

### 1. Primitive Colors

Primitive colors are defined using OKLCH and organized into color scales.

For example, the Azure scale provides variables such as:

```css
--t-pico-azure-250
--t-pico-azure-350
--t-pico-azure-550
--t-pico-azure-600
--t-pico-azure-650
```

Each shade represents a different point in the same color family.

The primitive color definitions are located in:

```text
src/tokens/colors/
```

The `src/tokens/colors.css` file imports the available color scales.

These values are reusable throughout the framework and are not tied to a particular component.

### 2. Palette Variables

Each palette maps primitive colors to the appropriate accent roles.

For example, the Azure palette defines variables similar to:

```css
@layer tokens {
	:root, :host {
		--t-pico-accent-primary-light: var(--t-pico-azure-550);
		--t-pico-accent-primary-dark: var(--t-pico-azure-350);
		--t-pico-accent-primary-background-light: var(--t-pico-azure-550);
		--t-pico-accent-primary-background-dark: var(--t-pico-azure-550);
		--t-pico-accent-primary-inverse-light: var(--t-pico-white);
		--t-pico-accent-primary-inverse-dark: var(--t-pico-white);
	}
}
```

The actual palette also defines hover colors, focus colors, underline colors, and text-selection colors.

Notice that the light and dark themes can use different shades of the same color.

This is important because colors that work well against light backgrounds do not necessarily provide sufficient contrast against dark backgrounds.

Different palettes may also require different foreground colors. For example, darker primary backgrounds may use white text, while lighter primary backgrounds may use black text.

These mappings are defined in:

```text
src/palettes/
```

### 3. Semantic Colors

Components do not need to know which palette is active.

Instead, they use semantic variables such as:

```css
--t-pico-background-color
--t-pico-color
--t-pico-primary
--t-pico-primary-background
--t-pico-primary-hover
--t-pico-primary-inverse
--t-pico-secondary
--t-pico-contrast
```

These values are defined in the theme system and, where appropriate, use `light-dark()` to select colors.

For example:

```css
--t-pico-primary: light-dark(
	var(--t-pico-accent-primary-light),
	var(--t-pico-accent-primary-dark)
);
```

When the light theme is active, the first value is selected. When the dark theme is active, the second value is selected.

This allows the same button, link, form control, or other component to work across all 20 palettes.

### Shared Colors

Not every color changes when selecting another palette.

T'Pico uses shared neutral colors for document backgrounds, text, borders, and many secondary interface elements.

The selected palette primarily controls the accent colors used for primary interactions and related visual states.

This maintains a consistent visual foundation while allowing each palette to have its own appearance.

## Customizing Colors

T'Pico exposes its colors through CSS custom properties using the `--t-pico-` prefix.

Developers can override these variables in their own stylesheets.

### Overriding a Semantic Color

For example, to customize the document background:

```css
:root {
	--t-pico-background-color: oklch(98% 0.01 250);
}
```

This applies the specified background regardless of the currently selected color scheme.

When customizing colors that should differ between light and dark themes, use the CSS `light-dark()` function:

```css
:root {
	--t-pico-background-color: light-dark(
		oklch(98% 0.01 250),
		oklch(18% 0.01 250)
	);
}
```

This preserves automatic theme switching while providing custom colors.

### Overriding an Accent Color

You can also override the palette's accent assignments.

For example:

```css
:root {
	--t-pico-accent-primary-dark: var(--t-pico-violet-350);
	--t-pico-accent-primary-light: var(--t-pico-violet-550);
}
```

This changes the primary accent text color for each theme without modifying the rest of the selected palette.

However, changing only these two variables does not update every related color.

For a complete customization, you may also need to adjust the primary background, hover, inverse, focus, and underline variables.

Always verify text and interactive-element contrast after changing a palette.

### Where to Place Custom CSS

Create a separate stylesheet and load it after T'Pico:

```html
<link rel="stylesheet" href="/css/t-pico.min.css">
<link rel="stylesheet" href="/css/custom.css">
```

This allows application-specific styles to override the framework without modifying its distributed files.

For more information about customization, see [CSS Variables](CSS-Variables).

## Creating a Custom Palette

T'Pico's modular architecture also makes it possible to create additional palettes.

A custom palette should map existing primitive color tokens to the appropriate accent variables.

For example:

```css
@layer tokens {
	:root, :host {
		--t-pico-accent-primary-background-dark: var(--t-pico-violet-600);
		--t-pico-accent-primary-background-light: var(--t-pico-violet-600);
		--t-pico-accent-primary-dark: var(--t-pico-violet-350);
		--t-pico-accent-primary-hover-dark: var(--t-pico-violet-250);
		--t-pico-accent-primary-hover-light: var(--t-pico-violet-650);
		--t-pico-accent-primary-inverse-dark: var(--t-pico-white);
		--t-pico-accent-primary-inverse-light: var(--t-pico-white);
		--t-pico-accent-primary-light: var(--t-pico-violet-550);
	}
}
```

This is an abbreviated example. A complete palette must also supply the remaining accent variables used by the theme system.

The existing files in `src/palettes/` provide the best reference for creating a new palette.

### Palette Entry Points

T'Pico uses a shared base stylesheet so that each palette does not need to duplicate the framework's imports.

For example, the default `src/t-pico.css` contains:

```css
@import url("./t-pico.base.css");
@import url("./palettes/azure.css");
```

The Jade entry point uses:

```css
@import url("./t-pico.base.css");
@import url("./palettes/jade.css");
```

This architecture allows all palette distributions to share the same elements, components, and theme definitions.

The order of these imports is intentional. The base establishes the cascade layer order, and the palette then supplies its accent assignments.

Custom palettes should follow the same structure.

See [Development](Development) for information about generating and compiling palette distributions.

## Accessibility Considerations

Color selection can have a significant impact on accessibility.

T'Pico's palettes are designed around appropriate contrast and consistent interactive states, but developers should still evaluate their specific use cases.

Keep the following considerations in mind:

- Text should maintain sufficient contrast against its background.
- Interactive elements should remain distinguishable in both light and dark themes.
- Focus indicators should remain visible.
- Color should not be the only method used to communicate meaning.
- Custom palette changes should be tested in both themes.
- Forced-colors and high-contrast environments should be considered.

T'Pico aims to provide accessible defaults, but it cannot guarantee that every custom color combination or application design meets WCAG requirements.

## Next Steps

- [CSS Variables](CSS-Variables) - Learn about the framework's customization options.
- [Accessibility](Accessibility) - Understand accessibility considerations and visual states.
- [Browser Support](Browser-Support) - Review browser requirements and modern CSS support.
- [Development](Development) - Learn how palette files and distribution stylesheets are generated.
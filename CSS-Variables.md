# CSS Variables

T'Pico uses CSS custom properties to make its appearance customizable without Sass, utility classes, or modifications to the framework's source code.

All framework-specific variables use the `--t-pico-` prefix.

These variables control colors, typography, spacing, borders, shadows, form controls, and other visual properties.

Because T'Pico is built with modern CSS and cascade layers, developers can customize the framework using ordinary CSS.

## Getting Started

The recommended approach is to create a separate stylesheet for application-specific customizations.

Include it after T'Pico:

```html
<link rel="stylesheet" href="/css/t-pico.min.css">
<link rel="stylesheet" href="/css/custom.css">
```

In `custom.css`, override the variables you want to change:

```css
:root {
	--t-pico-border-radius: 0.5rem;
	--t-pico-spacing: 1.25rem;
}
```

These changes affect every element or component that uses the corresponding variables, unless a more local value takes precedence.

There is no need to rebuild T'Pico or modify its source files.

## Understanding the Variable System

T'Pico organizes its variables into three general categories.

| Category | Purpose | Example |
|---|---|---|
| Primitive tokens | Reusable design values | `--t-pico-azure-550` |
| Semantic variables | Colors and values assigned to specific purposes | `--t-pico-primary-background` |
| Component variables | Values used by particular elements or components | `--t-pico-card-background-color` |

Understanding these categories makes customization easier.

### Primitive Tokens

Primitive tokens define reusable values without necessarily associating them with a particular component.

For example:

```css
--t-pico-azure-550
--t-pico-jade-350
--t-pico-slate-900
--t-pico-white
--t-pico-black
```

T'Pico's color scales are defined using OKLCH.

These tokens are primarily used to construct the framework's palettes and semantic colors.

### Semantic Variables

Semantic variables describe how a color or other value is used.

For example:

```css
--t-pico-background-color
--t-pico-color
--t-pico-primary
--t-pico-primary-background
--t-pico-primary-inverse
```

These variables allow components to use the appropriate colors without depending on a particular palette.

For most application customizations, semantic variables are the best place to start.

### Component Variables

Some variables are associated with particular components.

For example:

```css
--t-pico-card-background-color
--t-pico-form-element-border-color
--t-pico-switch-background-color
```

These provide more targeted customization without changing unrelated parts of the framework.

However, some component variables are declared directly on the elements that use them. In those cases, they should be overridden on the corresponding elements rather than on `:root`.

## Typography

T'Pico provides variables for controlling fonts, font sizes, font weights, and line heights.

| Variable | Default |
|---|---|
| `--t-pico-font-family` | System sans-serif font stack |
| `--t-pico-font-family-sans-serif` | System sans-serif font stack |
| `--t-pico-font-family-monospace` | System monospace font stack |
| `--t-pico-font-size` | Responsive percentage |
| `--t-pico-font-weight` | `400` |
| `--t-pico-line-height` | `1.5` |
| `--t-pico-text-underline-offset` | `0.1rem` |
| `--t-pico-typography-spacing-vertical` | `1rem` |

### Changing the Font Family

To use a different font family:

```css
:root {
	--t-pico-font-family: Arial, Helvetica, sans-serif;
}
```

You can also supply a custom web font, provided it is loaded separately.

### Changing the Base Font Size

T'Pico uses responsive root font sizing.

The default values are:

| Viewport | Root font size |
|---|---|
| Below 576px | 100% |
| 576px and above | 106.25% |
| 768px and above | 112.5% |
| 1024px and above | 118.75% |
| 1280px and above | 125% |
| 1536px and above | 131.25% |

To replace this behavior with a fixed root font size:

```css
:root {
	--t-pico-font-size: 112.5%;
}
```

Because this override is in an unlayered author stylesheet, it takes precedence over the framework's layered declarations, including those inside media queries.

Alternatively, you can define your own responsive values using media queries.

### Changing Line Height

```css
:root {
	--t-pico-line-height: 1.6;
}
```

A larger line height can improve readability, particularly for longer paragraphs.

## Spacing

T'Pico uses a small set of shared spacing variables to maintain consistent proportions throughout the framework.

| Variable | Default | Purpose |
|---|---|---|
| `--t-pico-spacing` | `1rem` | General spacing |
| `--t-pico-block-spacing-horizontal` | `var(--t-pico-spacing)` | Horizontal spacing for blocks |
| `--t-pico-block-spacing-vertical` | `var(--t-pico-spacing)` | Vertical spacing for blocks |
| `--t-pico-typography-spacing-vertical` | `1rem` | Vertical spacing between text elements |
| `--t-pico-form-element-spacing-horizontal` | `1rem` | Horizontal form-control padding |
| `--t-pico-form-element-spacing-vertical` | `0.75rem` | Vertical form-control padding |

### Changing Global Spacing

```css
:root {
	--t-pico-spacing: 1.25rem;
}
```

This affects many elements and components, including cards, forms, navigation, and other layouts that reference the shared spacing token.

### Adjusting Form Control Padding

To make form controls more compact:

```css
:root {
	--t-pico-form-element-spacing-horizontal: 0.75rem;
	--t-pico-form-element-spacing-vertical: 0.5rem;
}
```

Unlike some form color variables, these spacing variables are declared globally and can be overridden on the root element.

## Borders and Focus Indicators

T'Pico exposes variables for border thickness, border radius, and focus indicators.

| Variable | Default | Purpose |
|---|---|---|
| `--t-pico-border-radius` | `0.25rem` | General corner radius |
| `--t-pico-border-width` | `0.0625rem` | General border width |
| `--t-pico-outline-width` | `0.125rem` | Focus indicator thickness |

### Changing Border Radius

For more rounded components:

```css
:root {
	--t-pico-border-radius: 0.75rem;
}
```

This affects elements that use the shared radius token, including buttons, form controls, and cards.

Some components intentionally use their own radius values, such as pill-shaped controls and switches.

### Customizing Focus Indicators

To increase the focus indicator thickness:

```css
:root {
	--t-pico-outline-width: 0.1875rem;
}
```

Focus indicators are an important accessibility feature.

Avoid removing them without providing an equally visible alternative.

## Colors

T'Pico separates document colors, primary accent colors, secondary colors, and contrast colors.

Many semantic color variables use `light-dark()` to provide different values for light and dark themes.

### Document Colors

| Variable | Purpose |
|---|---|
| `--t-pico-background-color` | Document background |
| `--t-pico-color` | Default text color |
| `--t-pico-muted-color` | Muted or secondary text |
| `--t-pico-muted-border-color` | Subtle borders |
| `--t-pico-text-selection-color` | Text selection background |

### Primary Colors

| Variable | Purpose |
|---|---|
| `--t-pico-primary` | Primary accent text |
| `--t-pico-primary-background` | Primary control background |
| `--t-pico-primary-border` | Primary control border |
| `--t-pico-primary-hover` | Hover accent text |
| `--t-pico-primary-hover-background` | Hover background |
| `--t-pico-primary-hover-border` | Hover border |
| `--t-pico-primary-inverse` | Foreground on primary backgrounds |
| `--t-pico-primary-focus` | Primary focus indicator |
| `--t-pico-primary-underline` | Primary link underline |
| `--t-pico-primary-hover-underline` | Hover underline |

T'Pico also provides corresponding `--t-pico-secondary-*` and `--t-pico-contrast-*` variables.

### Light and Dark Colors

To override a semantic color while preserving light and dark themes, use `light-dark()`.

For example:

```css
:root {
	--t-pico-background-color: light-dark(
		oklch(98% 0.01 250),
		oklch(18% 0.01 250)
	);
}
```

The first value is used in the light color scheme, and the second in the dark color scheme.

The active scheme is determined by the CSS `color-scheme` property, which T'Pico configures based on the system preference or the `data-theme` attribute.

For more information, see [Themes and Palettes](Themes-and-Palettes).

### Customizing the Primary Accent

T'Pico's palette files define variables for the light and dark accent colors.

For example:

```css
:root {
	--t-pico-accent-primary-dark: var(--t-pico-violet-350);
	--t-pico-accent-primary-light: var(--t-pico-violet-550);
}
```

The semantic `--t-pico-primary` variable automatically references the appropriate accent value.

However, this only changes the primary accent text color. It does not automatically replace every related background, border, hover, or focus color.

For more extensive palette customization, use the corresponding `--t-pico-accent-*` variables or create a custom palette.

## Forms

T'Pico exposes several variables for customizing native form controls.

| Variable | Purpose |
|---|---|
| `--t-pico-form-element-background-color` | Default control background |
| `--t-pico-form-element-border-color` | Default control border |
| `--t-pico-form-element-color` | Control text |
| `--t-pico-form-element-placeholder-color` | Placeholder text |
| `--t-pico-form-element-active-background-color` | Active control background |
| `--t-pico-form-element-active-border-color` | Active border |
| `--t-pico-form-element-focus-color` | Focus indicator |
| `--t-pico-form-element-disabled-opacity` | Disabled control opacity |

Additional variables control valid and invalid states.

These include:

```css
--t-pico-form-element-valid-border-color
--t-pico-form-element-valid-active-border-color
--t-pico-form-element-valid-focus-color

--t-pico-form-element-invalid-border-color
--t-pico-form-element-invalid-active-border-color
--t-pico-form-element-invalid-focus-color
```

### Customizing Form Controls

Some form color variables are declared directly on `input`, `select`, and `textarea` elements.

Therefore, overriding them only on `:root` may not produce the expected result.

Instead, target the corresponding elements:

```css
:where(input, select, textarea) {
	--t-pico-form-element-background-color: light-dark(
		oklch(98% 0.005 250),
		oklch(22% 0.01 250)
	);
	--t-pico-form-element-border-color: light-dark(
		oklch(80% 0.01 250),
		oklch(40% 0.01 250)
	);
}
```

This changes the form-control colors while retaining their existing interaction behavior.

### Customizing a Single Form Control

You can also target a particular control using an application-specific selector:

```css
input[name="email"] {
	--t-pico-form-element-border-color: var(--t-pico-primary);
}
```

This affects only the matching input.

T'Pico does not prohibit application-specific classes or selectors. It simply doesn't require them for its default styling.

## Component Variables

T'Pico also provides variables for individual components.

### Cards

The card component uses:

| Variable | Purpose |
|---|---|
| `--t-pico-card-background-color` | Card background |
| `--t-pico-card-border-color` | Header and footer separator borders |
| `--t-pico-card-box-shadow` | Card shadow |
| `--t-pico-card-sectioning-background-color` | Header and footer backgrounds |

For example:

```css
article {
	--t-pico-card-background-color: var(--t-pico-background-color);
	--t-pico-card-box-shadow: none;
}
```

These overrides apply to article-based cards.

### Switches

Switches provide variables such as:

```css
--t-pico-switch-background-color
--t-pico-switch-checked-background-color
--t-pico-switch-color
--t-pico-switch-thumb-box-shadow
```

To change their unchecked and checked background colors:

```css
input[type="checkbox"][role="switch"] {
	--t-pico-switch-background-color: var(--t-pico-slate-350);
	--t-pico-switch-checked-background-color: var(--t-pico-primary-background);
}
```

### Dropdowns

Dropdown components expose variables for the trigger and popover:

```css
--t-pico-dropdown-trigger-background-color
--t-pico-dropdown-trigger-border-color
--t-pico-dropdown-trigger-color
--t-pico-dropdown-background-color
--t-pico-dropdown-hover-background-color
```

For example:

```css
ul[popover] {
	--t-pico-dropdown-background-color: var(--t-pico-background-color);
	--t-pico-dropdown-hover-background-color: var(--t-pico-muted-border-color);
}
```

### Modals

Modals and offcanvas panels share overlay variables:

```css
--t-pico-modal-overlay-backdrop-filter
--t-pico-modal-overlay-background-color
```

For example, to disable the backdrop blur:

```css
dialog {
	--t-pico-modal-overlay-backdrop-filter: none;
}
```

These component variables are examples rather than a complete inventory. Individual source files provide the full definitions.

## Shadows

T'Pico includes shared shadow variables:

| Variable | Purpose |
|---|---|
| `--t-pico-shadow-color` | Base color used to construct shadows |
| `--t-pico-box-shadow` | General shadow definition |
| `--t-pico-button-box-shadow` | Optional button shadow |
| `--t-pico-button-hover-box-shadow` | Optional button hover shadow |

Not every component applies the global shadow directly. Some components provide their own local shadow variables.

For example, to remove card shadows:

```css
article {
	--t-pico-card-box-shadow: none;
}
```

This is preferable to disabling every shadow throughout the framework when only cards need to change.

## Transitions

T'Pico uses a shared transition token:

```css
--t-pico-transition: 0.2s ease-in-out;
```

This controls transitions in many elements and components.

To make transitions faster:

```css
:root {
	--t-pico-transition: 0.1s ease-in-out;
}
```

To remove transitions that use this token:

```css
:root {
	--t-pico-transition: 0s;
}
```

Not every animation is governed by this variable. Some components use their own transition definitions.

T'Pico also respects reduced-motion preferences where implemented. Application-level animation behavior should be evaluated separately.

## Understanding Cascade Layers

T'Pico organizes its styles into six cascade layers:

```css
@layer reset, tokens, themes, core, elements, components;
```

These layers help control how framework styles interact.

For normal author declarations, styles outside a cascade layer take precedence over declarations inside named layers.

This means an application stylesheet can override T'Pico's variables without requiring high-specificity selectors.

For example:

```css
:root {
	--t-pico-border-radius: 0.75rem;
}
```

However, cascade layers do not change how custom property inheritance works.

If T'Pico defines a variable directly on an element, that element's declaration takes precedence over an inherited value from its ancestor.

For this reason, variables defined locally on form controls, cards, switches, and other components should generally be overridden on those elements.

Also remember that a CSS custom property affects a component only when the component actually references that property.

## Complete Customization Example

The following example demonstrates several common customizations in one stylesheet:

```css
:root {
	--t-pico-border-radius: 0.5rem;
	--t-pico-font-family: Arial, Helvetica, sans-serif;
	--t-pico-line-height: 1.6;
	--t-pico-outline-width: 0.1875rem;
	--t-pico-spacing: 1.25rem;
	--t-pico-transition: 0.15s ease-in-out;
}

:where(input, select, textarea) {
	--t-pico-form-element-spacing-horizontal: 0.75rem;
	--t-pico-form-element-spacing-vertical: 0.5rem;
}

article {
	--t-pico-card-box-shadow: none;
}
```

This changes typography, spacing, borders, transitions, form-control padding, and card shadows without changing T'Pico's source files.

## Best Practices

When customizing T'Pico:

1. **Prefer semantic variables.** Use variables such as `--t-pico-primary` rather than modifying primitive color scales unnecessarily.
2. **Keep customizations separate.** Place application overrides in a separate stylesheet.
3. **Preserve theme compatibility.** Use `light-dark()` when a value should differ between color schemes.
4. **Consider variable scope.** Override component-local variables on their corresponding elements.
5. **Maintain accessibility.** Verify contrast, focus visibility, and readable typography after making changes.
6. **Avoid unnecessary overrides.** Change only the values that need customization.

T'Pico is intended to provide a useful visual foundation while remaining flexible enough for individual applications.

## Source Reference

The framework's source files are the authoritative reference for available variables.

Relevant directories and files include:

- [Core](https://github.com/dday9/t-pico/tree/main/src/core) - Global typography, spacing, and document defaults.
- [Tokens](https://github.com/dday9/t-pico/tree/main/src/tokens) - Primitive color definitions.
- [Themes](https://github.com/dday9/t-pico/tree/main/src/themes) - Semantic colors, theme selection, and shadows.
- [Palettes](https://github.com/dday9/t-pico/tree/main/src/palettes) - Accent assignments for each palette.
- [Elements](https://github.com/dday9/t-pico/tree/main/src/elements) - Native element styling and variables.
- [Components](https://github.com/dday9/t-pico/tree/main/src/components) - Component-specific styling and variables.

The variables documented here represent the most useful customization points, not an exhaustive listing of every internal variable.

## Next Steps

- [Themes and Palettes](Themes-and-Palettes) - Learn how T'Pico selects colors and manages light and dark themes.
- [Typography](Typography) - Explore text elements and their styling.
- [Forms](Forms) - Learn about form controls, validation, and interaction states.
- [Accessibility](Accessibility) - Understand accessibility considerations when customizing styles.
- [Development](Development) - Explore the source architecture and build process.
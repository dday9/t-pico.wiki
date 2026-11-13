# Development

T'Pico is a modern, classless CSS framework built from modular, standards-based CSS.

It is an independent rewrite of Pico CSS v2.1.1, preserving the original project's HTML-first philosophy while adopting modern CSS features and native browser capabilities.

The framework is designed to remain straightforward to maintain, customize, and extend.

Its development architecture emphasizes:

- Plain CSS without Sass or another CSS preprocessor.
- Small, purpose-specific source files.
- Explicit cascade layers.
- Semantic HTML selectors with low specificity.
- CSS custom properties for design tokens.
- OKLCH-based color palettes.
- Native browser interactions.
- A simple Lightning CSS build process.

This guide explains the source structure, architectural conventions, build process, and considerations for contributing to T'Pico.

## Requirements

Developing T'Pico requires:

- Node.js
- npm
- A code editor
- A modern web browser

The only declared development dependency is [Lightning CSS](https://lightningcss.dev/).

T'Pico does not require Sass, PostCSS, Webpack, or a JavaScript application framework.

The framework itself is entirely CSS.

Node.js is used only for development and building the distribution files.

## Getting the Source

Clone the repository:

```bash
git clone https://github.com/dday9/t-pico.git
```

Enter the project directory:

```bash
cd t-pico
```

Install the development dependencies:

```bash
npm install
```

This installs Lightning CSS and its dependencies.

The project is then ready for source modifications and builds.

## Project Structure

T'Pico separates its source into directories according to responsibility.

```text
t-pico/
|
|-- .github/
|-- dist/
|   |-- t-pico.min.css
|   |-- t-pico.amber.min.css
|   |-- t-pico.blue.min.css
|   |-- ...
|   `-- t-pico.zinc.min.css
|
|-- scripts/
|   `-- build-css.mjs
|
|-- src/
|   |-- components/
|   |-- core/
|   |-- elements/
|   |   `-- form/
|   |-- palettes/
|   |-- themes/
|   |-- tokens/
|   |   `-- colors/
|   |
|   |-- t-pico.base.css
|   |-- t-pico.css
|   |-- t-pico.amber.css
|   |-- t-pico.blue.css
|   |-- ...
|   `-- t-pico.zinc.css
|
|-- LICENSE.md
|-- package.json
`-- README.md
```

The source files are organized into six CSS cascade layers.

Each directory has a specific purpose.

### Core

```text
src/core/
```

Contains:

```text
accessibility.css
document.css
reset.css
root.css
typography.css
```

These files establish the framework's foundation.

Their responsibilities include resetting browser defaults, configuring root variables, styling the document, establishing typography, and supporting accessibility preferences.

For example, `root.css` defines shared spacing and typography values.

### Tokens

```text
src/tokens/
```

Contains primitive design tokens.

Color scales are stored in:

```text
src/tokens/colors/
```

Each color scale has its own CSS file.

Examples include:

```text
azure.css
jade.css
pumpkin.css
slate.css
zinc.css
```

The directory also contains `black-white.css` for shared black and white tokens.

The parent file:

```text
src/tokens/colors.css
```

imports these color scales.

Primitive colors use the `--t-pico-` prefix and are expressed using OKLCH.

### Themes

```text
src/themes/
```

Contains:

```text
color-scheme.css
colors.css
shadows.css
```

These files define the framework's theme-aware design values.

`color-scheme.css` manages automatic, light, and dark color schemes.

`colors.css` maps primitive and palette-specific colors to semantic variables such as:

```css
--t-pico-background-color
--t-pico-color
--t-pico-primary
--t-pico-muted-color
```

`shadows.css` defines shared shadow values.

### Elements

```text
src/elements/
```

Contains styles for native HTML elements.

Examples include:

```text
blockquote.css
button.css
code.css
h1.css
h2.css
image.css
link.css
menu.css
nav.css
progress.css
table.css
```

Form-related styles are organized into:

```text
src/elements/form/
```

This includes individual files for checkboxes, radio buttons, selects, textareas, validation, and other form controls.

Separating these styles makes it easier to locate and maintain the implementation of a particular HTML element.

### Components

```text
src/components/
```

Contains higher-level component styles:

```text
accordion.css
card.css
dropdown.css
group.css
loading.css
modal.css
navigation.css
offcanvas.css
switch.css
toolbar.css
```

These files style semantic HTML patterns rather than introducing custom component classes.

For example:

- Accordion uses `<details>` and `<summary>`.
- Card uses `<article>`.
- Modal uses `<dialog>`.
- Offcanvas uses `<dialog>` containing `<aside>`.
- Toolbar uses `<menu>`.

Some components also depend on the underlying element styles.

### Palettes

```text
src/palettes/
```

Contains palette-specific accent mappings.

Each file selects an accent color scale and maps its values to the shared accent tokens.

For example:

```text
azure.css
jade.css
pumpkin.css
```

These mappings are separate from the primitive color scales.

This allows every palette to use the same elements, components, and semantic color definitions.

## CSS Architecture

T'Pico uses CSS cascade layers to establish an explicit ordering of responsibilities.

The layer order is declared in:

```text
src/t-pico.base.css
```

```css
@layer reset, tokens, themes, core, elements, components;
```

Each source file places its rules in the appropriate layer.

### Layer Responsibilities

| Layer | Responsibility |
|---|---|
| `reset` | Browser resets and baseline normalization |
| `tokens` | Primitive colors and palette accent mappings |
| `themes` | Theme-aware semantic colors and shadows |
| `core` | Root defaults, document styles, typography, accessibility |
| `elements` | Native HTML element styling |
| `components` | Higher-level semantic component patterns |

For ordinary declarations, later layers have precedence over earlier layers.

This means component rules can intentionally override element styling without requiring unnecessarily specific selectors.

### Example: Elements

A file such as `src/elements/nav.css` uses:

```css
@layer elements {
	:where(nav) {
		align-items: center;
		display: flex;
		flex-wrap: wrap;
		justify-content: flex-start;
	}
}
```

### Example: Components

A file such as `src/components/card.css` uses:

```css
@layer components {
	:where(article) {
		background: var(--t-pico-card-background-color);
		border-radius: var(--t-pico-border-radius);
		box-shadow: var(--t-pico-card-box-shadow);
	}
}
```

This keeps each component's rules within their intended place in the cascade.

### Important Cascade Behavior

Unlayered author CSS normally takes precedence over layered author CSS for ordinary declarations, even when the layered selector is more specific.

For example, application CSS loaded after T'Pico can use:

```css
article {
	border: 1px solid var(--t-pico-muted-border-color);
}
```

This rule does not need a highly specific selector to override ordinary layered styles.

However, cascade behavior is reversed for competing `!important` declarations across layers.

Developers should avoid relying on `!important` when ordinary CSS or custom properties are sufficient.

### Custom Properties and Inheritance

The location of a custom property's declaration also matters.

For example, some component variables are declared directly on their corresponding elements.

A component-level declaration can override a value inherited from `:root`.

Consequently, application CSS may need to target the component itself:

```css
article {
	--t-pico-card-box-shadow: none;
}
```

This is preferable to assuming that every component variable can be overridden globally through `:root`.

See [CSS Variables](CSS-Variables) for additional information.

## Low-Specificity Selectors

T'Pico primarily uses `:where()` to keep CSS specificity low.

For example:

```css
:where(article) {
	/* Card styling */
}
```

The `:where()` pseudo-class has zero specificity.

This makes framework styling easier to override.

Other modern selectors are used when necessary.

### `:is()`

Combines related selectors:

```css
:where(nav > :is(a, [role="link"])) {
	/* Navigation styling */
}
```

### `:has()`

Identifies elements according to their relationships.

For example:

```css
:where(dialog:has(> aside)) {
	/* Offcanvas styling */
}
```

This allows T'Pico to distinguish an Offcanvas panel from an ordinary modal using semantic HTML structure.

### General Selector Guidelines

When extending T'Pico:

- Prefer native HTML elements.
- Use `:where()` to minimize specificity.
- Use `:is()` to group related selectors.
- Use `:has()` when a meaningful structural relationship is required.
- Avoid introducing classes or custom data attributes for ordinary framework behavior.
- Use ARIA attributes only when they accurately represent accessibility semantics.

The goal is to make the framework predictable without requiring developers to memorize a collection of utility classes.

## Source Entry Points

T'Pico uses a shared base stylesheet and palette-specific entry points.

### Base Stylesheet

```text
src/t-pico.base.css
```

This file imports the framework's core modules.

It begins by declaring the cascade layer order:

```css
@layer reset, tokens, themes, core, elements, components;
```

It then imports the reset, tokens, themes, core styles, elements, and components.

The base stylesheet does not select a complete accent palette on its own.

It is intended to be imported by a palette-specific entry point.

### Default Entry Point

```text
src/t-pico.css
```

The default entry point contains:

```css
@import url("./t-pico.base.css");
@import url("./palettes/azure.css");
```

Azure is the default palette.

### Alternative Entry Points

Alternative palettes use the same structure.

For example, `src/t-pico.jade.css` contains:

```css
@import url("./t-pico.base.css");
@import url("./palettes/jade.css");
```

Every entry point imports the complete framework and one palette's accent mappings.

The build process uses these entry points to generate the distribution stylesheets.

## Color Palette Architecture

T'Pico separates primitive color values from semantic color definitions.

This allows the same component styling to work with different accent palettes.

### Primitive Color Scales

Primitive values are defined in:

```text
src/tokens/colors/
```

For example, the Azure scale includes values such as:

```css
--t-pico-azure-550
--t-pico-azure-600
--t-pico-azure-650
```

These variables contain actual OKLCH colors.

Each scale provides multiple shades for use in light and dark themes.

### Palette Accent Mappings

Palette files select which primitive colors serve as the framework's accent colors.

For example, the Azure palette defines values such as:

```css
@layer tokens {
	:root, :host {
		--t-pico-accent-primary-light: var(--t-pico-azure-550);
		--t-pico-accent-primary-dark: var(--t-pico-azure-350);
		--t-pico-accent-primary-hover-light: var(--t-pico-azure-650);
		--t-pico-accent-primary-hover-dark: var(--t-pico-azure-250);
	}
}
```

This is an excerpt. A complete palette contains additional mappings for backgrounds, focus indicators, underlines, text selection, and other accent-related values.

### Semantic Colors

The theme layer then uses those accent mappings:

```css
@layer themes {
	:where(:root, :host) {
		--t-pico-primary: light-dark(
			var(--t-pico-accent-primary-light),
			var(--t-pico-accent-primary-dark)
		);
	}
}
```

Components reference semantic variables rather than directly referencing a specific palette.

This produces the following dependency structure:

```text
Primitive OKLCH color scale
            |
            v
Palette accent mappings
            |
            v
Theme-aware semantic variables
            |
            v
Elements and components
```

A component does not need separate implementations for Azure, Jade, Pumpkin, or another palette.

## Adding a New Color Palette

Adding a new palette involves creating its color definitions, accent mappings, and entry point.

The existing palettes provide examples to follow.

1. Add a new primitive color scale under `src/tokens/colors/` if one is required.
2. Import that scale from `src/tokens/colors.css`.
3. Create the accent mapping file under `src/palettes/`.
4. Create a corresponding entry point under `src/`.
5. Run the build script.
6. Test the generated stylesheet in both light and dark themes.

For example, a new palette named `forest` would use files such as:

```text
src/tokens/colors/forest.css
src/palettes/forest.css
src/t-pico.forest.css
```

Its entry point would contain:

```css
@import url("./t-pico.base.css");
@import url("./palettes/forest.css");
```

The new accent mappings should follow the structure of the existing palette files.

Include the complete set of required accent variables rather than defining only the primary color.

The build script automatically discovers entry points matching the supported naming convention.

It does not require the new palette name to be added to a separate hardcoded list.

### Palette Generation Note

The project's `package.json` also declares a `generate:palettes` command.

However, the source snapshot reviewed for this guide does not include the referenced `scripts/generate-palettes.mjs` file.

Consequently, the palette-generation command should not be relied upon until the missing script is restored or the package configuration is corrected.

The existing palette source files and entry points can still be maintained directly.

## Building T'Pico

T'Pico uses Lightning CSS for bundling and minification.

The build script is:

```text
scripts/build-css.mjs
```

To build the distribution files:

```bash
npm run build
```

This runs:

```bash
node scripts/build-css.mjs
```

### Build Process

The script:

1. Reads the top-level CSS entry points from `src/`.
2. Excludes `t-pico.base.css`.
3. Sorts the discovered entry points.
4. Bundles each stylesheet using Lightning CSS.
5. Minifies the output.
6. Writes the resulting files to `dist/`.
7. Prints the output filename and file size.

The entry point discovery pattern is:

```js
/^t-pico(?:\.[a-z][a-z0-9-]*)?\.css$/
```

This matches:

```text
t-pico.css
t-pico.amber.css
t-pico.jade.css
t-pico.pumpkin.css
```

It also supports new palette names containing lowercase letters, numbers, and hyphens, provided the name begins with a letter.

The script explicitly excludes:

```text
t-pico.base.css
```

This prevents the shared base stylesheet from being emitted as a standalone distribution file.

### Lightning CSS

The build script uses Lightning CSS's `bundle()` function.

```js
const { code } = bundle({
	filename: source,
	minify: true
});
```

The bundler resolves the source imports and produces a single minified CSS file for each entry point.

The current build configuration does not specify explicit browser targets or a separate compatibility transformation profile.

It also does not produce source maps.

### Output Files

The default entry point becomes:

```text
dist/t-pico.min.css
```

Alternative entry points become:

```text
dist/t-pico.amber.min.css
dist/t-pico.blue.min.css
dist/t-pico.jade.min.css
dist/t-pico.pumpkin.min.css
```

And similarly for the remaining palettes.

The current source contains 20 palette-specific entry points, including the default Azure entry point.

A successful build therefore produces 20 minified stylesheets.

### Standalone Stylesheets

Each distribution file includes the complete T'Pico framework and its selected accent palette.

Developers do not need to load the base stylesheet separately.

For example:

```html
<link rel="stylesheet" href="/css/t-pico.min.css">
```

Or:

```html
<link rel="stylesheet" href="/css/t-pico.jade.min.css">
```

Use one complete T'Pico distribution file at a time.

Loading multiple palette distributions is unnecessary and can produce conflicting declarations.

## Source Import Order

The base stylesheet imports CSS modules in a deliberate order.

Although cascade layers control much of the precedence, source order still matters when competing rules are in the same layer.

For example, the element imports end with:

```css
@import url("./elements/button.css");
@import url("./elements/lists.css");
```

These imports intentionally appear after the other element styles because of CSS precedence requirements.

The ordering should be preserved unless the affected selectors have been evaluated and the behavior is intentionally changed.

### Adding an Element

When adding an element stylesheet:

1. Create the CSS file under `src/elements/`.
2. Wrap its rules in `@layer elements`.
3. Import it from `src/t-pico.base.css`.
4. Preserve any necessary same-layer source ordering.
5. Rebuild and test the resulting distributions.

### Adding a Component

When adding a component stylesheet:

1. Create its file under `src/components/`.
2. Place its rules inside `@layer components`.
3. Prefer semantic selectors and native HTML attributes.
4. Import it from `src/t-pico.base.css`.
5. Rebuild and test the component in light and dark themes.

Avoid introducing unnecessary dependencies between components.

When appropriate, reuse existing design tokens and native element styling instead of duplicating them.

## CSS Conventions

T'Pico uses a consistent authoring style.

### Indentation

Use tabs for indentation.

### Braces

Place opening and closing braces on separate lines.

```css
@layer elements {
	:where(example) {
		color: var(--t-pico-color);
		display: block;
		margin-block-end: var(--t-pico-spacing);
	}
}
```

### Declaration Order

Alphabetize CSS declarations by property name when practical.

This makes declarations easier to locate and compare.

Custom property declarations generally appear before ordinary CSS declarations.

### Logical Properties

Prefer logical properties when they correctly describe the intended layout.

Examples include:

```css
margin-block-end
padding-inline
border-inline-start
inset-inline-start
```

These can help styles adapt to different writing directions.

However, use physical properties where they are necessary for a specific visual or browser behavior.

### Variables

Use the `--t-pico-` prefix for framework custom properties.

Prefer existing variables when possible.

For example:

```css
:where(example) {
	border-radius: var(--t-pico-border-radius);
	color: var(--t-pico-color);
	margin-block-end: var(--t-pico-spacing);
}
```

Avoid introducing hardcoded values when an appropriate shared token already exists.

### Component Scope

Keep selectors scoped to the HTML elements and structures they are intended to style.

Avoid broadly changing unrelated elements merely to implement a component.

## Classless Design Principles

T'Pico does not aim to become a utility-class framework.

New features should follow the existing design philosophy.

### Prefer Native HTML

When a native HTML element or attribute accurately represents the desired behavior, use it.

Examples include:

| Purpose | Preferred HTML |
|---|---|
| Disclosure | `<details>` and `<summary>` |
| Modal | `<dialog>` |
| Dropdown | Popover API |
| Navigation | `<nav>` |
| Card | `<article>` |
| Toolbar | `<menu>` |
| Loading state | `aria-busy` |
| Switch | Checkbox with `role="switch"` |

### Avoid Artificial Semantics

Do not introduce an ARIA role solely because it provides a convenient CSS selector.

ARIA attributes should accurately describe an element's purpose or state.

For example, `aria-current` should indicate the current navigation item, not merely highlight an arbitrary link.

### No JavaScript Fallbacks

T'Pico deliberately does not include JavaScript-based replacements for unsupported browser features.

This includes compatibility fallbacks for dialog commands, popovers, or component transitions.

If a browser supports the underlying native interaction but not an optional animation, the framework accepts the difference.

If a required native API is unavailable, the framework does not attempt to reimplement it.

## Testing Changes

T'Pico's current package configuration provides a build command but does not define a dedicated automated test or lint command.

A successful build confirms that Lightning CSS can process the entry points.

It does not establish that every component renders or behaves correctly in every browser.

Manual testing remains important.

### Recommended Testing

For changes to the framework, verify:

- [ ] The default stylesheet builds successfully.
- [ ] All palette stylesheets are generated.
- [ ] Light and dark themes render correctly.
- [ ] The modified element or component behaves as intended.
- [ ] Keyboard focus remains visible.
- [ ] Disabled and readonly states behave appropriately.
- [ ] Form validation remains understandable.
- [ ] Reduced-motion preferences are respected.
- [ ] Forced-colors behavior remains usable where applicable.
- [ ] Responsive layouts work at narrow viewport widths.
- [ ] Native interactions work in the intended browsers.
- [ ] RTL behavior is checked when the changed feature supports it.

### Cross-Browser Testing

The framework targets modern Chrome, Edge, Firefox, and Safari.

Because T'Pico relies on modern CSS and native browser APIs, testing in only one browser is not sufficient for more complex components.

Pay particular attention to:

- CSS Anchor Positioning.
- Popover placement.
- Native dialog commands.
- Dialog dismissal.
- Discrete visibility transitions.
- Native form control appearance.
- CSS-generated icons.

See [Browser Support](Browser-Support) for known compatibility considerations.

## Updating Documentation

Documentation should describe the framework's implemented behavior rather than intended or hypothetical functionality.

When modifying a component, review the corresponding Wiki page.

For example:

| Source File | Wiki Page |
|---|---|
| `src/components/accordion.css` | [Accordion](Accordion) |
| `src/components/card.css` | [Card](Card) |
| `src/components/dropdown.css` | [Dropdown](Dropdown) |
| `src/components/group.css` | [Group](Group) |
| `src/components/loading.css` | [Loading](Loading) |
| `src/components/modal.css` | [Modal](Modal) |
| `src/components/navigation.css` | [Navigation](Navigation) |
| `src/components/offcanvas.css` | [Offcanvas](Offcanvas) |
| `src/components/toolbar.css` | [Toolbar](Toolbar) |

Also review the [Forms](Forms), [Accessibility](Accessibility), and [CSS Variables](CSS-Variables) pages when modifying shared behavior.

Examples should favor straightforward semantic HTML with no unnecessary classes or custom attributes.

Any features that require application logic should be identified clearly.

## Compatibility with Pico CSS

T'Pico is based on Pico CSS v2.1.1 but is not a drop-in replacement.

The framework has been rewritten using modern CSS and reorganized into its own architecture.

Significant differences include:

- Plain CSS rather than Sass.
- Explicit cascade layers.
- OKLCH color tokens.
- Native browser APIs for interactive components.
- A different source file organization.
- No general-purpose utility classes.
- No CSS Grid component.
- No CSS-generated tooltips.
- No JavaScript compatibility fallbacks.

When adapting functionality from the original Pico CSS project, evaluate it against T'Pico's architecture and design philosophy rather than copying the original implementation without modification.

The framework prioritizes semantic HTML and modern standards over complete compatibility with Pico CSS.

## Licensing and Attribution

T'Pico is an independent fork of [Pico CSS](https://github.com/picocss/pico), based on Pico CSS v2.1.1.

It is distributed under the MIT License.

The repository retains applicable copyright and license notices from the original project.

T'Pico is independently developed and is not affiliated with or endorsed by the original Pico CSS project.

See the repository's [LICENSE.md](https://github.com/dday9/t-pico/blob/master/LICENSE.md) for the license text.

## Related Documentation

- [Getting Started](Getting-Started) - Install and use T'Pico.
- [Philosophy](Philosophy) - Understand the framework's design principles.
- [Themes and Palettes](Themes-and-Palettes) - Explore the color system.
- [CSS Variables](CSS-Variables) - Learn about design tokens and customization.
- [Accessibility](Accessibility) - Review accessibility considerations.
- [Browser Support](Browser-Support) - Understand browser requirements and limitations.
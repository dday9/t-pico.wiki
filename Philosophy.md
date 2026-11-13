# Philosophy

T'Pico is a modern, classless CSS framework built around the simple idea that HTML should describe content and behavior while CSS should handle presentation.

Originally forked from [Pico CSS](https://github.com/picocss/pico) v2.1.1, T'Pico preserves the philosophy of writing semantic HTML without requiring additional classes or complex styling conventions.

However, T'Pico is more than a modernization of Pico's source code. It is a complete rewrite that embraces modern CSS, native browser capabilities, and a deliberately limited scope.

The following principles guide its development.

## 1. Semantic HTML First

T'Pico is designed around native HTML elements and their intended purposes.

Rather than introducing custom classes or attributes to identify components, T'Pico uses the structure and semantics already provided by HTML.

For example, a card uses an `<article>` with an optional header and footer:

```html
<article>
	<header>
		<h2>Article Title</h2>
	</header>

	<p>Article content goes here.</p>

	<footer>
		<a href="#read-more">Read More</a>
	</footer>
</article>
```

An accordion uses `<details>` and `<summary>`:

```html
<details>
	<summary>Additional Information</summary>
	<p>Content that can be expanded or collapsed.</p>
</details>
```

Neither component requires a special class or JavaScript.

This approach encourages developers to understand and use HTML as it was intended.

### Semantics Over Convenience

Not every CSS layout needs an associated ARIA role or HTML attribute.

For example, T'Pico deliberately avoids using `role="grid"` and `aria-colcount` to implement a general-purpose CSS Grid system.

Although those attributes could potentially be used as CSS selectors, they describe the accessibility structure of a grid widget rather than a visual layout.

**Accessibility attributes should communicate meaning, not serve as substitutes for styling classes.**

## 2. Classless by Design

T'Pico does not require utility classes or framework-specific component classes.

Developers should be able to write:

```html
<button type="button">Click Me</button>
```

Instead of:

```html
<button class="btn btn-primary">Click Me</button>
```

The same principle applies to navigation, forms, tables, and other components.

When additional behavior or appearance is necessary, T'Pico favors native HTML structure, standard attributes, and appropriate ARIA semantics.

This does not mean developers cannot use classes in their own applications. It means T'Pico does not require them.

Applications remain free to introduce their own CSS for specialized layouts and designs.

## 3. Modern CSS Without Legacy Constraints

T'Pico was rewritten using modern CSS rather than retaining Pico's original Sass architecture.

The framework uses features such as:

- **Cascade layers (`@layer`)** to organize styles and establish predictable precedence.
- **`:where()`** to reduce selector specificity and simplify customization.
- **OKLCH colors** for modern color definitions and palette management.
- **CSS custom properties** to expose reusable design tokens.
- **`light-dark()`** to support light and dark color schemes.
- **`:has()`** to respond to relationships between HTML elements.
- **CSS Anchor Positioning** to position dropdowns relative to their triggers.
- **Modern transition capabilities** where supported by the browser.

These capabilities allow T'Pico to remain CSS-only without requiring a preprocessing language.

### Predictable Styling

T'Pico organizes its styles into six cascade layers:

```css
@layer reset, tokens, themes, core, elements, components;
```

Each layer has a specific responsibility:

| Layer | Responsibility |
|---|---|
| `reset` | Normalize browser defaults |
| `tokens` | Define colors, spacing, and other design values |
| `themes` | Configure light and dark theme properties |
| `core` | Establish document-wide styling |
| `elements` | Style native HTML elements |
| `components` | Style semantic component patterns |

This architecture makes the framework easier to understand, maintain, and customize.

## 4. Native Browser Behavior

T'Pico prioritizes built-in browser capabilities over recreating them with JavaScript.

For example:

| Component | Native Foundation |
|---|---|
| Accordion | `<details>` and `<summary>` |
| Dropdown | Popover API |
| Modal | HTML Dialog API |
| Offcanvas | HTML Dialog API |
| Switch | Checkbox with `role="switch"` |
| Toolbar | `<menu>` |

These features rely on the browser to manage the underlying interaction whenever possible.

For example, a modal can be opened and closed using native HTML commands:

```html
<button type="button" command="show-modal" commandfor="example-modal">
	Open Modal
</button>

<dialog id="example-modal" closedby="any" aria-labelledby="modal-title">
	<article>
		<header>
			<h2 id="modal-title">Example Modal</h2>

			<button
				type="button"
				command="request-close"
				commandfor="example-modal"
				aria-label="Close"
			></button>
		</header>

		<p>This modal uses native browser behavior.</p>
	</article>
</dialog>
```

No JavaScript is required by T'Pico for this interaction in supporting browsers.

### No JavaScript Fallbacks

T'Pico does not provide JavaScript fallbacks for browsers that lack the required HTML or CSS capabilities.

This is a deliberate decision.

The framework targets modern browsers and allows them to implement native interactions according to their respective capabilities.

Some transitions and animations may differ between browsers. When a browser does not support a particular visual enhancement, T'Pico generally accepts that limitation rather than introducing a JavaScript workaround.

## 5. Accessibility Is a Foundation

T'Pico aims to encourage accessible web development through semantic HTML, native browser behavior, and appropriate visual defaults.

Its design considers:

- Keyboard navigation and visible focus indicators.
- Native form controls and validation states.
- Reduced-motion preferences.
- Forced-colors and high-contrast environments.
- Light and dark theme readability.
- Appropriate use of HTML landmarks and ARIA attributes.

However, using T'Pico does not automatically make a website accessible.

Accessibility also depends on the application's HTML structure, content, labels, color combinations, and interaction design.

The framework cannot guarantee WCAG compliance for every application.

### Avoiding Misused ARIA

T'Pico uses ARIA when it communicates meaningful accessibility information.

ARIA attributes are not intended to provide arbitrary styling hooks.

For example, a native checkbox already exposes its checked state to assistive technology. There is no need to introduce a custom ARIA role merely to style it as a button-like control.

This distinction is especially important in a classless framework, where it can be tempting to repurpose accessibility attributes to control appearance.

## 6. Simplicity Over Feature Count

T'Pico is intentionally limited in scope.

The goal is not to provide every possible UI component or layout utility.

Instead, the framework focuses on styling native HTML and a small collection of useful, semantically appropriate component patterns.

### Features Intentionally Excluded

**Grid utilities**

T'Pico does not include a general-purpose CSS Grid system.

Grid layouts are primarily presentational decisions, and there is no suitable native HTML attribute that expresses arbitrary column counts and spanning without introducing additional semantics.

Developers can use standard CSS Grid directly when needed.

**Tooltips**

T'Pico does not include Pico's CSS-generated tooltip component.

Accessible tooltips involve challenges around focus, hover, content relationships, and assistive technology support.

Rather than provide a visually appealing implementation with questionable accessibility behavior, T'Pico leaves specialized tooltip functionality to the consuming application.

**Utility classes**

T'Pico does not provide classes for spacing, alignment, visibility, grid columns, or other general-purpose layout operations.

These are better handled by application-specific CSS.

**JavaScript components**

T'Pico does not include a JavaScript component library.

Applications that require more complex interactions are free to implement them independently.

## 7. Customizable Without Complexity

T'Pico provides CSS custom properties using the `--t-pico-` prefix.

These variables allow developers to customize the framework without modifying its source.

T'Pico also includes 20 color palettes, each packaged as a complete stylesheet.

The same stylesheets support light and dark themes through native CSS.

The goal is to provide useful customization while keeping the core framework straightforward.

See [Themes and Palettes](Themes-and-Palettes) and [CSS Variables](CSS-Variables) for more information.

## 8. Inspired by Pico, Not Bound by It

T'Pico is an independent fork and complete rewrite of Pico CSS v2.1.1.

While it attempts to preserve much of Pico's visual appearance and minimalist philosophy, strict compatibility is not a design requirement.

Some components use different HTML structures. Others take advantage of native browser APIs that were not part of Pico's original implementation.

Certain features, including complete right-to-left (RTL) behavior, may not match the original framework.

When deciding between compatibility with Pico and a cleaner implementation based on modern web standards, T'Pico generally favors the latter.

## The Guiding Principle

T'Pico is built around a straightforward philosophy: _Use HTML for meaning, CSS for presentation, and the browser for behavior._

When a feature can be implemented cleanly using those principles, it belongs in T'Pico.

When it requires misusing semantics, introducing unnecessary abstractions, or recreating native browser behavior, it probably doesn't.

---

## Next Steps

- [Getting Started](Getting-Started) - Install T'Pico and build your first page.
- [Themes and Palettes](Themes-and-Palettes) - Explore the available colors and theme settings.
- [CSS Variables](CSS-Variables) - Customize the framework using design tokens.
- [Accessibility](Accessibility) - Learn more about T'Pico's accessibility considerations.
- [Browser Support](Browser-Support) - Understand supported features and browser limitations.
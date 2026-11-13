# Buttons and Links

T'Pico provides consistent styling for native HTML buttons and hyperlinks without requiring classes or framework-specific attributes.

Buttons and links are two of the most important interactive elements in HTML. Although they can appear visually similar, they serve different purposes.

The general rule is simple:

**Use links for navigation and buttons for actions.**

T'Pico preserves these native semantics while providing consistent colors, spacing, hover effects, and focus indicators.

## Buttons

The `<button>` element represents an interactive control that performs an action.

T'Pico styles native buttons with the selected palette's primary colors, appropriate borders, padding, and rounded corners.

### Basic Button

```html
<button type="button">Click Me</button>
```

By default, buttons use the primary accent color of the active palette.

T'Pico also provides styling for hover, active, focus, and disabled states.

A button with `type="button"` does not perform an action automatically. It must be associated with native browser functionality or application logic.

### Button Types

The `type` attribute determines the button's behavior.

| Type | Purpose |
|---|---|
| `button` | General-purpose action |
| `submit` | Submit an associated form |
| `reset` | Restore associated form controls to their initial values |

For example:

```html
<form>
	<label for="username">Username</label>
	<input
		type="text"
		id="username"
		name="username"
		required
	>

	<button type="submit">Submit</button>
	<button type="reset">Reset</button>
</form>
```

T'Pico styles submit buttons using the primary color and reset buttons using secondary colors.

Reset buttons should be used carefully because they can unintentionally discard information entered by a user.

### Always Consider the Button Type

When a `<button>` is associated with a form, its default type is `submit`.

For example:

```html
<form>
	<button>Submit</button>
</form>
```

The button submits the form even though the `type` attribute was omitted.

For buttons that should not submit a form, explicitly use:

```html
<button type="button">Cancel</button>
```

This avoids accidental form submissions.

## Input Buttons

T'Pico also styles the native input-based button controls:

```html
<input type="button" value="Click Me">
<input type="submit" value="Submit">
<input type="reset" value="Reset">
```

These controls share the general appearance of their `<button>` equivalents.

The main difference is that the visible text is provided through the `value` attribute rather than HTML content.

For most applications, `<button>` is preferable because it supports text and other permitted inline content.

For example:

```html
<button type="button">
	<strong>Save Changes</strong>
</button>
```

An `<input>` button cannot contain child elements.

### Button Width

T'Pico allows ordinary standalone buttons to size themselves according to their content.

Within forms, submit buttons and certain other button patterns may occupy the available width, following the framework's form layout conventions.

Developers can use application-specific CSS when a different layout is required.

## Native Button Commands

Modern HTML allows buttons to activate certain browser features without JavaScript.

T'Pico takes advantage of these capabilities for components such as dropdowns and modals.

### Opening a Modal

```html
<button
	type="button"
	command="show-modal"
	commandfor="example-modal"
>
	Open Modal
</button>

<dialog id="example-modal" closedby="any">
	<article>
		<header>
			<h2>Example Modal</h2>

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

The `commandfor` attribute identifies the element that the button controls.

The `command` attribute specifies the requested action.

These commands are handled by supporting browsers without JavaScript.

### Opening a Dropdown

The Popover API provides another example of native button behavior.

```html
<button type="button" popovertarget="example-dropdown">
	Options
</button>

<ul id="example-dropdown" popover>
	<li><a href="#profile">Profile</a></li>
	<li><a href="#settings">Settings</a></li>
	<li><a href="#logout">Log Out</a></li>
</ul>
```

The button controls the popover through the `popovertarget` attribute.

See the [Dropdown](Dropdown) and [Modal](Modal) documentation for their complete markup requirements.

## Links

The `<a>` element represents a hyperlink to another resource or location.

T'Pico styles ordinary anchors using the active palette's primary accent color.

### Basic Link

```html
<p>
	Visit the <a href="/documentation">documentation</a>
	to learn more about T'Pico.
</p>
```

Ordinary links are underlined by default.

The underline helps distinguish links from surrounding text without relying exclusively on color.

### External Links

Links can reference external websites.

```html
<a href="https://developer.mozilla.org/">
	MDN Web Docs
</a>
```

The browser handles navigation according to the anchor's `href` attribute.

If a link opens a new tab using `target="_blank"`, consider informing users that its behavior differs from ordinary navigation.

### Page Fragments

Links can navigate to sections within the same document.

```html
<a href="#installation">Jump to Installation</a>

<section id="installation">
	<h2>Installation</h2>
	<p>Installation instructions go here.</p>
</section>
```

The `href` value beginning with `#` references the matching element's `id`.

This behavior is provided natively by the browser.

## Button-Styled Links

T'Pico supports anchors with `role="button"` for visual compatibility with Pico CSS.

```html
<a href="/getting-started" role="button">
	Get Started
</a>
```

The link receives button-like styling rather than the appearance of an ordinary hyperlink.

However, there is an important accessibility consideration.

The `role="button"` attribute changes how assistive technology interprets the anchor. Buttons are expected to support activation with both Enter and Space, whereas native links are ordinarily activated with Enter.

Adding `role="button"` does not automatically provide all of the keyboard behavior expected of a button.

For this reason, **prefer an ordinary anchor for navigation**, even when the design calls for a prominent link.

```html
<a href="/getting-started">Get Started</a>
```

When an element performs an action rather than navigation, use a native `<button>`.

T'Pico retains `a[role="button"]` styling for compatibility, but its availability does not mean that every link should use the button role.

## Interaction States

T'Pico provides styles for several native interaction states.

### Hover

Buttons change their background and border colors when hovered.

```html
<button type="button">Hover Over Me</button>
```

Ordinary links also receive hover styling using the palette's hover colors.

Within navigation, T'Pico generally removes the link underline until the user hovers over the anchor.

```html
<nav aria-label="Main navigation">
	<a href="/">Home</a>
	<a href="/about">About</a>
	<a href="/contact">Contact</a>
</nav>
```

This follows Pico's original navigation appearance while preserving hover feedback.

### Active

The `:active` pseudo-class represents an element while it is being activated.

T'Pico applies the appropriate active-state styling to buttons and links.

```html
<button type="button">Press Me</button>
```

The active state is temporary and should not be confused with a persistent selected or checked state.

### Focus

Keyboard users must be able to identify which interactive element currently has focus.

T'Pico provides visible focus indicators for links and buttons.

```html
<button type="button">First Action</button>
<button type="button">Second Action</button>
<a href="#more">Learn More</a>
```

Use the Tab key to navigate between the controls.

Focus indicators use colors derived from the selected palette and are designed to remain distinguishable from the surrounding content.

Developers should avoid removing focus indicators without providing an accessible alternative.

## Disabled Buttons

The native `disabled` attribute prevents a button from being activated.

```html
<button type="button" disabled>
	Unavailable
</button>
```

T'Pico reduces the opacity of disabled buttons to visually communicate that they are unavailable.

The browser also applies the appropriate native disabled behavior.

The same attribute works with input-based buttons:

```html
<input type="submit" value="Submit" disabled>
```

### Disabled Fieldsets

A disabled `<fieldset>` can disable a group of form controls.

```html
<form>
	<fieldset disabled>
		<legend>Account Information</legend>

		<label for="account-name">Name</label>
		<input type="text" id="account-name">

		<button type="submit">Save</button>
	</fieldset>
</form>
```

The browser manages the disabled state of the applicable descendant controls.

T'Pico provides corresponding visual styling.

### What About `aria-disabled`?

The `aria-disabled="true"` attribute communicates that an element is unavailable to assistive technology.

However, unlike the native `disabled` attribute, it does not automatically prevent activation or remove the element from keyboard navigation.

For example:

```html
<button type="button" aria-disabled="true">
	Unavailable
</button>
```

This still requires the consuming application to ensure that the action cannot be performed.

When disabling native form controls, prefer the standard HTML `disabled` attribute.

### Disabled Links

HTML does not provide a native `disabled` attribute for anchors.

If a destination is unavailable, consider displaying ordinary text instead of a link.

```html
<p>Download unavailable</p>
```

This is often preferable to creating a link that appears disabled but remains interactive.

## Current Links

The `aria-current` attribute identifies an item representing the current location or position within a related set.

This is particularly useful for navigation.

```html
<nav aria-label="Main navigation">
	<a href="/">Home</a>
	<a href="/documentation" aria-current="page">Documentation</a>
	<a href="/about">About</a>
</nav>
```

T'Pico styles current navigation links using the primary accent color.

It recognizes nonempty `aria-current` values other than `false`.

For example:

```html
<a href="/documentation" aria-current="page">Documentation</a>
<a href="#step-two" aria-current="step">Step Two</a>
```

Both attributes represent current items in their respective contexts.

The following values are intentionally excluded from current-item styling:

```html
<a href="/documentation" aria-current="">Documentation</a>
<a href="/documentation" aria-current="false">Documentation</a>
```

The comparison for `false` is case-insensitive.

This follows T'Pico's general approach to handling `aria-current` across links and navigation components.

Use `aria-current` when an item genuinely represents the current page, step, or location. Do not use it solely to change a link's appearance.

## Links and Buttons Inside Navigation

T'Pico supports both direct-child links and traditional list-based navigation.

### Direct Links

```html
<nav aria-label="Primary navigation">
	<a href="/" aria-current="page">Home</a>
	<a href="/products">Products</a>
	<a href="/about">About</a>
</nav>
```

Direct-child links are arranged horizontally by default.

When the navigation is placed inside an `<aside>` element, the links are arranged vertically.

### List-Based Navigation

```html
<nav aria-label="Primary navigation">
	<ul>
		<li><a href="/" aria-current="page">Home</a></li>
		<li><a href="/products">Products</a></li>
		<li><a href="/about">About</a></li>
	</ul>
</nav>
```

This structure follows Pico's traditional navigation convention.

T'Pico provides appropriate spacing and alignment for both patterns.

Buttons can also be used inside navigation when they control an action, such as opening a dropdown.

See [Navigation](Navigation) for more information.

## File Input Buttons

Native file inputs include a browser-provided file selection button.

T'Pico styles this control using the `::file-selector-button` pseudo-element.

```html
<form>
	<label for="attachment">Attachment</label>
	<input
		type="file"
		id="attachment"
		name="attachment"
	>
</form>
```

The file selection button uses secondary button styling.

T'Pico also provides hover and focus-related styling where supported by the browser.

The native file input remains responsible for opening the system file picker and managing the selected file.

Exact rendering may vary between browsers and operating systems.

## Customizing Buttons and Links

T'Pico uses CSS custom properties to control interactive colors and other design values.

Some commonly used variables include:

| Variable | Purpose |
|---|---|
| `--t-pico-primary` | Primary accent text |
| `--t-pico-primary-background` | Primary button background |
| `--t-pico-primary-border` | Primary button border |
| `--t-pico-primary-hover` | Hover accent text |
| `--t-pico-primary-hover-background` | Hover button background |
| `--t-pico-primary-inverse` | Text on primary backgrounds |
| `--t-pico-primary-focus` | Primary focus indicator |
| `--t-pico-secondary-background` | Secondary control background |
| `--t-pico-border-radius` | General corner radius |
| `--t-pico-transition` | Shared transition timing |

### Changing Button Corners

For more rounded buttons:

```css
:root {
	--t-pico-border-radius: 0.75rem;
}
```

This changes the shared corner radius used by buttons and other elements that reference the same variable.

### Changing Primary Colors

To customize primary button colors:

```css
:root {
	--t-pico-primary-background: light-dark(
		oklch(45% 0.15 270),
		oklch(55% 0.15 270)
	);
	--t-pico-primary-inverse: var(--t-pico-white);
}
```

This example changes the primary button background while preserving separate light and dark values.

For a complete color customization, related hover, border, and focus colors may also need to be adjusted.

### Customizing One Button

Applications may use their own selectors when a particular control requires special styling.

```css
button[name="confirm"] {
	border-radius: 5rem;
}
```

T'Pico does not require classes or custom attributes, but it does not prohibit application-specific CSS.

See [CSS Variables](CSS-Variables) for a more complete explanation of customization.

## Accessibility Considerations

Buttons and links should remain understandable and operable regardless of how they are presented.

When using T'Pico:

- Use `<a href>` for navigation and `<button>` for actions.
- Give every interactive control a meaningful accessible name.
- Explicitly specify button types where accidental form submission is possible.
- Preserve visible keyboard focus indicators.
- Prefer native `disabled` over `aria-disabled` when disabling form controls.
- Do not assume `role="button"` adds native button keyboard behavior to an anchor.
- Use `aria-current` only for genuinely current items.
- Avoid relying exclusively on color to identify interactive controls.
- Ensure icon-only buttons have appropriate accessible labels.

For example, an icon-only button should provide a name that assistive technology can announce:

```html
<button type="button" aria-label="Close">
	<svg
		aria-hidden="true"
		viewBox="0 0 24 24"
		width="24"
		height="24"
	>
		<path
			d="M18 6 6 18 M6 6 18 18"
			fill="none"
			stroke="currentColor"
			stroke-width="2"
		/>
	</svg>
</button>
```

The SVG is decorative because the button's accessible name already describes its purpose.

Remember that a button still needs a meaningful action. Styling alone does not provide functionality.

## Source Files

T'Pico separates links and buttons into individual CSS modules.

The primary files are:

- `src/elements/button.css` - Native buttons, input buttons, button roles, and interaction states.
- `src/elements/link.css` - Ordinary links, hover states, focus indicators, and current links.
- `src/elements/form/file.css` - File input layout and behavior.
- `src/elements/nav.css` - Direct-link navigation styling.
- `src/components/navigation.css` - List-based navigation and current-item presentation.
- `src/components/dropdown.css` - Native popover dropdown controls.
- `src/components/toolbar.css` - Pill-shaped buttons, links, and checkbox toggles within a toolbar.

These modules are combined into the final T'Pico distributions during the build process.
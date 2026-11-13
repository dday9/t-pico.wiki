# Accessibility

T'Pico is designed to encourage accessible web development through semantic HTML, native browser behavior, and carefully considered CSS defaults.

Rather than recreating HTML controls with custom JavaScript, T'Pico builds its components around existing elements, attributes, and browser capabilities.

The framework includes styling for keyboard focus, reduced-motion preferences, validation states, light and dark themes, and selected forced-colors scenarios.

However, **T'Pico does not automatically make a website accessible or guarantee WCAG 2.2 AA compliance.**

Accessibility depends on the framework, the application's HTML, its content, its interactions, and the way those features are tested.

This guide explains T'Pico's accessibility-related features and the responsibilities that remain with developers.

## Semantic HTML

T'Pico is classless by design.

Its components use native HTML structures and meaningful attributes rather than requiring developers to introduce arbitrary classes.

For example, a card uses `<article>`:

```html
<article>
	<header>
		<h2>Getting Started</h2>
	</header>

	<p>Learn how to use T'Pico.</p>
</article>
```

An accordion uses `<details>` and `<summary>`:

```html
<details>
	<summary>Additional Information</summary>
	<p>Expandable content goes here.</p>
</details>
```

And a modal uses `<dialog>`:

```html
<dialog id="example-modal" aria-labelledby="modal-title">
	<article>
		<header>
			<h2 id="modal-title">Example Modal</h2>
		</header>

		<p>Modal content goes here.</p>
	</article>
</dialog>
```

These elements provide semantics that browsers and assistive technologies can understand.

### HTML Before ARIA

Whenever possible, prefer native HTML elements over recreating their behavior with ARIA roles.

For example:

```html
<button type="button">Save</button>
```

Is generally preferable to:

```html
<div role="button" tabindex="0">Save</div>
```

The native button already supports keyboard activation, focus, disabled states, and accessibility semantics.

The custom element would require additional application logic to reproduce those behaviors.

T'Pico follows this principle throughout its components.

### ARIA Is Not a Substitute for Functionality

ARIA attributes communicate accessibility information. They do not automatically implement corresponding interactions.

For example, adding `role="button"` to an anchor does not make it behave exactly like a native button.

Likewise, adding `aria-disabled="true"` does not prevent an element from being activated.

T'Pico may style these attributes, but developers remain responsible for ensuring that their semantics accurately reflect the application's behavior.

## Document Structure and Landmarks

Native HTML provides landmarks that help users navigate a page.

Common examples include:

| Element | Purpose |
|---|---|
| `<header>` | Introductory content |
| `<nav>` | Navigation |
| `<main>` | Primary page content |
| `<aside>` | Complementary content |
| `<article>` | Independent composition |
| `<footer>` | Footer information |

For example:

```html
<body>
	<header>
		<nav aria-label="Main navigation">
			<a href="/">Home</a>
			<a href="/documentation">Documentation</a>
		</nav>
	</header>

	<main>
		<h1>Documentation</h1>
		<p>Welcome to the T'Pico documentation.</p>
	</main>

	<footer>
		<p>Built with T'Pico.</p>
	</footer>
</body>
```

T'Pico styles these elements without changing their underlying meaning.

### Multiple Navigation Landmarks

When a page contains multiple navigation regions, provide meaningful accessible names.

```html
<nav aria-label="Main navigation">
	<a href="/">Home</a>
	<a href="/about">About</a>
</nav>

<aside>
	<nav aria-label="Documentation navigation">
		<a href="/documentation">Introduction</a>
		<a href="/documentation/forms">Forms</a>
	</nav>
</aside>
```

These labels help assistive technology users distinguish the navigation regions.

### Heading Hierarchy

Use headings according to the document's structure.

```html
<main>
	<h1>Documentation</h1>

	<section>
		<h2>Getting Started</h2>

		<section>
			<h3>Installation</h3>
		</section>
	</section>
</main>
```

Do not select a heading level solely because its visual styling is preferred.

T'Pico styles all six heading levels, but developers are responsible for providing a meaningful hierarchy.

## Keyboard Accessibility

T'Pico relies on native interactive elements wherever possible.

This preserves familiar keyboard behavior.

For example:

| Element | Typical Keyboard Interaction |
|---|---|
| Link | Enter |
| Button | Enter or Space |
| Checkbox | Space |
| Radio group | Arrow keys within the group |
| Details summary | Enter or Space |
| Select | Native browser and operating system controls |

Exact interactions can vary with the control, browser, and operating system.

T'Pico does not implement custom keyboard event handling.

### Keyboard Focus

Keyboard users need a visible indication of the currently focused element.

T'Pico provides focus indicators for links, buttons, form controls, dropdown items, accordion summaries, and other supported interactive elements.

The framework uses the shared variable:

```css
--t-pico-outline-width: 0.125rem;
```

Focus colors are derived from the selected palette.

### Link Focus

Ordinary links use `:focus-visible` to display a focus shadow.

```css
:where(a:not([role="button"]), [role="link"]):focus-visible {
	box-shadow: 0 0 0 var(--t-pico-outline-width) var(--t-pico-primary-focus);
}
```

This helps identify focused links during keyboard navigation.

### Button Focus

Native buttons and supported button-like controls receive a focus shadow through their `:focus` styles.

The focus treatment combines the button's normal shadow with an additional outline-like shadow using the active palette.

This provides visible feedback when the control receives focus.

### Form Control Focus

Text inputs, selects, and textareas also receive focus styling.

For example, ordinary text inputs use a shadow based on:

```css
--t-pico-form-element-focus-color
```

Validation states can replace the focus color with the corresponding valid or invalid color.

### Accordion Focus

Standard accordion summaries use `:focus-visible` to display an outline.

T'Pico also changes the summary's text color when it receives focus.

### Dropdown Focus

Dropdown items display an outline when keyboard focus is visible.

The framework uses a negative outline offset so the focus indicator remains inside the item.

### Preserve Focus Indicators

Developers should avoid removing T'Pico's focus styles unless they provide an accessible alternative.

For example, avoid overriding every interactive element with:

```css
*:focus {
	outline: none;
	box-shadow: none;
}
```

Doing so can make keyboard navigation difficult or impossible to follow visually.

## Forms and Accessible Names

T'Pico styles native form controls, but applications must provide meaningful labels and instructions.

### Labels

Use `<label>` to associate visible text with a form control.

```html
<label for="email">Email Address</label>
<input
	type="email"
	id="email"
	name="email"
	required
>
```

The `for` attribute references the input's `id`.

This makes the association available to the browser and assistive technologies.

### Grouping Related Controls

Use `<fieldset>` and `<legend>` for related form fields.

```html
<fieldset>
	<legend>Preferred Contact Method</legend>

	<label>
		<input type="radio" name="contact" value="email">
		Email
	</label>

	<label>
		<input type="radio" name="contact" value="phone">
		Phone
	</label>
</fieldset>
```

The legend provides context for the entire group.

T'Pico removes the default fieldset border but preserves the native semantics.

### Placeholder Text

Placeholder text should not replace a visible label.

For example:

```html
<label for="username">Username</label>
<input
	type="text"
	id="username"
	name="username"
	placeholder="Enter your username"
>
```

The label identifies the control.

The placeholder provides supplementary guidance.

This distinction remains important even though T'Pico gives placeholder text a muted appearance.

## Form Validation

T'Pico supports native HTML validation and explicit validation styling.

These are related but separate features.

### Native Validation

HTML attributes such as `required`, `min`, `max`, `pattern`, and appropriate input types establish validation constraints.

```html
<label for="contact-email">Email Address</label>
<input
	type="email"
	id="contact-email"
	name="email"
	required
>
```

The browser validates the input according to its native rules during form submission.

### Invalid State

T'Pico uses `aria-invalid="true"` to apply invalid styling.

```html
<label for="invalid-email">Email Address</label>
<input
	type="email"
	id="invalid-email"
	name="email"
	value="invalid-email"
	aria-invalid="true"
	aria-describedby="email-error"
>

<small id="email-error">
	Enter a valid email address.
</small>
```

T'Pico applies an invalid border color and, for supported controls, an error icon.

The adjacent helper text also receives an invalid color.

The `aria-describedby` attribute associates the error explanation with the input.

### Valid State

The framework also styles `aria-invalid="false"`.

```html
<label for="valid-email">Email Address</label>
<input
	type="email"
	id="valid-email"
	name="email"
	value="user@example.com"
	aria-invalid="false"
>
```

This applies the framework's valid-state colors and supported indicators.

However, `aria-invalid="false"` does not itself validate the input.

### Application Responsibilities

T'Pico does not automatically add or remove `aria-invalid`.

Applications must manage validation results and error messages.

Remember:

- `required` does not automatically activate T'Pico's invalid styling.
- `aria-invalid="true"` does not prevent submission by itself.
- `aria-invalid="false"` does not establish that a value satisfies every constraint.
- Error messages should communicate the problem in text.
- Color and icons should not be the only indicators of a validation result.

Avoid marking untouched fields as invalid before users have had a reasonable opportunity to complete them.

See [Forms](Forms) for the complete validation implementation.

## Disabled and Readonly States

T'Pico styles native disabled controls.

```html
<button type="button" disabled>
	Unavailable
</button>
```

The browser prevents ordinary activation, while T'Pico reduces the control's opacity.

The framework also applies a `not-allowed` cursor to elements with `disabled` or `aria-disabled="true"`.

### Disabled vs. ARIA Disabled

The two attributes behave differently.

| Attribute | Native Interaction Disabled | Communicates Disabled State |
|---|---|---|
| `disabled` | Yes, on supported native controls | Yes |
| `aria-disabled="true"` | No | Yes |

For example:

```html
<button type="button" aria-disabled="true">
	Unavailable
</button>
```

This button is not automatically disabled.

The application must prevent its action when necessary.

Use the native `disabled` attribute when the control should actually be unavailable.

### Readonly Controls

The `readonly` attribute prevents editing while generally preserving focus and form submission behavior for supported controls.

```html
<label for="reference">Reference Number</label>
<input
	type="text"
	id="reference"
	name="reference"
	value="ABC-123"
	readonly
>
```

T'Pico excludes readonly text controls from its normal active-state styling.

Do not use `disabled` and `readonly` interchangeably.

## Current Navigation Items

T'Pico recognizes the `aria-current` attribute for navigation.

```html
<nav aria-label="Main navigation">
	<a href="/">Home</a>
	<a href="/documentation" aria-current="page">
		Documentation
	</a>
</nav>
```

The current link receives distinct styling.

T'Pico excludes empty values and `false`, including case-insensitive variations of `false`.

Use `aria-current` only when an item genuinely represents the current page, step, location, or another appropriate current state.

Do not use it merely to change a link's appearance.

### Breadcrumbs

Breadcrumb navigation can identify its current location using `aria-current="page"`.

```html
<nav aria-label="Breadcrumb">
	<ol>
		<li><a href="/">Home</a></li>
		<li><a href="/documentation">Documentation</a></li>
		<li aria-current="page">Accessibility</li>
	</ol>
</nav>
```

An unlinked final item avoids offering unnecessary navigation to the page the user is already viewing.

See [Navigation](Navigation) for additional details.

## Native Interactive Components

T'Pico relies on native browser APIs for several of its interactive components.

### Accordions

Accordions use `<details>` and `<summary>`.

The browser manages their expanded and collapsed states.

T'Pico does not require manually maintained `aria-expanded` attributes for ordinary native disclosures.

### Dropdowns

Dropdowns use the Popover API.

Their triggers are native buttons, and their contents use ordinary links or buttons.

T'Pico does not implement the ARIA menu widget keyboard interaction pattern.

Do not add `role="menu"` or `role="menuitem"` without providing the corresponding keyboard behavior.

### Modals

Modals use the native `<dialog>` element.

When opened with `show-modal`, the browser manages modal focus behavior and makes the underlying document inert.

Provide an accessible name for each dialog.

```html
<dialog id="help-modal" aria-labelledby="help-title">
	<article>
		<header>
			<button
				type="button"
				command="request-close"
				commandfor="help-modal"
				aria-label="Close"
			></button>

			<h2 id="help-title">Help</h2>
		</header>

		<p>Help content goes here.</p>
	</article>
</dialog>
```

The `aria-labelledby` attribute connects the dialog to its heading.

The icon-only close button uses `aria-label` to provide an accessible name.

### Offcanvas

Offcanvas uses the same native dialog behavior as Modal.

Its side-panel layout does not change the need for accessible naming, keyboard support, and appropriate dismissal behavior.

### Switches

T'Pico styles native checkboxes as switches when they have `role="switch"`.

```html
<label>
	<input type="checkbox" role="switch">
	Enable Notifications
</label>
```

The checkbox retains native checked-state management and keyboard interaction.

The switch role communicates an on/off control to assistive technologies.

### Toolbar

Toolbar controls use native buttons, links, and checkboxes inside `<menu>`.

T'Pico does not implement the complete ARIA toolbar keyboard pattern.

Avoid adding `role="toolbar"` unless the consuming application provides the expected interactions.

## Reduced Motion

T'Pico includes global reduced-motion handling in:

```text
src/core/accessibility.css
```

When the operating system indicates that reduced motion is preferred, the framework applies the following rules:

```css
@media (prefers-reduced-motion: reduce) {
	:where(*, *::before, *::after) {
		animation-delay: 0ms !important;
		animation-duration: 1ms !important;
		animation-iteration-count: 1 !important;
		background-attachment: scroll !important;
		scroll-behavior: auto !important;
		transition-delay: 0ms !important;
		transition-duration: 0ms !important;
	}
}
```

These rules minimize CSS animation and transition behavior.

They also disable smooth scrolling and replace fixed background attachments with scrolling backgrounds.

### Component-Specific Motion

Several components additionally enable their animations only when reduced motion is not requested.

Examples include:

| Component | Optional Motion |
|---|---|
| Accordion | Content fading and chevron transitions |
| Loading | Spinner rotation |
| Modal | Opening and closing transitions |
| Offcanvas | Horizontal sliding |
| Progress | Indeterminate progress animation |

These components use `prefers-reduced-motion: no-preference` for their optional animations.

### Static Loading Indicators

When reduced motion is requested, T'Pico's loading spinner remains visible but does not continuously rotate.

The loading state continues to be represented visually.

### Application Animations

T'Pico's global reduced-motion rules affect elements using the framework's stylesheet.

However, applications should still review their own animations, particularly those implemented through JavaScript, video, or other mechanisms not controlled by CSS animation properties.

Respecting reduced-motion preferences is a shared responsibility.

## Light and Dark Themes

T'Pico supports light and dark color schemes.

By default, the framework follows the user's operating system preference.

Developers can also select a theme explicitly:

```html
<html lang="en" data-theme="light">
```

Or:

```html
<html lang="en" data-theme="dark">
```

T'Pico uses `color-scheme` and `light-dark()` to select theme-aware colors.

All 20 palettes support both themes.

### Color Contrast

The framework's semantic color variables provide consistent colors for text, backgrounds, borders, and interactive controls.

However, developers should verify that their applications maintain sufficient contrast.

This is particularly important when:

- Overriding primary or secondary colors.
- Changing document backgrounds.
- Introducing custom components.
- Placing text over images.
- Using muted text for important content.
- Changing focus indicator colors.

Do not assume that every custom color combination satisfies WCAG contrast requirements.

### Color Is Not Enough

Important information should not be communicated exclusively through color.

For example, an invalid input should have an explanatory message rather than relying only on a red border.

```html
<label for="account-email">Email Address</label>
<input
	type="email"
	id="account-email"
	aria-invalid="true"
	aria-describedby="account-email-error"
>

<small id="account-email-error">
	Enter a valid email address.
</small>
```

T'Pico supplies visual indicators, while the application provides meaningful error content.

## Forced-Colors Support

Some users enable operating system high-contrast settings that cause browsers to use a restricted system color palette.

T'Pico includes targeted adjustments through:

```css
@media (forced-colors: active) {
	/* Forced-colors styling */
}
```

### Toolbar

The Toolbar component includes explicit forced-colors styling for links and checkbox-based toggles.

Unchecked controls use system colors such as:

```css
background-color: ButtonFace;
border-color: ButtonText;
color: ButtonText;
```

Checked toggles use:

```css
background-color: Highlight;
border-color: Highlight;
color: HighlightText;
```

This helps distinguish active and inactive states.

Toolbar links and toggles also receive explicit focus outlines using the system `Highlight` color.

### Nested Navigation

Nested sidebar navigation receives a forced-colors adjustment for its indentation border.

```css
@media (forced-colors: active) {
	:where(aside nav ul:not([popover]) li > details > ul) {
		border-color: CanvasText;
	}
}
```

This helps preserve the visual hierarchy of nested navigation in high-contrast environments.

### Scope of Support

T'Pico's explicit forced-colors rules are currently concentrated in the Toolbar and Navigation components.

Other elements rely primarily on native browser behavior and the browser's forced-color substitutions.

This should not be interpreted as a guarantee that every custom-styled component has been fully optimized for forced-colors mode.

In particular, custom checkboxes, radio buttons, switches, and CSS-generated icons should be tested in the actual target browsers.

## Responsive Text and Zoom

T'Pico uses relative typography units and responsive root font sizes.

Its default root font size increases at defined viewport breakpoints.

The framework also uses relative units such as `rem` and `em` for many spacing and sizing properties.

These approaches help content respond to browser font-size preferences and zoom settings.

Images are constrained to their available container width.

### Application Responsibilities

Developers should still verify that their layouts remain usable when users:

- Increase browser zoom.
- Increase their preferred font size.
- Use narrow viewports.
- Change text spacing.
- Enable operating system accessibility settings.

For example, custom fixed-width containers, complex tables, and long horizontal control groups may still overflow.

T'Pico does not automatically guarantee that every application layout meets WCAG reflow requirements.

## Right-to-Left Content

T'Pico uses CSS logical properties throughout much of its implementation.

Examples include:

```css
margin-inline-start
padding-inline-end
border-inline-start
inset-inline-start
```

These properties help certain layouts respond to the document's writing direction.

The framework also includes explicit RTL adjustments for selected features, including:

- Search input icons.
- Select indicators.
- Form validation icons.
- Breadcrumb separators.
- Offcanvas positioning and transitions.
- Indeterminate progress animation direction.

However, T'Pico does not guarantee complete right-to-left compatibility or full RTL parity with Pico CSS.

Applications supporting RTL languages should test their content, navigation, form controls, icons, and interactive components.

The presence of logical CSS properties alone does not guarantee that every interface behaves correctly.

## Images and Other Content

Accessibility depends on more than interactive controls.

### Images

Meaningful images should have appropriate alternative text.

```html
<img
	src="/images/greenhouse.jpg"
	alt="Greenhouse with transparent panels and a gable roof"
>
```

Decorative images should generally use an empty `alt` value.

```html
<img src="/images/decorative-line.svg" alt="">
```

T'Pico handles image presentation but cannot determine what alternative text is appropriate.

### Tables

Use native table headers and meaningful associations.

```html
<table>
	<caption>Monthly Sales</caption>
	<thead>
		<tr>
			<th scope="col">Month</th>
			<th scope="col">Revenue</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>January</td>
			<td>$1,500</td>
		</tr>
	</tbody>
</table>
```

The caption and headers provide information that CSS cannot supply automatically.

### Progress and Meter

Use `<progress>` for task completion and `<meter>` for measurements.

Provide meaningful labels for both elements.

```html
<label for="upload-progress">Upload Progress</label>
<progress id="upload-progress" value="65" max="100"></progress>
```

```html
<label for="storage-usage">Storage Usage</label>
<meter id="storage-usage" value="70" min="0" max="100"></meter>
```

T'Pico supplies their visual styling, but the browser and application determine the associated values and meanings.

## Loading States

T'Pico uses `aria-busy="true"` to display CSS-based loading indicators.

```html
<p aria-busy="true">
	Loading results...
</p>
```

The attribute communicates that an element is being updated.

However, it does not automatically announce a loading message or disable interaction.

For example, a button with `aria-busy="true"` receives a spinner and has pointer interaction suppressed by T'Pico.

Keyboard activation may still be possible.

Applications must prevent duplicate submissions and manage the underlying operation when necessary.

### Completing an Operation

When an operation finishes, the application should clear the busy state.

```html
<p aria-busy="false">
	Results loaded successfully.
</p>
```

For dynamically updated status messages, applications can also use an appropriate live region.

```html
<p role="status">
	Results loaded successfully.
</p>
```

T'Pico does not implement the application logic responsible for updating these values.

## Accessibility Testing

T'Pico's semantic approach provides a foundation, but testing remains essential.

Developers should evaluate their applications using a combination of automated checks and manual testing.

### Recommended Testing Checklist

- [ ] All interactive elements are reachable using the keyboard.
- [ ] Focus indicators remain clearly visible.
- [ ] Buttons and links have meaningful accessible names.
- [ ] Forms include labels and understandable validation messages.
- [ ] Headings follow a logical hierarchy.
- [ ] Navigation landmarks are appropriately identified.
- [ ] Modals have accessible names and expected focus behavior.
- [ ] Dropdowns and accordions can be used without a mouse.
- [ ] Content remains usable at increased zoom and text sizes.
- [ ] Text and interface colors meet applicable contrast requirements.
- [ ] Important information is not communicated through color alone.
- [ ] Animations respect reduced-motion preferences.
- [ ] Custom controls remain usable in forced-colors mode.
- [ ] Light and dark themes are both tested.
- [ ] RTL interfaces are tested when the application supports RTL languages.

Automated tools can identify some accessibility problems, but they cannot verify the quality of every interaction, label, or content relationship.

Manual keyboard testing and testing with assistive technologies remain important.

### WCAG

T'Pico is developed with accessibility considerations in mind, including principles reflected in WCAG 2.2.

However, the framework does not claim automatic WCAG 2.2 AA conformance.

A conforming website must satisfy the applicable requirements across its content, functionality, and complete user experience.

The application developer is responsible for evaluating those requirements.

For more information, consult the [W3C Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/).

## Customization Considerations

T'Pico exposes CSS custom properties for colors, spacing, focus indicators, and other design values.

For example:

```css
:root {
	--t-pico-outline-width: 0.1875rem;
}
```

This increases the width used by many focus indicators.

Developers can also customize semantic colors:

```css
:root {
	--t-pico-primary: light-dark(
		oklch(40% 0.15 250),
		oklch(75% 0.12 250)
	);
}
```

However, customizations should be reviewed for accessibility.

A design that works with the default palette may become difficult to use after changing colors, font sizes, spacing, or interaction states.

Whenever application CSS overrides framework defaults, developers should verify the resulting behavior.

See [CSS Variables](CSS-Variables) for additional information.

## Source Files

T'Pico's accessibility-related behavior is distributed throughout the framework rather than contained in a single stylesheet.

Important files include:

| File | Responsibility |
|---|---|
| `src/core/accessibility.css` | Disabled cursors and reduced-motion rules |
| `src/core/root.css` | Responsive typography and focus width tokens |
| `src/themes/color-scheme.css` | Light and dark color-scheme selection |
| `src/themes/colors.css` | Semantic colors and focus colors |
| `src/elements/link.css` | Link focus and current-state styling |
| `src/elements/button.css` | Button focus and disabled states |
| `src/elements/form/form.css` | Form control focus and disabled states |
| `src/elements/form/validation.css` | Explicit valid and invalid styling |
| `src/components/accordion.css` | Disclosure focus and reduced-motion transitions |
| `src/components/dropdown.css` | Dropdown focus indicators |
| `src/components/modal.css` | Dialog appearance and transitions |
| `src/components/offcanvas.css` | Direction-aware panel transitions |
| `src/components/loading.css` | Busy-state indicators |
| `src/components/navigation.css` | Current navigation states and forced-colors borders |
| `src/components/toolbar.css` | Toggle focus and forced-colors styling |

These files work together to provide T'Pico's accessibility-related presentation.

The source code remains the authoritative reference for the framework's implemented behavior.

## Related Documentation

- [Philosophy](Philosophy) - Understand T'Pico's semantic HTML and accessibility principles.
- [Forms](Forms) - Learn about labels, validation, and native form controls.
- [Navigation](Navigation) - Explore landmarks, current items, and nested navigation.
- [Modal](Modal) - Understand native dialog accessibility.
- [Themes and Palettes](Themes-and-Palettes) - Learn about color schemes.
- [Browser Support](Browser-Support) - Review supported browser capabilities and limitations.
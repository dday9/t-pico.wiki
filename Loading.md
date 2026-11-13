# Loading

T'Pico provides a loading indicator using the standard `aria-busy` attribute.

The component displays a CSS-based spinner to indicate that content is being loaded, updated, or processed.

Unlike many CSS frameworks, T'Pico does not require a loading class, additional HTML elements, SVG icons, or JavaScript to render the indicator.

Simply apply `aria-busy="true"` to a supported element.

## Basic Loading Indicator

The simplest loading indicator uses an ordinary HTML element with `aria-busy="true"`.

```html
<p aria-busy="true">Loading content...</p>
```

T'Pico automatically inserts a circular spinner before the element's content.

The spinner uses the framework's muted text color and includes spacing between itself and the text.

When the loading process finishes, remove the attribute or change its value to `false`.

```html
<p aria-busy="false">Content loaded successfully.</p>
```

The spinner disappears automatically.

### How It Works

T'Pico identifies loading elements using the following selector:

```css
:where([aria-busy="true"]:not(input, select, textarea, html, form)) {
	white-space: nowrap;
}
```

The spinner itself is generated using the `::before` pseudo-element.

Its appearance consists of a circular border with one transparent segment.

```css
:where([aria-busy="true"]:not(input, select, textarea, html, form))::before {
	border: 0.16em solid currentColor;
	border-inline-end-color: transparent;
	border-radius: 50%;
	box-sizing: border-box;
	color: var(--t-pico-muted-color);
	content: "";
	display: inline-block;
	height: 1em;
	vertical-align: -0.125em;
	width: 1em;
}
```

This creates a spinner that scales relative to the element's font size.

No image assets or icon libraries are required.

## Loading States

The `aria-busy` attribute communicates whether an element is currently being updated.

| Attribute | Behavior |
|---|---|
| `aria-busy="true"` | Displays the loading indicator on supported elements |
| `aria-busy="false"` | Does not display the loading indicator |
| Attribute omitted | Does not display the loading indicator |

The value must be explicitly set to `"true"` for T'Pico's loading styles to apply.

For example:

```html
<p aria-busy="true">Loading...</p>
```

The following does not activate the spinner:

```html
<p aria-busy="false">Ready</p>
```

The `aria-busy` attribute also communicates information to assistive technologies. It is not merely a CSS styling attribute.

It should accurately reflect whether the element or its content is being updated.

## Loading Buttons

T'Pico supports loading indicators on native buttons.

```html
<button type="button" aria-busy="true">
	Processing...
</button>
```

The spinner appears before the button's text.

Unlike ordinary loading indicators, button spinners inherit the button's text color rather than using the muted color.

This ensures that the spinner remains visible against the button's primary background.

### Submit Buttons

Loading indicators can also appear on submit buttons.

```html
<form action="/save" method="post">
	<label for="title">Title</label>
	<input type="text" id="title" name="title" required>

	<button type="submit" aria-busy="true">
		Saving...
	</button>
</form>
```

This demonstrates the appearance of a busy submit button.

T'Pico does not automatically change the button's text or manage the loading state.

Application logic must update the attribute when the operation begins and ends.

### Pointer Interaction

T'Pico applies the following styling to busy buttons and certain other interactive elements:

```css
:where(:is(a, button, [role="button"])[aria-busy="true"]) {
	pointer-events: none;
}
```

This prevents ordinary pointer interaction with the busy element.

However, **`pointer-events: none` does not fully disable an interactive control.**

For example, a busy button may still be activated through keyboard input or application code.

Applications must prevent duplicate submissions or repeated operations when necessary.

Use the native `disabled` attribute when an actual disabled button state is required.

## Loading Links

T'Pico can also display loading indicators on anchors.

```html
<a href="/reports" aria-busy="true">
	Preparing Report...
</a>
```

The spinner uses the muted color by default, while the link retains its normal styling.

As with buttons, T'Pico prevents pointer interaction while the anchor has `aria-busy="true"`.

However, this does not fully disable the link.

Keyboard navigation and activation may remain possible.

### Link Semantics

Links should represent navigation.

Use a loading state on a link only when it accurately describes an operation associated with that link.

For example, a link might temporarily indicate that a downloadable report is being prepared.

If the operation is an action rather than navigation, a native `<button>` is generally more appropriate.

## Loading Other Elements

The loading indicator is not restricted to buttons and links.

It can be applied to other supported elements, including paragraphs, spans, divisions, and articles.

### Paragraph

```html
<p aria-busy="true">
	Retrieving account information...
</p>
```

### Inline Text

```html
<p>
	Connection status:
	<span aria-busy="true">Connecting...</span>
</p>
```

The spinner appears immediately before the span's text.

### Article

```html
<article aria-busy="true">
	Loading the latest announcements...
</article>
```

The article retains its normal card styling while displaying the loading indicator.

### Important Layout Consideration

T'Pico applies `white-space: nowrap` to elements with an active loading indicator.

This keeps the spinner and its associated text together.

However, the property is inherited by descendants and can affect text wrapping in larger containers.

For this reason, loading indicators generally work best on short status messages or compact interactive elements.

For complex sections containing substantial content, consider placing the spinner on a dedicated status element rather than the entire container.

## Empty Loading Indicators

T'Pico also supports loading indicators on empty elements.

```html
<p aria-busy="true"></p>
```

When the element is empty, T'Pico applies:

```css
:where([aria-busy="true"]:not(input, select, textarea, html, form):empty) {
	text-align: center;
}
```

This centers the spinner within an appropriate block-level element.

Because there is no accompanying text, the framework does not add the usual spacing after the spinner.

### Accessibility Considerations

A spinner without visible text may not adequately communicate what is happening.

The CSS-generated spinner is decorative and does not automatically provide a meaningful status announcement.

When possible, include visible text such as:

```html
<p aria-busy="true">Loading results...</p>
```

If a visual-only spinner is necessary, provide an accessible status message elsewhere in the interface.

## Elements Without Spinner Styling

T'Pico deliberately excludes certain elements from its loading indicator selectors.

These are:

- `<input>`
- `<select>`
- `<textarea>`
- `<html>`
- `<form>`

For example:

```html
<input type="text" aria-busy="true">
```

T'Pico does not insert a spinner into this input.

Likewise:

```html
<form aria-busy="true">
	<!-- Form controls -->
</form>
```

The form itself does not receive a CSS-generated spinner.

However, the `aria-busy` attribute can still communicate meaningful accessibility information on these elements.

### Loading a Form

To display a loading indicator for a form, use an appropriate child element.

```html
<form action="/search" method="get">
	<label for="query">Search</label>
	<input type="search" id="query" name="q">

	<button type="submit" aria-busy="true">
		Searching...
	</button>
</form>
```

The button displays the spinner while the input remains visually unchanged.

If the entire form's content is being updated, application logic may also set `aria-busy` on the form itself to communicate that state.

### Input-Based Buttons

Native input-based buttons are also excluded from the spinner rules.

For example:

```html
<input type="submit" value="Submitting..." aria-busy="true">
```

This element does not receive T'Pico's spinner or its loading-specific pointer-event restriction.

Use a native `<button>` when you want the built-in loading appearance.

## Spinner Appearance

T'Pico's spinner is intentionally minimal.

It uses:

| Property | Value |
|---|---|
| Size | `1em` by `1em` |
| Border thickness | `0.16em` |
| Border radius | `50%` |
| Default color | `--t-pico-muted-color` |
| Button color | Inherits button text color |
| Animation | Continuous rotation |
| Animation duration | `0.75s` |
| Timing function | `linear` |

The spinner scales automatically with the surrounding font size.

### Text Spacing

When the loading element contains content, T'Pico adds spacing after the spinner.

```css
:where([aria-busy="true"]:not(input, select, textarea, html, form):not(:empty))::before {
	margin-inline-end: calc(var(--t-pico-spacing) * 0.5);
}
```

This produces a gap equal to half the framework's standard spacing variable.

The logical `margin-inline-end` property helps the spacing adapt to the document's writing direction.

Complete RTL parity with Pico CSS is not guaranteed.

## Animation and Reduced Motion

T'Pico uses CSS animation to rotate the spinner.

The animation is defined as:

```css
@keyframes t-pico-loading {
	to {
		transform: rotate(1turn);
	}
}
```

The animation is applied only when the user has not requested reduced motion.

```css
@media (prefers-reduced-motion: no-preference) {
	:where([aria-busy="true"]:not(input, select, textarea, html, form))::before {
		animation: t-pico-loading 0.75s linear infinite;
	}
}
```

### Reduced Motion

When the user's operating system requests reduced motion, the spinner does not rotate.

The circular indicator remains visible but stationary.

This preserves the loading indicator's appearance without introducing unnecessary motion.

T'Pico does not use JavaScript to detect or manage motion preferences.

## Customizing Loading Indicators

The Loading component uses existing T'Pico variables rather than introducing a separate collection of loading-specific design tokens.

| Variable | Purpose |
|---|---|
| `--t-pico-muted-color` | Default spinner color |
| `--t-pico-spacing` | Spacing between spinner and content |
| `--t-pico-primary-inverse` | Primary button foreground and inherited spinner color |

The spinner's size, border thickness, and animation duration are currently defined directly in the component's CSS.

These values can be overridden with application-specific CSS.

### Changing Spinner Color

To use the primary accent color for paragraph loading indicators:

```css
p[aria-busy="true"]::before {
	color: var(--t-pico-primary);
}
```

This affects loading indicators on paragraphs without changing button spinners.

### Changing Spinner Size

To make loading indicators slightly larger:

```css
[aria-busy="true"]::before {
	height: 1.25em;
	width: 1.25em;
}
```

The spinner's dimensions remain relative to the element's font size.

### Changing Border Thickness

```css
[aria-busy="true"]::before {
	border-width: 0.2em;
}
```

A thicker border produces a more prominent loading indicator.

### Changing Animation Speed

To make the spinner rotate more slowly:

```css
@media (prefers-reduced-motion: no-preference) {
	[aria-busy="true"]::before {
		animation-duration: 1.25s;
	}
}
```

The media query preserves T'Pico's reduced-motion behavior.

### Customizing One Loading Indicator

An application can target a specific element using an ordinary HTML ID.

```html
<p id="report-status" aria-busy="true">
	Generating report...
</p>
```

```css
#report-status::before {
	color: var(--t-pico-primary);
	height: 1.25em;
	width: 1.25em;
}
```

T'Pico does not require IDs or classes for its default styling, but application-specific selectors are permitted.

## Loading vs. Progress

T'Pico supports both loading indicators and native progress elements.

Although they can represent related operations, they communicate different information.

| Feature | Loading Indicator | Progress |
|---|---|---|
| HTML | `aria-busy="true"` | `<progress>` |
| Purpose | Indicates an ongoing update | Represents task completion |
| Known completion value | Not required | Optional |
| Appearance | Circular spinner | Progress bar |
| Native element | No dedicated element | `<progress>` |
| Animation | Spinner rotation | Indeterminate animation when appropriate |

### When to Use Loading

Use `aria-busy="true"` when an element or section is being updated and the completion percentage is unknown or unnecessary.

```html
<p aria-busy="true">Retrieving data...</p>
```

### When to Use Progress

Use `<progress>` when communicating the completion of a task.

```html
<label for="upload-progress">Upload Progress</label>
<progress id="upload-progress" value="65" max="100"></progress>
```

When progress cannot be measured, the native progress element can be indeterminate.

```html
<label for="download-progress">Downloading</label>
<progress id="download-progress"></progress>
```

Choose the element or attribute that best communicates the application's actual state.

See [Content](Content) for additional information about native progress elements.

## Accessibility Considerations

The `aria-busy` attribute is an accessibility state that indicates an element is being updated.

It helps assistive technologies understand that changes may be incomplete.

When used with ARIA live regions, it can also help delay announcements until a set of updates has finished.

However, `aria-busy` does not automatically create a spoken loading announcement.

### Communicating Status

Provide clear textual information about the operation.

```html
<p aria-busy="true">
	Loading search results...
</p>
```

This communicates more information than an unlabeled spinner alone.

For applications with dynamic content, an appropriate live region can announce important status changes.

For example:

```html
<p role="status">
	Search results updated successfully.
</p>
```

The application is responsible for updating the status text when the operation finishes.

### Updating the Busy State

When an operation begins, set `aria-busy="true"` on the element being updated.

When the operation finishes, set `aria-busy="false"` or remove the attribute.

Leaving an element permanently marked as busy can provide misleading information to assistive technology users.

### General Recommendations

When using T'Pico's loading indicators:

- Use `aria-busy` only when an element is genuinely being updated.
- Provide meaningful status text whenever possible.
- Do not rely on the spinner alone to communicate important information.
- Prevent duplicate operations when necessary.
- Remember that `pointer-events: none` does not disable keyboard interaction.
- Preserve visible focus indicators.
- Respect reduced-motion preferences.
- Avoid applying `white-space: nowrap` unnecessarily to large content regions.
- Clear the busy state when the operation finishes.

T'Pico handles the spinner's appearance, but the consuming application is responsible for managing the underlying operation and its state.

## Browser Considerations

T'Pico's Loading component relies on widely supported CSS features, including:

| Feature | Purpose |
|---|---|
| `::before` | Generates the spinner |
| CSS borders | Creates the circular indicator |
| `@keyframes` | Defines spinner rotation |
| `prefers-reduced-motion` | Controls animation |
| Logical margins | Provides direction-aware spacing |
| `:empty` | Detects empty loading elements |
| `pointer-events` | Suppresses pointer interaction on selected controls |

The component does not require modern HTML interaction APIs such as Popover or Dialog.

Its appearance should remain relatively consistent across evergreen browsers.

The animation is intentionally disabled when the user requests reduced motion.

No JavaScript animation fallback is provided.

## Source Files

The Loading component is defined in:

```text
src/components/loading.css
```

Related styling is provided by:

- `src/core/accessibility.css` - Reduced-motion adjustments.
- `src/core/root.css` - Shared spacing and typography variables.
- `src/themes/colors.css` - Semantic colors, including muted text colors.
- `src/elements/button.css` - Button appearance and interaction states.
- `src/elements/progress.css` - Native progress indicators.

The Loading component is included in all T'Pico distribution stylesheets and does not require additional dependencies.
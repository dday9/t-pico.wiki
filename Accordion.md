# Accordion

T'Pico provides an accordion component using the native HTML `<details>` and `<summary>` elements.

Accordions allow users to expand and collapse sections of content without requiring JavaScript, custom classes, or framework-specific attributes.

T'Pico enhances the native elements with consistent spacing, colors, focus indicators, chevron icons, and optional transitions.

## Basic Accordion

An accordion consists of a `<details>` element containing a `<summary>` followed by its expandable content.

```html
<details>
	<summary>What is T'Pico?</summary>
	<p>
		T'Pico is a modern, classless CSS framework
		for semantic HTML.
	</p>
</details>
```

The `<summary>` element acts as the interactive control.

Clicking it toggles the visibility of the remaining content. Keyboard users can activate it using Enter or Space.

T'Pico automatically adds a chevron icon to the summary. The chevron rotates to indicate whether the accordion is expanded or collapsed.

No JavaScript is necessary.

## Multiple Accordions

Multiple `<details>` elements can be placed together to create a collection of expandable sections.

```html
<details>
	<summary>Getting Started</summary>
	<p>
		Download T'Pico and include the stylesheet
		in your HTML document.
	</p>
</details>

<details>
	<summary>Color Palettes</summary>
	<p>
		T'Pico includes 20 color palettes with
		light and dark theme support.
	</p>
</details>

<details>
	<summary>Components</summary>
	<p>
		T'Pico provides components based on
		native HTML elements and browser APIs.
	</p>
</details>
```

By default, each accordion operates independently.

Opening one accordion does not automatically close another. Multiple sections can remain expanded simultaneously.

## Initially Expanded Accordions

Add the native `open` attribute to display an accordion's content when the page loads.

```html
<details open>
	<summary>Getting Started</summary>
	<p>
		This content is visible when the page loads.
	</p>
</details>
```

The browser controls the open state.

When the accordion is expanded, T'Pico adjusts the summary spacing and rotates the chevron to indicate the current state.

### The Open Attribute

The `open` attribute is a boolean HTML attribute.

Its presence indicates that the accordion is expanded.

The following are equivalent:

```html
<details open>
	<summary>Example</summary>
	<p>Expanded content.</p>
</details>
```

```html
<details open="">
	<summary>Example</summary>
	<p>Expanded content.</p>
</details>
```

To make the accordion initially collapsed, omit the attribute entirely.

Using `open="false"` does not collapse the accordion because the attribute is still present.

## Exclusive Accordions

Modern HTML supports mutually exclusive accordion groups through the `name` attribute.

When multiple `<details>` elements share the same `name`, the browser allows only one of them to remain expanded at a time.

```html
<section>
	<h2>Frequently Asked Questions</h2>

	<details name="faq">
		<summary>Does T'Pico require JavaScript?</summary>
		<p>
			No. T'Pico uses CSS and native browser
			capabilities for its components.
		</p>
	</details>

	<details name="faq">
		<summary>Does T'Pico support dark mode?</summary>
		<p>
			Yes. Every palette supports light
			and dark color schemes.
		</p>
	</details>

	<details name="faq">
		<summary>Can I customize T'Pico?</summary>
		<p>
			Yes. T'Pico exposes CSS custom properties
			for colors, spacing, typography, and more.
		</p>
	</details>
</section>
```

When the user opens one section, the browser automatically closes any other open section belonging to the same group.

This behavior does not require JavaScript or additional T'Pico styling.

### Multiple Independent Groups

Different groups can coexist on the same page.

```html
<details name="account">
	<summary>Account Settings</summary>
	<p>Account settings content.</p>
</details>

<details name="account">
	<summary>Account Security</summary>
	<p>Account security content.</p>
</details>

<details name="billing">
	<summary>Payment Methods</summary>
	<p>Payment method information.</p>
</details>

<details name="billing">
	<summary>Billing History</summary>
	<p>Billing history information.</p>
</details>
```

The `account` and `billing` groups operate independently.

Opening an accordion in one group does not affect the other group.

If multiple elements in the same group have the `open` attribute, only the first one in document order will remain expanded.

For clarity and valid document structure, keep related accordion groups together and avoid nesting a `<details>` element inside another element belonging to the same named group.

## Button-Styled Accordions

T'Pico supports an alternative appearance using `role="button"` on the `<summary>` element.

```html
<details>
	<summary role="button">Show More Information</summary>
	<p>
		Additional information is displayed
		when the accordion is expanded.
	</p>
</details>
```

The summary receives T'Pico's primary button styling, including its background, border, padding, and text colors.

The chevron remains visible and adapts to the button's appearance.

### How It Differs

| Feature | Standard Summary | Button-Styled Summary |
|---|---|---|
| Markup | `<summary>` | `<summary role="button">` |
| Appearance | Text with chevron | Full-width primary button |
| Chevron | Standard icon | High-contrast icon |
| Keyboard interaction | Native | Native |
| JavaScript required | No | No |

Both variations use the same underlying `<details>` behavior.

The button-styled version is useful when the expandable control should have greater visual prominence.

### Semantic Considerations

The `<summary>` element already provides native disclosure-button behavior.

Adding `role="button"` is therefore not necessary for basic accessibility. T'Pico uses this explicit role as an optional styling hook for the button appearance.

Use the standard summary when the regular disclosure appearance is sufficient.

## Accordion Content

The content inside `<details>` can contain most ordinary HTML elements.

For example:

```html
<details>
	<summary>Installation Instructions</summary>

	<p>
		Follow these steps to install T'Pico:
	</p>

	<ol>
		<li>Download the distribution stylesheet.</li>
		<li>Add the stylesheet to your project.</li>
		<li>Reference it in your HTML document.</li>
	</ol>

	<pre><code>&lt;link rel="stylesheet" href="/css/t-pico.min.css"&gt;</code></pre>
</details>
```

T'Pico applies its normal element styling to the content.

The framework also adds spacing below the summary when the accordion is expanded, separating the interactive heading from its content.

### Nested Content

An accordion can contain headings, lists, paragraphs, code blocks, images, forms, and other elements.

However, avoid placing interactive controls inside the `<summary>` itself.

The summary should provide a clear, concise description of the content that will be revealed.

## Visual States

T'Pico automatically adjusts the summary appearance based on its interaction state.

### Collapsed

When the accordion is closed:

- The summary uses the normal text color.
- The chevron points toward the collapsed direction.
- The expandable content is hidden by the browser.

### Expanded

When the accordion is open:

- The summary uses a muted text color when it is not focused.
- The chevron rotates to indicate the expanded state.
- Additional spacing separates the summary from the content.

### Focus

T'Pico provides visible focus styling for keyboard navigation.

Standard summaries receive a primary-colored focus outline and text color when `:focus-visible` applies.

Button-styled summaries use the framework's button focus styling.

These states are implemented using CSS rather than JavaScript.

## Transitions and Reduced Motion

T'Pico includes optional transitions to make accordion interactions feel more natural.

When the user has not requested reduced motion, the framework enables transitions for:

- Summary text colors.
- Chevron rotation.
- The appearance and disappearance of expandable content.

The content transition uses the modern `::details-content` pseudo-element with opacity and discrete `content-visibility` transitions.

The default content fade duration is:

```css
--t-pico-accordion-fade-duration: 0.15s;
```

### Reduced Motion

T'Pico enables its accordion content transitions only when the browser matches:

```css
@media (prefers-reduced-motion: no-preference) {
	/* Accordion transitions */
}
```

When a user requests reduced motion, these optional accordion transitions are not applied.

The accordion continues to open and close using native browser behavior.

### Browser Differences

The `::details-content` pseudo-element and discrete visibility transitions are modern CSS features.

Browsers that do not support these capabilities may open and close accordion content without the fade effect.

T'Pico accepts these differences rather than providing JavaScript animation fallbacks.

The underlying disclosure interaction remains native HTML.

## Customizing Accordions

T'Pico exposes several CSS custom properties for accordion styling.

| Variable | Purpose |
|---|---|
| `--t-pico-accordion-close-summary-color` | Collapsed summary text color |
| `--t-pico-accordion-open-summary-color` | Expanded summary text color |
| `--t-pico-accordion-active-summary-color` | Focused summary text color |
| `--t-pico-accordion-fade-duration` | Content transition duration |
| `--t-pico-icon-chevron` | Chevron icon |
| `--t-pico-spacing` | Spacing between the summary and content |
| `--t-pico-transition` | Shared transition timing |

### Changing Summary Colors

The accordion-specific color variables are declared directly on `<details>`.

Therefore, override them on that element rather than on `:root`.

```css
details {
	--t-pico-accordion-active-summary-color: var(--t-pico-primary);
	--t-pico-accordion-close-summary-color: var(--t-pico-color);
	--t-pico-accordion-open-summary-color: var(--t-pico-muted-color);
}
```

These values affect ordinary summaries.

Button-styled summaries use the framework's button colors.

### Changing the Fade Duration

To make the content fade more slowly:

```css
details {
	--t-pico-accordion-fade-duration: 0.3s;
}
```

The variable is used only when the user's motion preference permits the transition and the browser supports the necessary CSS features.

### Changing the Chevron

T'Pico uses the shared `--t-pico-icon-chevron` variable for the accordion indicator.

The same icon variable is also used by other elements, including select menus and dropdowns.

To customize the accordion icon without affecting those elements, override the variable directly on `<details>`.

```css
details {
	--t-pico-icon-chevron: url("/images/custom-chevron.svg");
}
```

The replacement image should be appropriate for the existing dimensions and rotation behavior.

For button-styled summaries, T'Pico also applies an icon filter to provide contrast against the button background.

### Customizing a Specific Accordion

Applications can target a particular accordion using standard CSS selectors.

```html
<details id="advanced-options">
	<summary>Advanced Options</summary>
	<p>Additional configuration options.</p>
</details>
```

```css
#advanced-options {
	--t-pico-accordion-close-summary-color: var(--t-pico-primary);
}
```

T'Pico does not require classes or custom attributes, but applications remain free to use their own selectors for specialized styling.

## Accessibility Considerations

The native `<details>` and `<summary>` elements provide the foundation for accessible disclosure interactions.

The browser exposes the expanded or collapsed state to assistive technologies and manages keyboard activation.

When building accordions:

- Use `<summary>` as the first child of `<details>`.
- Give each summary clear, descriptive text.
- Preserve native keyboard interaction.
- Avoid placing additional interactive controls inside a summary.
- Use the `name` attribute when only one section in a group should remain open.
- Keep related accordion groups together and provide a descriptive heading when appropriate.
- Do not use accordions to hide information that users must see before completing an important action.
- Preserve visible focus indicators.
- Respect reduced-motion preferences.

There is generally no need to add `aria-expanded` or `aria-controls` to native disclosure elements.

The browser already provides the relevant semantics and manages the disclosure state.

Using native HTML avoids the need for custom JavaScript to synchronize visual state and accessibility attributes.

## Source File

T'Pico's accordion implementation is defined in:

```text
src/components/accordion.css
```

The shared chevron icon is defined in:

```text
src/elements/form/icons.css
```

Button-styled summaries also use the styles defined in:

```text
src/elements/button.css
```

The accordion component is included in all T'Pico distribution stylesheets and does not require additional CSS or JavaScript dependencies.
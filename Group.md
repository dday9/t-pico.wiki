# Group

T'Pico provides a group component for arranging related form controls and buttons into a single, visually connected interface.

The component uses standard HTML elements and ARIA roles rather than framework-specific classes or attributes.

Two roles are supported:

- `role="group"` - Groups related interactive controls.
- `role="search"` - Identifies a search interface.

Both receive the same fundamental layout, spacing, border-radius adjustments, and focus handling.

T'Pico also provides additional styling for search groups to give them a pill-shaped appearance.

## Basic Group

Use `role="group"` to arrange related controls horizontally.

```html
<div role="group" aria-label="Document actions">
	<button type="button">Save</button>
	<button type="button">Duplicate</button>
	<button type="button">Delete</button>
</div>
```

T'Pico automatically:

- Arranges the controls horizontally using flexbox.
- Removes the space between adjacent controls.
- Adjusts the corners to create a connected appearance.
- Prevents overlapping borders from appearing doubled.
- Applies coordinated focus styling.
- Makes the group occupy the available width.

The example demonstrates the appearance of grouped actions. The buttons still require application logic to perform their respective operations.

### Group Semantics

The `role="group"` attribute identifies a set of related elements.

When using this role, provide an accessible name through `aria-label` or `aria-labelledby` when necessary to explain the relationship between the controls.

Do not apply `role="group"` to unrelated elements simply to achieve a particular visual layout.

T'Pico uses this semantic attribute as a styling hook, but its accessibility meaning should remain appropriate.

## Grouped Form Controls

Groups can combine text inputs, selects, and buttons.

### Input with Button

A common example is a text field with an associated action.

```html
<label for="coupon-code">Coupon Code</label>

<div role="group" aria-label="Apply coupon">
	<input
		type="text"
		id="coupon-code"
		name="coupon_code"
		placeholder="Enter coupon code"
	>
	<button type="button">Apply</button>
</div>
```

The input expands to occupy the available space, while the button sizes according to its content.

The adjacent corners are squared off, making the two controls appear connected.

T'Pico also adjusts the button's horizontal padding to provide a comfortable target.

The Apply button must be connected to application logic to validate or apply the coupon.

### Select with Button

The same pattern works with a native select.

```html
<label for="export-format">Export Format</label>

<div role="group" aria-label="Export options">
	<select id="export-format" name="format">
		<option value="csv">CSV</option>
		<option value="json">JSON</option>
		<option value="xml">XML</option>
	</select>

	<button type="button">Export</button>
</div>
```

The select retains its native interaction behavior.

T'Pico handles the layout and appearance of the combined controls.

### Multiple Controls

Groups can contain more than two controls.

```html
<div role="group" aria-label="Record actions">
	<button type="button">Create</button>
	<button type="button">Edit</button>
	<button type="button">Delete</button>
</div>
```

The first and last controls retain their outer rounded corners.

Controls between them have their adjacent corners removed, producing a continuous group.

The controls are arranged in their HTML document order.

## Search Groups

T'Pico also supports `role="search"` for search interfaces.

Unlike `role="group"`, the search role identifies a search landmark.

Use it only when the contained controls provide search functionality.

### Basic Search

```html
<label for="site-search">Search Documentation</label>

<form role="search" aria-label="Site search" action="/search" method="get">
	<input
		type="search"
		id="site-search"
		name="q"
		placeholder="Search..."
		required
	>

	<button type="submit">Search</button>
</form>
```

T'Pico automatically combines the search field and submit button into a single horizontal interface.

The search input includes its built-in search icon.

The search group has a pill-shaped appearance, with rounded corners at the beginning and end of the combined controls.

The form uses native HTML submission behavior. The `/search` endpoint must exist in the consuming application for the example to return search results.

### Search Without a Button

The search role can also be used with a single search input.

```html
<label for="product-search">Search Products</label>

<form role="search" aria-label="Product search" action="/products" method="get">
	<input
		type="search"
		id="product-search"
		name="query"
		placeholder="Search products..."
	>
</form>
```

The input retains its search-specific styling.

Users can submit the form using Enter when the browser's implicit submission rules permit it.

The search role provides appropriate landmark semantics, while the input's label identifies the field.

### Search vs. Group

Although T'Pico styles these roles similarly, they communicate different meanings.

| Role | Purpose | Typical Example |
|---|---|---|
| `group` | Related interactive controls | Input and action button |
| `search` | Search functionality | Search field and submit button |

Do not use `role="search"` for an ordinary group of buttons simply to obtain rounded corners.

The styling should follow the meaning of the content, not determine it.

## HTML Structure

T'Pico applies group styling to elements that match:

```css
:where([role="group"], [role="search"]) {
	/* Group container styling */
}
```

The framework then applies layout adjustments to their direct children.

```css
:where(:is([role="group"], [role="search"]) > *) {
	flex: 1 1 auto;
	margin-block-end: 0;
	position: relative;
}
```

The direct-child relationship is important.

### Correct Structure

```html
<div role="group" aria-label="Actions">
	<button type="button">Previous</button>
	<button type="button">Next</button>
</div>
```

Both buttons receive the connected appearance.

### Nested Elements

```html
<div role="group" aria-label="Actions">
	<div>
		<button type="button">Previous</button>
	</div>
	<div>
		<button type="button">Next</button>
	</div>
</div>
```

In this example, the wrapper elements are the group's direct children.

The group applies its border-radius adjustments to those wrappers rather than directly to the buttons.

Consequently, the buttons may not receive the intended connected appearance.

For predictable results, place the controls directly inside the group.

### Labels

When grouping text inputs, it is generally preferable to place their visible labels outside the group, using matching `for` and `id` attributes.

This prevents label elements from participating as additional flex items in the connected control layout.

## Group Layout

T'Pico uses `inline-flex` for the group container.

The relevant properties include:

```css
display: inline-flex;
width: 100%;
```

This allows the group to behave as an inline-level flex container while occupying the available width.

### Child Sizing

Direct children receive:

```css
flex: 1 1 auto;
```

This allows their sizes to respond to the available space.

Buttons and button-like controls receive additional rules that set their width to `auto`, overriding the full-width behavior used by ordinary form buttons.

The framework also increases horizontal padding for grouped buttons.

### Connected Borders

T'Pico uses logical border-radius properties to remove the interior rounded corners.

For example:

```css
:where(:is([role="group"], [role="search"]) > :not(:first-child)) {
	border-end-start-radius: 0;
	border-start-start-radius: 0;
}

:where(:is([role="group"], [role="search"]) > :not(:last-child)) {
	border-end-end-radius: 0;
	border-start-end-radius: 0;
}
```

These rules preserve rounded corners on the outside edges of the group.

The framework also applies a negative inline margin to certain adjacent controls, preventing their borders from creating doubled separators.

Using logical properties helps the component adapt to the document's writing direction.

However, complete right-to-left compatibility is not guaranteed.

### Responsive Considerations

Groups use a single horizontal flex layout.

They do not automatically wrap their controls onto additional rows.

Groups containing several controls or long labels may become difficult to use on narrow screens.

For these situations, consider using fewer grouped controls or implementing an application-specific responsive layout.

Avoid relying on a long horizontal group when the controls need substantially more space than the available viewport.

## Search Group Appearance

Search groups use the same basic styling as ordinary groups but receive additional corner adjustments.

The first direct child receives rounded corners at the inline-start side.

The last direct child receives rounded corners at the inline-end side.

These corners use a radius of `5rem`.

For example:

```html
<form role="search" aria-label="Site search" action="/search">
	<input type="search" name="q" aria-label="Search query">
	<button type="submit">Search</button>
</form>
```

The combined result has a pill-shaped appearance.

This behavior is specific to `role="search"`.

Ordinary groups use the framework's standard border-radius variable.

## Focus Behavior

T'Pico provides coordinated focus styling for grouped controls.

Because adjacent controls share a connected appearance, ordinary individual focus outlines can create visually awkward overlaps.

The group component uses CSS to adjust these states.

### Focusing a Button

When a button inside the group receives focus, T'Pico applies a focus shadow to the group container.

The default shadow uses the primary focus color.

The framework also makes applicable input and select borders transparent while the button is focused.

This helps create a continuous focus indicator around the combined control group.

### Focusing an Input

When a supported input or select receives focus, T'Pico uses a more subtle shadow around the group.

The shadow uses a light or dark neutral border color.

At the same time, adjacent buttons receive adjusted shadow variables based on the primary border colors.

This preserves the distinction between an active text field and its associated actions.

### Focus Stacking

Direct children receive relative positioning.

The currently focused direct child receives a higher stacking order:

```css
:where(
	:is([role="group"], [role="search"]) >
	:focus
) {
	z-index: 2;
}
```

This helps prevent adjacent controls from visually covering the focused control's border or other focus styling.

### CSS-Only Focus Detection

T'Pico uses the `:has()` pseudo-class to detect when a descendant button, input, or select has focus.

No JavaScript is needed to synchronize the group's focus appearance.

Note that the component uses `:focus`, so these group-level effects are not limited exclusively to keyboard-generated `:focus-visible` states.

## Grouped Buttons and Native Behavior

T'Pico changes the appearance of grouped controls without changing their native functions.

For example, submit and reset buttons continue to behave according to HTML.

```html
<form action="/settings" method="post">
	<label for="display-name">Display Name</label>
	<input
		type="text"
		id="display-name"
		name="display_name"
		value="Example User"
	>

	<div role="group" aria-label="Form actions">
		<button type="submit">Save</button>
		<button type="reset">Reset</button>
	</div>
</form>
```

The Save button submits the form.

The Reset button restores the form controls to their initial values.

T'Pico does not intercept either action.

The `/settings` endpoint in this example must be implemented by the application.

### Input-Based Buttons

Groups also support native input-based buttons.

```html
<div role="group" aria-label="Actions">
	<input type="button" value="Preview">
	<input type="reset" value="Reset" form="example-form">
</div>
```

T'Pico adjusts the widths of these controls for grouped layouts.

The form association in this example requires a corresponding form with `id="example-form"`.

As with ordinary buttons, input-based controls retain their native behavior.

## Customizing Groups

T'Pico exposes several variables that influence group styling.

| Variable | Purpose |
|---|---|
| `--t-pico-border-radius` | Standard group corner radius |
| `--t-pico-border-width` | Border overlap adjustment |
| `--t-pico-spacing` | Space below the group |
| `--t-pico-transition` | Shadow transition timing |
| `--t-pico-outline-width` | Group focus indicator thickness |
| `--t-pico-primary-focus` | Primary focus color |
| `--t-pico-group-box-shadow` | Group container shadow |
| `--t-pico-group-box-shadow-focus-with-button` | Focus shadow when a button is focused |
| `--t-pico-group-box-shadow-focus-with-input` | Focus shadow when an input or select is focused |

The focus-specific shadow variables are optional customization points. T'Pico provides fallback values when they are not defined.

### Changing the Focus Shadow

For example, to make the button focus indicator thicker:

```css
:where([role="group"], [role="search"]) {
	--t-pico-group-box-shadow-focus-with-button:
		0 0 0 0.25rem var(--t-pico-primary-focus);
}
```

This affects the group's focus shadow when one of its button-like controls receives focus.

### Changing the Input Focus Shadow

```css
:where([role="group"], [role="search"]) {
	--t-pico-group-box-shadow-focus-with-input:
		0 0 0 0.125rem var(--t-pico-muted-border-color);
}
```

This customizes the shadow displayed around the group when a supported input or select receives focus.

### Changing Grouped Button Padding

Grouped buttons use additional horizontal padding.

To make them more compact:

```css
:where([role="group"], [role="search"])
:is(button, input[type="button"], input[type="submit"], [role="button"]) {
	--t-pico-form-element-spacing-horizontal: 1rem;
}
```

This overrides the default grouped-button padding without affecting ordinary buttons outside groups.

Reset inputs have separate sizing rules and do not receive this particular padding override from the group component by default.

### Customizing One Group

Developers can target a specific group using an ordinary HTML ID.

```html
<div id="compact-actions" role="group" aria-label="Actions">
	<button type="button">Edit</button>
	<button type="button">Delete</button>
</div>
```

```css
#compact-actions {
	--t-pico-border-radius: 0.25rem;
	--t-pico-group-box-shadow-focus-with-button:
		0 0 0 0.125rem var(--t-pico-primary-focus);
}
```

Application-specific customizations should be placed in a stylesheet loaded after T'Pico.

See [CSS Variables](CSS-Variables) for more information about cascade layers and variable inheritance.

## Accessibility Considerations

The group component relies on native interactive elements and standard ARIA roles.

When building grouped controls:

- Use `role="group"` only when controls are meaningfully related.
- Provide an accessible name for the group when it helps explain the controls' relationship.
- Use `role="search"` only for genuine search functionality.
- Give each input and button its own accessible name.
- Preserve native keyboard behavior.
- Use `<button>` for actions and `<a>` for navigation.
- Use `<fieldset>` and `<legend>` when grouping related form fields would be more semantically appropriate.
- Preserve visible focus indicators.
- Avoid grouping so many controls that the layout becomes difficult to navigate or understand.

### Grouping Does Not Add Keyboard Behavior

The `role="group"` attribute does not create a specialized composite widget.

For example, a group of buttons does not automatically support arrow-key navigation between its controls.

Users continue to navigate through the buttons using their normal keyboard behavior.

T'Pico does not introduce custom keyboard interaction patterns or JavaScript focus management.

### Search Landmarks

The `role="search"` attribute identifies a search landmark to assistive technologies.

If a page contains multiple search landmarks, provide distinct accessible names when necessary to distinguish them.

For example:

```html
<form role="search" aria-label="Site search" action="/search">
	<input type="search" name="q" aria-label="Site search query">
	<button type="submit">Search</button>
</form>

<form role="search" aria-label="Product search" action="/products">
	<input type="search" name="q" aria-label="Product search query">
	<button type="submit">Search</button>
</form>
```

These names help users identify the purpose of each search interface.

## Browser Considerations

T'Pico's group implementation uses modern CSS features, including:

| Feature | Purpose |
|---|---|
| Flexbox | Horizontal control layout |
| `:where()` | Low-specificity selectors |
| `:is()` | Shared control matching |
| `:has()` | Detecting descendant focus |
| Logical border-radius properties | Connected corners |
| Logical margins | Overlapping adjacent borders |
| `light-dark()` | Theme-aware focus colors |

The component requires no JavaScript.

Its ordinary layout relies on widely supported CSS features, while some focus effects and logical corner handling depend on modern browser support.

T'Pico targets evergreen browsers and does not provide JavaScript compatibility fallbacks.

## Source File

T'Pico's group implementation is defined in:

```text
src/components/group.css
```

Related styling comes from:

- `src/elements/button.css` - Native button styling and interaction states.
- `src/elements/form/form.css` - Shared form-control appearance and spacing.
- `src/elements/form/search.css` - Search input styling and icons.
- `src/elements/form/select.css` - Native select styling.
- `src/themes/colors.css` - Semantic colors.
- `src/core/root.css` - Shared spacing, borders, and transitions.

The Group component is included in all T'Pico distribution stylesheets and does not require additional dependencies.
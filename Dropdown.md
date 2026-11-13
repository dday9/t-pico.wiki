# Dropdown

T'Pico provides a dropdown component using the native HTML Popover API.

Dropdowns allow users to reveal a list of links or actions without requiring JavaScript, custom classes, or framework-specific attributes.

T'Pico enhances native popovers with consistent styling, a chevron indicator, CSS Anchor Positioning, automatic positioning fallbacks, and keyboard focus indicators.

## Basic Dropdown

A dropdown consists of a `<button>` followed immediately by a `<ul>` element with the `popover` attribute.

```html
<button type="button" popovertarget="example-dropdown">
	Options
</button>

<ul id="example-dropdown" popover>
	<li><a href="#profile">Profile</a></li>
	<li><a href="#settings">Settings</a></li>
	<li><a href="#help">Help</a></li>
</ul>
```

The `popovertarget` attribute identifies the popover controlled by the button.

Its value must match the `id` of the corresponding `<ul>` element.

When the user activates the button, the browser opens or closes the popover.

T'Pico automatically provides:

- A neutral-colored dropdown trigger.
- A chevron indicating the dropdown's state.
- A styled popover containing the available options.
- Hover and keyboard focus styling for menu items.
- Positioning relative to the trigger.
- Automatic positioning fallbacks near viewport edges.

No JavaScript is required for opening or closing the dropdown.

## Required HTML Structure

T'Pico identifies dropdown triggers using the following selector:

```css
:where(button[popovertarget]:has(+ ul[popover])) {
	/* Dropdown trigger styling */
}
```

The adjacent sibling combinator (`+`) is important.

It requires the dropdown's `<ul>` element to immediately follow the button.

### Correct Structure

```html
<button type="button" popovertarget="actions">
	Actions
</button>

<ul id="actions" popover>
	<li><a href="#edit">Edit</a></li>
	<li><a href="#view">View</a></li>
</ul>
```

### Incorrect Structure

```html
<button type="button" popovertarget="actions">
	Actions
</button>

<p>Some unrelated content.</p>

<ul id="actions" popover>
	<li><a href="#edit">Edit</a></li>
	<li><a href="#view">View</a></li>
</ul>
```

In the second example, the intervening paragraph prevents T'Pico from applying its dropdown trigger styling.

The browser can still associate the button with the popover, but the button will not receive the framework's dropdown-specific appearance.

### Why Use This Structure?

T'Pico is classless by design.

Rather than requiring markup such as:

```html
<button class="dropdown-toggle">Options</button>
```

The framework recognizes the relationship between the native popover control and its adjacent list.

The component relies on standard HTML attributes and document structure to determine its appearance.

## Dropdown Items

T'Pico supports both anchors and buttons as dropdown items.

Each item should be a direct child of an `<li>` element.

### Navigation Links

Use anchors when selecting an item should navigate to another location.

```html
<button type="button" popovertarget="account-dropdown">
	Account
</button>

<ul id="account-dropdown" popover>
	<li><a href="/account">My Account</a></li>
	<li><a href="/account/settings">Settings</a></li>
	<li><a href="/help">Help</a></li>
</ul>
```

The links retain their native navigation behavior.

### Action Buttons

Use buttons when selecting an item should perform an action.

```html
<button type="button" popovertarget="document-dropdown">
	Document Actions
</button>

<ul id="document-dropdown" popover>
	<li><button type="button">Save</button></li>
	<li><button type="button">Duplicate</button></li>
	<li><button type="button">Delete</button></li>
</ul>
```

T'Pico automatically styles these buttons as dropdown items rather than ordinary primary buttons.

However, these buttons do not perform actions by themselves.

The consuming application must implement the appropriate behavior.

### Mixed Items

Links and buttons can appear together when their purposes are clear.

```html
<button type="button" popovertarget="project-dropdown">
	Project Options
</button>

<ul id="project-dropdown" popover>
	<li><a href="/projects">View Projects</a></li>
	<li><button type="button">Create Project</button></li>
</ul>
```

Use the element that correctly represents each action rather than selecting an element solely for its appearance.

## Opening and Closing Dropdowns

The Popover API manages the dropdown's visibility.

When the `popover` attribute has no value, the browser treats it as `popover="auto"`.

```html
<ul id="example-dropdown" popover>
	<li><a href="#example">Example</a></li>
</ul>
```

This provides several native behaviors.

### Opening

Activating the associated `popovertarget` button opens the dropdown.

Activating the same button again closes it.

### Clicking Outside

An automatic popover can be dismissed by clicking outside the popover.

This is commonly called light dismissal.

### Escape Key

Pressing Escape closes the dropdown in supporting browsers.

The browser also manages focus restoration associated with native popover controls.

### Opening Another Dropdown

By default, opening another independent automatic popover closes the previously open one.

Nested popovers are an exception to this general browser behavior.

T'Pico does not require JavaScript to manage these interactions.

### Closing with a Button

A button can explicitly close its associated popover using `popovertargetaction="hide"`.

```html
<button type="button" popovertarget="example-menu">
	Open Menu
</button>

<ul id="example-menu" popover>
	<li><a href="#settings">Settings</a></li>
	<li>
		<button
			type="button"
			popovertarget="example-menu"
			popovertargetaction="hide"
		>
			Close Menu
		</button>
	</li>
</ul>
```

This behavior is provided natively by the browser.

Note that ordinary action buttons inside a dropdown do not automatically close the popover. Applications must handle that behavior when needed.

## Dropdown Appearance

T'Pico uses a neutral appearance for dropdown triggers rather than the primary button background.

This visually distinguishes dropdown controls from ordinary actions.

### Trigger

The dropdown trigger includes:

- A light or dark theme-aware background.
- A subtle border.
- Muted text color.
- A chevron icon aligned opposite the label.
- Full available width.
- Flexbox alignment between the label and chevron.

The trigger's border changes to the primary accent color on hover or when keyboard focus is visible.

### Chevron Indicator

T'Pico uses `--t-pico-icon-chevron` to display the indicator.

When the dropdown is closed, the chevron is rotated to point toward the inline direction.

When the dropdown opens, the chevron rotates to point downward.

This behavior is controlled through CSS:

```css
:where(button[popovertarget]:has(+ ul[popover]))::after {
	transform: rotate(-90deg);
}

:where(button[popovertarget]:has(+ ul[popover]:popover-open))::after {
	transform: rotate(0);
}
```

The `:popover-open` pseudo-class identifies the native open state.

No application code is necessary to update the icon.

## Dropdown Positioning

T'Pico uses CSS Anchor Positioning to place dropdowns relative to their associated buttons.

The Popover API establishes an implicit anchor relationship between the button and its popover.

Consequently, developers do not need to define an `anchor-name` or `position-anchor` for ordinary dropdowns.

### Default Position

The dropdown uses:

```css
position-area: block-end span-inline-end;
```

This places the dropdown below its trigger in the normal horizontal writing mode, using logical positioning relative to the inline direction.

Using logical positioning helps the component adapt to different writing directions.

However, complete right-to-left layout compatibility is not guaranteed.

### Automatic Positioning Fallbacks

Dropdowns may appear near the bottom or sides of the viewport.

T'Pico provides positioning fallbacks:

```css
position-try-fallbacks:
	flip-block,
	flip-inline,
	flip-block flip-inline;
```

These allow supporting browsers to try alternative positions when the preferred placement would overflow.

For example, a dropdown near the bottom of the viewport may be placed above its trigger.

Similarly, a dropdown near a horizontal edge may be repositioned along the inline axis.

The browser determines which supported position best fits the available space.

### Dropdown Width

T'Pico uses the following sizing properties:

```css
inline-size: max-content;
min-inline-size: anchor-size(width);
max-inline-size: calc(100dvw - var(--t-pico-spacing) * 2);
```

This produces three behaviors:

1. The dropdown can grow to accommodate its content.
2. Its minimum width matches the trigger's width.
3. Its maximum width is constrained by the viewport.

This prevents long dropdown items from wrapping unnecessarily while keeping the popover within reasonable viewport dimensions.

### Dropdown Height

The dropdown also uses:

```css
max-block-size: calc(100dvh - var(--t-pico-spacing) * 2);
overflow: auto;
```

Long dropdowns can scroll when their content exceeds the available height.

This prevents large menus from extending indefinitely beyond the viewport.

## Dropdowns in Navigation

T'Pico supports dropdown controls inside list-based navigation.

```html
<nav aria-label="Main navigation">
	<ul>
		<li><a href="/">Home</a></li>

		<li>
			<button type="button" popovertarget="resources-dropdown">
				Resources
			</button>

			<ul id="resources-dropdown" popover>
				<li><a href="/documentation">Documentation</a></li>
				<li><a href="/examples">Examples</a></li>
				<li><a href="/support">Support</a></li>
			</ul>
		</li>

		<li><a href="/about">About</a></li>
	</ul>
</nav>
```

The dropdown button and popover remain adjacent siblings within the navigation list item.

T'Pico's navigation rules deliberately exclude lists with the `popover` attribute from ordinary navigation-list styling.

This prevents the dropdown from inheriting the layout behavior intended for horizontal navigation lists.

The navigation component also adjusts button sizing to fit the surrounding navigation structure.

See [Navigation](Navigation) for additional navigation patterns.

## Focus and Keyboard Navigation

T'Pico uses native elements to preserve keyboard accessibility.

### Dropdown Trigger

The trigger is a native `<button>`.

It can be focused using the keyboard and activated using Enter or Space.

### Dropdown Items

Links and buttons inside the popover retain their normal keyboard behavior.

Users can navigate between interactive items using Tab and Shift+Tab.

T'Pico adds a visible focus outline to dropdown items using:

```css
outline: var(--t-pico-outline-width) solid var(--t-pico-primary-focus);
```

The focus outline is drawn inside the item's boundaries using a negative outline offset.

### Not an ARIA Menu Widget

T'Pico's dropdown is a popover containing a list of ordinary links or buttons.

It is not a complete ARIA menu widget.

Developers should not add `role="menu"` and `role="menuitem"` merely to change its perceived semantics.

ARIA menu widgets have additional keyboard interaction expectations, including directional arrow-key navigation and specialized focus management.

T'Pico deliberately avoids implementing those behaviors through JavaScript.

For ordinary navigation links and simple action lists, native links and buttons inside a popover provide a more appropriate starting point.

## Customizing Dropdowns

T'Pico exposes several CSS custom properties for dropdown appearance.

| Variable | Purpose |
|---|---|
| `--t-pico-dropdown-trigger-background-color` | Trigger background |
| `--t-pico-dropdown-trigger-border-color` | Trigger border |
| `--t-pico-dropdown-trigger-color` | Trigger text |
| `--t-pico-dropdown-background-color` | Popover background |
| `--t-pico-dropdown-hover-background-color` | Item hover background |
| `--t-pico-icon-chevron` | Trigger icon |
| `--t-pico-border-radius` | Corner radius |
| `--t-pico-box-shadow` | Popover shadow |
| `--t-pico-spacing` | Spacing and padding |
| `--t-pico-transition` | Shared transition timing |

### Changing Trigger Colors

Dropdown-specific trigger variables are declared directly on the matching button.

Override them on the button rather than on `:root`.

```css
button[popovertarget="account-dropdown"] {
	--t-pico-dropdown-trigger-background-color: var(--t-pico-background-color);
	--t-pico-dropdown-trigger-border-color: var(--t-pico-primary-border);
	--t-pico-dropdown-trigger-color: var(--t-pico-color);
}
```

This changes the appearance of one dropdown trigger.

### Changing Popover Colors

The popover's color variables are declared directly on `ul[popover]`.

```css
ul[popover] {
	--t-pico-dropdown-background-color: var(--t-pico-background-color);
	--t-pico-dropdown-hover-background-color: var(--t-pico-muted-border-color);
}
```

These overrides affect all matching popover lists.

### Changing the Chevron

To use a custom chevron:

```css
button[popovertarget="account-dropdown"] {
	--t-pico-icon-chevron: url("/images/custom-chevron.svg");
}
```

The replacement image should be designed for the existing rotation behavior.

### Changing Item Spacing

Dropdown item padding can be customized using ordinary CSS:

```css
ul[popover] > li > :is(a, button) {
	padding: 0.75rem 1rem;
}
```

This changes the spacing of links and buttons inside popover lists.

Application-specific styles should be loaded after T'Pico.

See [CSS Variables](CSS-Variables) for more information about cascade layers and customization.

## Accessibility Considerations

T'Pico relies on the native Popover API to provide its dropdown interactions.

The browser establishes the relationship between the trigger and popover and provides appropriate focus behavior.

When using dropdowns:

- Use a native `<button>` as the trigger.
- Give the trigger a clear, descriptive label.
- Ensure `popovertarget` matches the popover's `id`.
- Keep the `<ul popover>` immediately after its trigger.
- Use anchors for navigation and buttons for actions.
- Preserve visible keyboard focus indicators.
- Avoid adding ARIA menu roles without implementing their expected interaction behavior.
- Do not place essential information exclusively inside a dropdown when it must be immediately visible.
- Test long menus and narrow viewport layouts.

The browser can expose expanded-state information for native popover invokers, so manually maintaining `aria-expanded` is generally unnecessary.

As with other T'Pico components, the framework provides presentation and native interaction support, but applications remain responsible for meaningful content and appropriate behavior.

## Browser Considerations

The Dropdown component relies on several modern browser features:

| Feature | Purpose |
|---|---|
| Popover API | Opening, closing, and top-layer behavior |
| `:popover-open` | Detecting the open state |
| `:has()` | Identifying dropdown triggers and open popovers |
| CSS Anchor Positioning | Positioning relative to the trigger |
| `anchor-size()` | Matching the trigger's minimum width |
| `position-try-fallbacks` | Trying alternative placements |
| `light-dark()` | Theme-aware colors |

T'Pico targets modern evergreen browsers.

Some positioning features may not be available in older browsers.

Where the Popover API is available but the required CSS positioning features are not, the popover may still open without receiving the intended anchored placement.

T'Pico does not provide JavaScript positioning or compatibility fallbacks.

The chevron uses the shared transition timing variable, and the framework's reduced-motion rules suppress CSS transition durations when users request reduced motion.

## Source Files

The dropdown implementation is defined in:

```text
src/components/dropdown.css
```

Related styling is provided by:

- `src/elements/button.css` - Shared button appearance and interaction states.
- `src/elements/link.css` - Anchor styling.
- `src/elements/form/icons.css` - Shared chevron icon.
- `src/elements/nav.css` - Native navigation layout.
- `src/components/navigation.css` - List-based navigation integration.
- `src/core/accessibility.css` - Reduced-motion handling.

The dropdown component is included in all T'Pico distribution stylesheets and does not require additional JavaScript or CSS dependencies.
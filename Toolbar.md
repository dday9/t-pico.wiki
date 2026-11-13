# Toolbar

T'Pico provides a Toolbar component using the native HTML `<menu>` element.

Toolbars are useful for presenting collections of related actions, navigation links, and toggleable options in a compact horizontal layout.

T'Pico styles these controls with consistent spacing, pill-shaped corners, and colors from the active palette.

The component supports:

- Native buttons.
- Input-based buttons.
- Navigation links.
- Checkbox-based toggle buttons.
- Disabled controls.
- Responsive wrapping.
- Light and dark themes.
- Forced-colors mode.

No custom classes or framework-specific attributes are required.

## Basic Toolbar

A toolbar consists of a `<menu>` element containing `<li>` elements.

Each list item contains an interactive control.

```html
<menu>
	<li>
		<button type="button">Save</button>
	</li>
	<li>
		<button type="button">Edit</button>
	</li>
	<li>
		<button type="button">Delete</button>
	</li>
</menu>
```

T'Pico automatically:

- Arranges the items horizontally.
- Removes ordinary list markers.
- Applies consistent spacing between items.
- Gives supported controls pill-shaped corners.
- Removes the default bottom margins of toolbar controls.
- Allows items to wrap when the available width is limited.

The buttons retain their native HTML behavior.

In this example, the Save, Edit, and Delete buttons require application logic to perform their actions.

## HTML Structure

T'Pico recognizes toolbar controls through their position inside the `<menu>` element.

The expected structure is:

```html
<menu>
	<li>
		<!-- Interactive control -->
	</li>
	<li>
		<!-- Interactive control -->
	</li>
</menu>
```

The framework applies toolbar-specific styling to supported controls that are direct children of a list item.

For example:

```css
:where(menu > li > :is(
	button,
	input[type="button" i],
	input[type="reset" i],
	input[type="submit" i],
	a[href],
	label:has(> input[type="checkbox"])
)) {
	border-radius: 5rem;
	margin: 0;
	width: auto;
}
```

### Correct Structure

```html
<menu>
	<li><button type="button">Save</button></li>
	<li><button type="button">Cancel</button></li>
</menu>
```

Both buttons receive the expected toolbar styling.

### Nested Controls

```html
<menu>
	<li>
		<div>
			<button type="button">Save</button>
		</div>
	</li>
</menu>
```

In this example, the button is not a direct child of the `<li>` element.

Consequently, it does not receive T'Pico's toolbar-specific button styling.

For predictable results, place supported controls directly inside their list items.

## Supported Controls

T'Pico supports the following controls within a toolbar:

| Element | Purpose |
|---|---|
| `<button>` | Native action button |
| `<input type="button">` | Input-based action button |
| `<input type="submit">` | Form submission |
| `<input type="reset">` | Form reset |
| `<a href>` | Navigation link |
| `<label>` containing a checkbox | Toggleable option |

The appropriate element depends on the action being performed.

For example, use a link for navigation and a button for an application action.

## Toolbar Buttons

Native buttons retain their ordinary T'Pico styling while receiving pill-shaped corners.

```html
<menu>
	<li>
		<button type="button">New</button>
	</li>
	<li>
		<button type="button">Open</button>
	</li>
	<li>
		<button type="button">Save</button>
	</li>
</menu>
```

These buttons use the primary accent colors of the active palette.

They retain their normal hover, active, and focus styling.

### Button Types

Toolbar buttons support the standard HTML button types.

| Type | Behavior |
|---|---|
| `button` | General application action |
| `submit` | Submits an associated form |
| `reset` | Restores associated form controls |

For example:

```html
<form action="/settings" method="post">
	<label for="display-name">Display Name</label>
	<input
		type="text"
		id="display-name"
		name="display_name"
	>

	<menu>
		<li>
			<button type="submit">Save</button>
		</li>
		<li>
			<button type="reset">Reset</button>
		</li>
	</menu>
</form>
```

The Save button submits the form.

The Reset button restores its controls to their initial values.

T'Pico uses its secondary button colors for native reset buttons.

The `/settings` endpoint in this example must be implemented by the application.

### Button Types Inside Forms

Remember that a `<button>` associated with a form defaults to `type="submit"` when the type is omitted.

For general actions that should not submit a form, explicitly use:

```html
<button type="button">Preview</button>
```

This avoids accidental form submissions.

## Input-Based Buttons

Toolbar items can contain native input-based buttons.

```html
<menu>
	<li>
		<input type="button" value="Preview">
	</li>
	<li>
		<input type="submit" value="Save">
	</li>
	<li>
		<input type="reset" value="Reset">
	</li>
</menu>
```

T'Pico gives these controls the same pill-shaped appearance as ordinary toolbar buttons.

The `value` attribute provides the visible label.

Unlike `<button>`, input-based buttons cannot contain additional HTML elements.

For most general-purpose actions, the native `<button>` element provides greater flexibility.

## Toolbar Links

Toolbars can contain anchors when an item represents navigation.

```html
<menu>
	<li>
		<a href="/documents">Documents</a>
	</li>
	<li>
		<a href="/reports">Reports</a>
	</li>
	<li>
		<a href="/settings">Settings</a>
	</li>
</menu>
```

T'Pico automatically styles these links as pill-shaped controls.

They receive:

- A primary-colored background.
- A border matching the primary accent.
- Contrasting text.
- Button-like padding.
- Rounded corners.
- Hover and focus styling.

### Link Semantics

Although toolbar links resemble buttons, they remain native anchors.

For example:

```html
<a href="/reports">View Reports</a>
```

The anchor retains its ordinary navigation behavior.

T'Pico does not require `role="button"` to apply the toolbar appearance.

This is intentional.

An anchor represents navigation, while a button represents an action.

Use the appropriate element rather than adding unnecessary ARIA roles.

### Hover and Focus States

Toolbar links use the primary hover colors when hovered or focused.

When keyboard focus is visible, T'Pico applies a focus shadow using the primary focus color.

These styles provide feedback without changing the anchor's native interaction behavior.

## Toggle Buttons

T'Pico supports toggleable toolbar controls using native checkboxes.

Unlike ordinary action buttons, a toggle represents an option that can remain on or off.

For example, a formatting toolbar might allow a user to enable bold or italic formatting.

### Basic Toggle

A toggle consists of a `<label>` containing a checkbox followed by two `<span>` elements.

```html
<menu>
	<li>
		<label>
			<input
				type="checkbox"
				name="bold"
				aria-label="Bold formatting"
			>
			<span aria-hidden="true">Bold Off</span>
			<span aria-hidden="true">Bold On</span>
		</label>
	</li>
</menu>
```

T'Pico automatically:

- Hides the native checkbox visually.
- Styles its label as a pill-shaped button.
- Applies secondary colors when unchecked.
- Applies primary colors when checked.
- Changes the visible text according to the checked state.

The native checkbox remains responsible for the toggle's state.

No JavaScript is required for the visual transition between checked and unchecked states.

### Required Toggle Structure

The checkbox must be a direct child of the label.

The two spans must immediately follow the checkbox in the expected order.

```html
<label>
	<input type="checkbox" aria-label="Example setting">
	<span aria-hidden="true">Off</span>
	<span aria-hidden="true">On</span>
</label>
```

The first span represents the unchecked state.

The second span represents the checked state.

T'Pico uses adjacent sibling selectors to control their visibility.

For example:

```css
:where(menu > li > label > input[type="checkbox"] + span + span) {
	display: none;
}

:where(menu > li > label:has(> input[type="checkbox"]:checked) > input[type="checkbox"] + span) {
	display: none;
}

:where(menu > li > label:has(> input[type="checkbox"]:checked) > input[type="checkbox"] + span + span) {
	display: inline;
}
```

This means that inserting another element between the checkbox and its spans may prevent the expected text switching behavior.

### Unchecked State

When unchecked, the toggle uses secondary button colors.

The first span is visible, and the second span is hidden.

```html
<label>
	<input type="checkbox" aria-label="Bold formatting">
	<span aria-hidden="true">Bold Off</span>
	<span aria-hidden="true">Bold On</span>
</label>
```

The visible text is:

```text
Bold Off
```

### Checked State

Add the native `checked` attribute to make the toggle initially active.

```html
<label>
	<input
		type="checkbox"
		name="bold"
		aria-label="Bold formatting"
		checked
	>
	<span aria-hidden="true">Bold Off</span>
	<span aria-hidden="true">Bold On</span>
</label>
```

The toggle now uses primary button colors.

The visible text is:

```text
Bold On
```

Clicking the toggle changes the checkbox's checked state and updates its appearance automatically.

### Accessible Names

The example spans use `aria-hidden="true"` because they provide visual state descriptions.

The checkbox receives a stable accessible name through:

```html
aria-label="Bold formatting"
```

This allows assistive technology to identify the checkbox while reporting its native checked or unchecked state.

The accessible name remains consistent when the visible text changes.

Without an appropriate accessible name, a toggle using hidden spans may be difficult for assistive technology users to understand.

### Multiple Toggles

Toolbars can contain multiple independent toggles.

```html
<menu>
	<li>
		<label>
			<input
				type="checkbox"
				name="bold"
				aria-label="Bold formatting"
			>
			<span aria-hidden="true">Bold Off</span>
			<span aria-hidden="true">Bold On</span>
		</label>
	</li>

	<li>
		<label>
			<input
				type="checkbox"
				name="italic"
				aria-label="Italic formatting"
			>
			<span aria-hidden="true">Italic Off</span>
			<span aria-hidden="true">Italic On</span>
		</label>
	</li>

	<li>
		<label>
			<input
				type="checkbox"
				name="underline"
				aria-label="Underline formatting"
			>
			<span aria-hidden="true">Underline Off</span>
			<span aria-hidden="true">Underline On</span>
		</label>
	</li>
</menu>
```

Each checkbox operates independently.

The browser manages the checked state, and T'Pico updates the visual appearance.

### Toggle Behavior vs. Application Behavior

The example above changes the appearance of each toggle.

It does not automatically apply formatting to a text editor.

T'Pico is a CSS framework and does not implement a rich-text editor or formatting commands.

Applications must connect these toggle states to the appropriate functionality.

### Why Use Checkboxes?

Checkboxes provide native boolean state management.

They support:

- Checked and unchecked states.
- Keyboard interaction.
- Disabled states.
- Form participation.
- Accessible state information.

T'Pico uses these capabilities rather than introducing custom JavaScript state management.

Unlike the Switch component, toolbar toggles do not use `role="switch"`.

They remain ordinary checkboxes styled as toggle buttons.

## Combining Buttons, Links, and Toggles

A toolbar can contain different supported controls together.

```html
<menu>
	<li>
		<button type="button">Save</button>
	</li>

	<li>
		<a href="/preview">Preview</a>
	</li>

	<li>
		<label>
			<input
				type="checkbox"
				name="autosave"
				aria-label="Automatic saving"
				checked
			>
			<span aria-hidden="true">Auto Save Off</span>
			<span aria-hidden="true">Auto Save On</span>
		</label>
	</li>
</menu>
```

The controls share a consistent pill-shaped appearance.

Their native behavior remains distinct:

- The button represents an action.
- The anchor represents navigation.
- The checkbox represents a persistent boolean option.

The application is responsible for implementing any behavior beyond these native interactions.

## Disabled Controls

T'Pico supports disabled toolbar controls.

### Disabled Buttons

Use the native `disabled` attribute.

```html
<menu>
	<li>
		<button type="button" disabled>
			Save
		</button>
	</li>
</menu>
```

The browser prevents ordinary activation.

T'Pico applies its shared disabled button styling, including reduced opacity.

### Disabled Toggles

The native `disabled` attribute can also be applied to a toolbar checkbox.

```html
<menu>
	<li>
		<label>
			<input
				type="checkbox"
				aria-label="Automatic saving"
				disabled
			>
			<span aria-hidden="true">Auto Save Off</span>
			<span aria-hidden="true">Auto Save On</span>
		</label>
	</li>
</menu>
```

When the checkbox is disabled, T'Pico applies:

- Reduced opacity to the label.
- A `not-allowed` cursor.
- Native disabled checkbox behavior.

The checkbox cannot be toggled through ordinary user interaction.

### Disabled Links

HTML does not provide a native `disabled` attribute for anchors.

T'Pico does not automatically make toolbar links noninteractive using `aria-disabled`.

If a destination is unavailable, consider omitting the link or presenting its label as ordinary text.

Avoid creating a link that only appears disabled while remaining interactive.

## Layout and Spacing

The `<menu>` element receives its base layout from `src/elements/menu.css`.

The relevant styles include:

```css
:where(menu) {
	align-items: center;
	display: flex;
	flex-wrap: wrap;
	gap: calc(var(--t-pico-spacing) * 0.5);
	list-style: none;
	margin-block: 0 var(--t-pico-spacing);
	padding: 0;
}
```

### Horizontal Layout

Toolbar items are arranged horizontally using flexbox.

Unlike the Group component, toolbar controls are not visually joined together.

Each control retains its own pill-shaped appearance.

### Spacing

The gap between items is half the framework's standard spacing variable.

With the default `--t-pico-spacing` value of `1rem`, this produces a gap of `0.5rem`.

The toolbar also receives bottom spacing equal to `--t-pico-spacing`.

### Responsive Wrapping

T'Pico uses:

```css
flex-wrap: wrap;
```

When the toolbar becomes too wide for its container, items can wrap onto additional rows.

This provides basic responsive behavior without requiring media queries or JavaScript.

T'Pico does not automatically replace toolbar items with an overflow menu or collapse them behind another control.

Applications requiring those interactions must implement them separately.

## Visual States

T'Pico uses its existing button and link colors for toolbar controls.

### Buttons

Ordinary buttons use the framework's primary button styling.

Reset buttons retain their secondary styling.

### Links

Toolbar links use primary backgrounds and contrasting text.

They receive primary hover colors and a visible focus shadow.

### Toggles

Unchecked toggles use secondary colors.

Checked toggles use primary colors.

The hover appearance also changes according to the toggle's checked state.

### Transitions

Toolbar links and toggles use T'Pico's shared transition variable.

```css
--t-pico-transition: 0.2s ease-in-out;
```

This controls transitions between background, border, shadow, and text colors.

The visible text changes immediately when the checkbox state changes.

T'Pico does not introduce a separate animation for switching between the two text spans.

### Reduced Motion

T'Pico includes global reduced-motion rules.

When the user requests reduced motion, CSS transition and animation durations are minimized by the framework.

The controls continue to function through their native HTML behavior.

## Customizing Toolbars

T'Pico's toolbar component primarily uses existing design tokens rather than defining a separate collection of toolbar variables.

| Variable | Purpose |
|---|---|
| `--t-pico-spacing` | Toolbar spacing |
| `--t-pico-primary-background` | Primary button, link, and checked-toggle backgrounds |
| `--t-pico-primary-border` | Primary borders |
| `--t-pico-primary-inverse` | Primary foreground text |
| `--t-pico-primary-hover-background` | Primary hover background |
| `--t-pico-secondary-background` | Unchecked toggle background |
| `--t-pico-secondary-border` | Unchecked toggle border |
| `--t-pico-secondary-inverse` | Unchecked toggle text |
| `--t-pico-outline-width` | Focus indicator thickness |
| `--t-pico-primary-focus` | Focus indicator color |
| `--t-pico-transition` | Color and shadow transitions |

The pill-shaped border radius is defined directly in the component as `5rem`.

### Changing Toolbar Spacing

To increase the space between toolbar controls:

```css
menu {
	gap: var(--t-pico-spacing);
}
```

This overrides the framework's default half-spacing gap.

### Changing Border Radius

To use less-rounded toolbar controls:

```css
menu > li > :is(
	button,
	input[type="button"],
	input[type="reset"],
	input[type="submit"],
	a[href],
	label:has(> input[type="checkbox"])
) {
	border-radius: 0.5rem;
}
```

This changes the pill appearance without affecting buttons elsewhere in the application.

### Changing Unchecked Toggle Colors

Unchecked toggles use secondary button colors by default.

To customize them:

```css
menu > li > label:has(> input[type="checkbox"]:not(:checked)) {
	background-color: var(--t-pico-muted-border-color);
	color: var(--t-pico-color);
}
```

The checked appearance remains unchanged.

### Customizing One Toolbar

Applications can target individual toolbars using ordinary HTML IDs.

```html
<menu id="editor-toolbar">
	<li>
		<button type="button">Save</button>
	</li>
	<li>
		<button type="button">Preview</button>
	</li>
</menu>
```

```css
#editor-toolbar {
	gap: 0.25rem;
	margin-block-end: 1.5rem;
}
```

T'Pico does not require IDs or classes for its default styling.

Application-specific CSS may use them when specialized customization is necessary.

See [CSS Variables](CSS-Variables) for additional information about design tokens and cascade layers.

## Accessibility Considerations

T'Pico relies on native HTML controls for toolbar interactions.

The `<menu>` element provides list semantics, while its contained buttons, anchors, and checkboxes retain their native accessibility information.

### Toolbar vs. ARIA Toolbar

Although T'Pico calls this component a toolbar, it does not automatically implement the ARIA toolbar interaction pattern.

For example, it does not introduce:

- Arrow-key navigation between toolbar controls.
- Roving tabindex management.
- Custom focus movement.
- JavaScript keyboard event handling.

For ordinary collections of actions, the native `<menu>` element and its interactive children provide a simpler structure.

Do not add `role="toolbar"` solely to change the component's appearance.

An ARIA toolbar introduces additional keyboard interaction expectations that the consuming application would need to implement.

### Native Keyboard Interaction

Buttons and links retain their ordinary keyboard behavior.

Toolbar checkboxes also remain keyboard-focusable because T'Pico visually hides them rather than removing them from the document's accessibility tree.

Users can toggle an enabled checkbox using Space.

### Toggle Labels

Provide a stable accessible name for every toolbar toggle.

For example:

```html
<label>
	<input
		type="checkbox"
		aria-label="Bold formatting"
	>
	<span aria-hidden="true">Bold Off</span>
	<span aria-hidden="true">Bold On</span>
</label>
```

The checkbox's checked state communicates whether the option is active.

The visible text provides additional feedback for sighted users.

### General Recommendations

When building toolbars:

- Use native buttons for actions.
- Use anchors for navigation.
- Use checkboxes for persistent boolean states.
- Give every control a meaningful accessible name.
- Preserve visible keyboard focus indicators.
- Use native `disabled` attributes when controls should be unavailable.
- Avoid relying exclusively on color to indicate an active toggle.
- Group only controls that have a meaningful relationship.
- Test wrapping behavior on narrow viewports.
- Avoid adding ARIA toolbar roles unless their expected interaction behavior is implemented.

T'Pico provides presentation and native control styling, but applications remain responsible for implementing the underlying actions and appropriate keyboard behavior.

## Forced-Colors Support

T'Pico includes explicit styling for toolbar links and toggle labels when forced-colors mode is active.

Ordinary toolbar links and unchecked toggle labels use system colors such as:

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

This helps distinguish checked toggles from unchecked controls in high-contrast environments.

The framework also defines visible focus outlines using the system `Highlight` color for supported toolbar elements.

These adjustments are handled through the `forced-colors` media query.

## Browser Considerations

T'Pico's Toolbar component uses standard HTML controls and modern CSS features.

| Feature | Purpose |
|---|---|
| `<menu>` | Semantic collection of actions |
| Flexbox | Horizontal layout and wrapping |
| `:where()` | Low-specificity styling |
| `:is()` | Shared control selectors |
| `:has()` | Identifying checkbox-based toggles |
| `:checked` | Toggle state detection |
| Adjacent sibling selectors | Switching visible toggle text |
| `clip-path` | Visually hiding native checkboxes |
| CSS custom properties | Theme-aware colors and spacing |
| `forced-colors` | High-contrast appearance |
| `prefers-reduced-motion` | Reduced-motion support |

The component does not use the Popover API, Dialog API, or CSS Anchor Positioning.

Its interactions rely on native buttons, links, and checkboxes.

No JavaScript is required for the default appearance or checkbox state changes.

Applications implementing actions such as editing, saving, formatting, or navigation-specific behavior remain responsible for those operations.

## Source Files

T'Pico's Toolbar implementation is divided between two files.

### Menu Element

```text
src/elements/menu.css
```

This file defines:

- Horizontal flexbox layout.
- Responsive wrapping.
- Spacing between items.
- List marker removal.
- List item resets.

### Toolbar Component

```text
src/components/toolbar.css
```

This file defines:

- Pill-shaped controls.
- Button-styled links.
- Checkbox-based toggles.
- Checked and unchecked appearances.
- Toggle text switching.
- Disabled toggle styling.
- Forced-colors adjustments.

### Related Files

The component also uses styling from:

- `src/elements/button.css` - Native button appearance and interaction states.
- `src/elements/link.css` - Shared anchor styling.
- `src/elements/form/checkbox.css` - Native checkbox styling.
- `src/elements/form/label.css` - Label behavior.
- `src/core/root.css` - Shared spacing, borders, typography, and transitions.
- `src/core/accessibility.css` - Reduced-motion and accessibility adjustments.
- `src/themes/colors.css` - Theme-aware colors.

The Toolbar component is included in all T'Pico distribution stylesheets and does not require additional dependencies.
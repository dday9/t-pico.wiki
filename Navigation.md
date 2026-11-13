# Navigation

T'Pico provides navigation styling using the native HTML `<nav>` element.

The framework supports horizontal navigation, vertical sidebars, nested navigation, breadcrumbs, and dropdown integration without requiring classes or framework-specific attributes.

T'Pico follows two primary navigation patterns:

- **Direct-link navigation** - Anchors placed directly inside a `<nav>` element.
- **List-based navigation** - Links and controls organized inside `<ul>` or `<ol>` elements.

Both patterns use semantic HTML and share the framework's typography, spacing, colors, and focus indicators.

## Basic Navigation

The simplest navigation structure uses a `<nav>` element containing anchors.

```html
<nav aria-label="Main navigation">
	<a href="/" aria-current="page">Home</a>
	<a href="/documentation">Documentation</a>
	<a href="/examples">Examples</a>
	<a href="/about">About</a>
</nav>
```

T'Pico automatically:

- Arranges direct-child anchors horizontally.
- Provides consistent spacing.
- Removes link underlines until hover.
- Applies the selected palette's link colors.
- Highlights the current navigation item.
- Allows items to wrap when space is limited.

The `<nav>` element represents a navigation landmark.

When a page contains multiple navigation landmarks, use `aria-label` or `aria-labelledby` to distinguish their purposes.

### Direct-Child Links

T'Pico applies its direct-link styling to:

```css
:where(nav > :is(a, [role="link"])) {
	/* Navigation link styling */
}
```

The direct-child relationship is important.

For example:

```html
<nav aria-label="Main navigation">
	<a href="/">Home</a>
	<a href="/about">About</a>
</nav>
```

Both links receive the expected navigation styling.

However:

```html
<nav aria-label="Main navigation">
	<div>
		<a href="/">Home</a>
		<a href="/about">About</a>
	</div>
</nav>
```

The anchors are no longer direct children of `<nav>` and therefore do not receive T'Pico's direct-link navigation styling.

Use the simpler structure whenever possible.

## List-Based Navigation

T'Pico also supports traditional navigation lists, following Pico CSS's original approach.

```html
<nav aria-label="Main navigation">
	<ul>
		<li><a href="/" aria-current="page">Home</a></li>
		<li><a href="/documentation">Documentation</a></li>
		<li><a href="/examples">Examples</a></li>
		<li><a href="/about">About</a></li>
	</ul>
</nav>
```

The framework removes ordinary list markers, margins, and padding while arranging the list items horizontally.

List items receive consistent spacing, and their anchors receive additional padding to create comfortable interactive targets.

### Choosing a Navigation Structure

Both approaches are supported.

| Feature | Direct Links | List-Based |
|---|---|---|
| Horizontal layout | Yes | Yes |
| Native navigation semantics | Yes | Yes |
| Current-item styling | Yes | Yes |
| Hover and focus styling | Yes | Yes |
| Automatic wrapping | Yes | Yes |
| Dropdown integration | Limited | Yes |
| Vertical sidebar support | Yes | Yes |
| Nested sidebar sections | Not directly | Yes |

Direct links are useful for simple navigation.

List-based navigation is preferable when the structure requires groups of controls, dropdowns, or nested sidebar sections.

Neither approach requires custom classes.

## Multiple Navigation Lists

T'Pico supports multiple lists within the same navigation element.

For example, one list can contain the website's identity and primary links, while another contains account-related actions.

```html
<nav aria-label="Main navigation">
	<ul>
		<li><strong>T'Pico</strong></li>
		<li><a href="/">Home</a></li>
		<li><a href="/documentation">Documentation</a></li>
	</ul>

	<ul>
		<li><a href="/account">Account</a></li>
		<li>
			<button type="button">Sign Out</button>
		</li>
	</ul>
</nav>
```

T'Pico uses `justify-content: space-between` when a navigation element contains a direct-child navigation list.

This places the lists toward opposite sides of the available horizontal space when sufficient room exists.

The framework also adjusts the margins of the first and last lists to compensate for their internal spacing.

### Responsive Behavior

Navigation lists use flexbox with wrapping enabled.

When the available width becomes limited, list items can wrap onto additional lines.

T'Pico does not automatically replace horizontal navigation with a hamburger menu at a particular breakpoint.

Applications that require a collapsible mobile navigation interface can use the native Offcanvas component or implement an appropriate application-specific solution.

## Buttons in Navigation

Navigation can contain native buttons when an item performs an action rather than navigation.

```html
<nav aria-label="Account navigation">
	<ul>
		<li><a href="/account">Account</a></li>
		<li><a href="/settings">Settings</a></li>
		<li>
			<button type="button">Sign Out</button>
		</li>
	</ul>
</nav>
```

T'Pico adjusts buttons and other supported controls inside navigation lists to prevent them from inheriting inappropriate full-width button styling.

It also adjusts their padding and margins to align with ordinary navigation links.

The framework supports controls such as:

- `<button>`
- Button-styled elements using `role="button"`
- Supported input controls
- `<select>`

Buttons retain their native behavior.

For example, the Sign Out button requires application logic to perform the sign-out operation.

### Links vs. Buttons

Use anchors for navigation:

```html
<a href="/settings">Settings</a>
```

Use buttons for actions:

```html
<button type="button">Save Changes</button>
```

Do not choose one element over another solely because of its appearance.

## Current Navigation Items

The `aria-current` attribute identifies the current item within a set of related elements.

T'Pico uses this attribute to highlight the active navigation item.

### Current Page

```html
<nav aria-label="Main navigation">
	<a href="/">Home</a>
	<a href="/documentation" aria-current="page">Documentation</a>
	<a href="/about">About</a>
</nav>
```

The current link receives the primary accent color and has its underline removed in its normal state.

### Current List Item

For list-based navigation, `aria-current` can be placed on the link:

```html
<nav aria-label="Main navigation">
	<ul>
		<li><a href="/">Home</a></li>
		<li>
			<a href="/documentation" aria-current="page">
				Documentation
			</a>
		</li>
	</ul>
</nav>
```

Alternatively, it can be placed on the list item:

```html
<nav aria-label="Main navigation">
	<ul>
		<li><a href="/">Home</a></li>
		<li aria-current="page">
			<a href="/documentation">Documentation</a>
		</li>
	</ul>
</nav>
```

T'Pico recognizes both structures and applies the current-item styling.

For ordinary page navigation, placing `aria-current="page"` directly on the anchor is usually the clearest choice.

### Supported Values

T'Pico recognizes nonempty `aria-current` attributes whose values are not `false`.

For example:

```html
<a href="/documentation" aria-current="page">Documentation</a>
<a href="#step-two" aria-current="step">Step Two</a>
<a href="#location" aria-current="location">Current Location</a>
```

The CSS intentionally excludes:

```html
<a href="/documentation" aria-current="">Documentation</a>
<a href="/documentation" aria-current="false">Documentation</a>
```

The comparison against `false` is case-insensitive.

Although T'Pico styles other nonempty values, use values that accurately describe the current item's meaning.

The attribute should not be used merely as a styling hook.

## Dropdown Navigation

T'Pico supports native Popover-based dropdowns inside list-based navigation.

```html
<nav aria-label="Main navigation">
	<ul>
		<li><a href="/" aria-current="page">Home</a></li>

		<li>
			<button
				type="button"
				popovertarget="resources-dropdown"
			>
				Resources
			</button>

			<ul id="resources-dropdown" popover>
				<li>
					<a href="/documentation">Documentation</a>
				</li>
				<li>
					<a href="/examples">Examples</a>
				</li>
				<li>
					<a href="/support">Support</a>
				</li>
			</ul>
		</li>

		<li><a href="/about">About</a></li>
	</ul>
</nav>
```

The dropdown uses a native button to control a popover list.

The button and `<ul popover>` must be adjacent siblings for T'Pico's dropdown trigger styling to apply.

### Popover Exclusion

T'Pico deliberately excludes popover lists from ordinary navigation-list styling.

For example, the navigation component targets:

```css
:where(nav > :is(ul, ol):not([popover])) {
	/* Horizontal navigation list styling */
}
```

The `:not([popover])` condition prevents a popover list from being treated as an ordinary horizontal navigation list.

This allows dropdown menus to retain their own layout, spacing, and appearance.

### Nested Dropdown Behavior

T'Pico uses the browser's native Popover API and CSS Anchor Positioning.

It does not implement a separate JavaScript menu system or the complete keyboard interaction model associated with ARIA menu widgets.

For dropdowns, use ordinary anchors for navigation and buttons for actions.

See [Dropdown](Dropdown) for the complete component requirements.

## Vertical Navigation

T'Pico automatically changes the navigation layout when a `<nav>` appears inside an `<aside>` element.

This allows developers to create vertical navigation without introducing a sidebar class.

### Direct-Link Sidebar

```html
<aside>
	<nav aria-label="Documentation navigation">
		<a href="/documentation">Introduction</a>
		<a href="/documentation/installation">Installation</a>
		<a href="/documentation/typography">Typography</a>
		<a href="/documentation/forms">Forms</a>
	</nav>
</aside>
```

Inside an aside, T'Pico:

- Changes the navigation direction to vertical.
- Stretches the navigation items across the available width.
- Aligns links toward the beginning of the container.
- Reduces the spacing between rows.
- Allows link text to wrap onto multiple lines.

The appearance is controlled by the element's location in the HTML structure.

### List-Based Sidebar

Vertical navigation also supports lists.

```html
<aside>
	<nav aria-label="Documentation navigation">
		<ul>
			<li>
				<a href="/documentation" aria-current="page">
					Introduction
				</a>
			</li>
			<li>
				<a href="/documentation/installation">
					Installation
				</a>
			</li>
			<li>
				<a href="/documentation/typography">
					Typography
				</a>
			</li>
			<li>
				<a href="/documentation/forms">
					Forms
				</a>
			</li>
		</ul>
	</nav>
</aside>
```

T'Pico changes a direct-child `<ul>` inside aside navigation into a vertical list.

Each list item becomes block-level, with reduced vertical padding.

Its direct-child anchor also becomes block-level.

### Important Structural Detail

The vertical list styling specifically targets:

```css
:where(aside nav > ul:not([popover])) {
	/* Vertical list styling */
}
```

This means a direct-child `<ul>` receives the vertical sidebar treatment.

A direct-child `<ol>` is handled differently because T'Pico uses ordered navigation lists for breadcrumbs.

For ordinary sidebar navigation, prefer `<ul>`.

## Nested Sidebar Navigation

T'Pico supports nested navigation sections using the native `<details>` and `<summary>` elements.

This allows sidebar navigation to contain expandable groups without JavaScript.

### Basic Nested Navigation

```html
<aside>
	<nav aria-label="Documentation navigation">
		<ul>
			<li>
				<a href="/documentation">Introduction</a>
			</li>

			<li>
				<details open>
					<summary>Elements</summary>

					<ul>
						<li>
							<a href="/documentation/typography">
								Typography
							</a>
						</li>
						<li>
							<a href="/documentation/forms">
								Forms
							</a>
						</li>
						<li>
							<a href="/documentation/tables">
								Tables
							</a>
						</li>
					</ul>
				</details>
			</li>

			<li>
				<details>
					<summary>Components</summary>

					<ul>
						<li>
							<a href="/documentation/accordion">
								Accordion
							</a>
						</li>
						<li>
							<a href="/documentation/modal">
								Modal
							</a>
						</li>
						<li>
							<a href="/documentation/navigation">
								Navigation
							</a>
						</li>
					</ul>
				</details>
			</li>
		</ul>
	</nav>
</aside>
```

The browser manages the opening and closing of each `<details>` element.

T'Pico automatically:

- Removes unnecessary details margins and padding.
- Styles summaries using the primary accent color.
- Adds indentation to nested lists.
- Displays a border along the inline-start side of nested lists.
- Adjusts nested list item spacing.

### Nested List Styling

T'Pico identifies nested sidebar sections using:

```css
:where(aside nav ul:not([popover]) li > details > ul) {
	/* Nested sidebar list styling */
}
```

The nested list receives an inline-start border and additional indentation.

This visually distinguishes subordinate navigation items from their parent section.

### Multiple Levels

The selectors also allow additional levels of nested `<details>` elements.

For example:

```html
<aside>
	<nav aria-label="Documentation navigation">
		<ul>
			<li>
				<details open>
					<summary>Components</summary>

					<ul>
						<li>
							<details open>
								<summary>Navigation Components</summary>

								<ul>
									<li><a href="/dropdown">Dropdown</a></li>
									<li><a href="/navigation">Navigation</a></li>
								</ul>
							</details>
						</li>
					</ul>
				</details>
			</li>
		</ul>
	</nav>
</aside>
```

Each nested list receives the appropriate border and indentation.

This creates a tree-like visual structure using native disclosure elements.

However, it is not an ARIA tree widget. It does not implement arrow-key tree navigation, roving tabindex, or custom selection behavior.

Users interact with the summaries and links through their normal native keyboard behavior.

### Initially Expanded Sections

Use the native `open` attribute when a section should be expanded initially.

```html
<details open>
	<summary>Components</summary>
	<ul>
		<li><a href="/accordion">Accordion</a></li>
		<li><a href="/modal">Modal</a></li>
	</ul>
</details>
```

Omit the attribute when the section should initially be collapsed.

T'Pico does not automatically expand a section because one of its descendant links has `aria-current="page"`.

Applications should set the initial `open` attributes appropriately.

## Breadcrumbs

T'Pico provides breadcrumb navigation using ordered lists.

Breadcrumbs communicate the user's current location within a hierarchy of pages.

### Ordered Breadcrumbs

```html
<nav aria-label="Breadcrumb">
	<ol>
		<li><a href="/">Home</a></li>
		<li><a href="/documentation">Documentation</a></li>
		<li aria-current="page">Navigation</li>
	</ol>
</nav>
```

T'Pico automatically:

- Arranges breadcrumb items horizontally.
- Inserts separators between items.
- Removes ordinary list markers.
- Prevents breadcrumb items from wrapping.
- Allows horizontal scrolling when necessary.
- Applies muted styling to the current item.

The framework's default breadcrumb separator is:

```css
--t-pico-nav-breadcrumb-divider: ">";
```

### Why Use an Ordered List?

An ordered list communicates that the breadcrumb items form a meaningful sequence.

For example:

```text
Home > Documentation > Components > Navigation
```

The order communicates the page's position within the website hierarchy.

This makes `<ol>` a natural choice for breadcrumbs.

### Current Breadcrumb

Use `aria-current="page"` to identify the current location.

```html
<nav aria-label="Breadcrumb">
	<ol>
		<li><a href="/">Home</a></li>
		<li><a href="/documentation">Documentation</a></li>
		<li aria-current="page">Forms</li>
	</ol>
</nav>
```

The current item can contain an anchor, but an unlinked final item is often preferable because navigating to the current page is unnecessary.

T'Pico's breadcrumb styling recognizes `aria-current` on either a list item or a descendant link.

When a current breadcrumb contains a link, the framework also applies `pointer-events: none` to the current element.

This is a visual interaction adjustment, not a complete method of disabling a link.

Using an unlinked current item avoids unnecessary interaction.

## Unordered Breadcrumbs

T'Pico also supports breadcrumbs using an unordered list when the navigation element has the appropriate accessible label.

```html
<nav aria-label="Breadcrumb">
	<ul>
		<li><a href="/">Home</a></li>
		<li><a href="/documentation">Documentation</a></li>
		<li aria-current="page">Navigation</li>
	</ul>
</nav>
```

The unordered list receives the breadcrumb layout and separators because its parent navigation element has `aria-label="Breadcrumb"`.

### How Breadcrumb Detection Works

T'Pico recognizes breadcrumbs through either of these patterns:

```css
:where(nav:has(> ol), nav[aria-label="breadcrumb" i]) {
	/* Breadcrumb navigation alignment */
}
```

This means:

1. A `<nav>` containing a direct-child `<ol>` receives breadcrumb alignment.
2. A `<nav>` with `aria-label="breadcrumb"` receives breadcrumb alignment, using a case-insensitive comparison.

For the unordered-list breadcrumb layout and separators, the accessible label must match `breadcrumb`, ignoring case.

A descriptive label such as `aria-label="Breadcrumb navigation"` does not activate the unordered-list breadcrumb-specific selectors.

For predictable behavior, use the ordered-list structure.

### Horizontal Overflow

Breadcrumb lists use:

```css
flex-wrap: nowrap;
overflow-x: auto;
```

Each list item also uses `white-space: nowrap`.

When the breadcrumb trail becomes wider than its container, it can scroll horizontally rather than wrapping onto multiple lines.

This preserves the hierarchy as a continuous sequence.

## Right-to-Left Breadcrumbs

T'Pico includes a specific RTL adjustment for breadcrumb separators.

In a right-to-left navigation context, the divider changes from `>` to `<`.

```css
:where(nav:dir(rtl)) {
	--t-pico-nav-breadcrumb-divider: "<";
}
```

For example:

```html
<nav aria-label="Breadcrumb" dir="rtl">
	<ol>
		<li><a href="/">Home</a></li>
		<li><a href="/documentation">Documentation</a></li>
		<li aria-current="page">Navigation</li>
	</ol>
</nav>
```

The framework also uses logical spacing and border properties throughout its navigation styles.

These adjustments help navigation respond to different writing directions.

However, T'Pico does not guarantee complete RTL compatibility with Pico CSS or identical behavior across all navigation patterns.

## Hover and Focus States

T'Pico provides interaction feedback for navigation links and controls.

### Hover

Ordinary navigation links have their underlines removed by default.

When hovered, the underline becomes visible.

```html
<nav aria-label="Main navigation">
	<a href="/">Home</a>
	<a href="/about">About</a>
</nav>
```

This preserves a clean navigation appearance while providing visible hover feedback.

List-based navigation follows the same general behavior.

### Focus

Navigation links retain T'Pico's shared focus styling.

Keyboard users can move between links using Tab and Shift+Tab.

The currently focused link receives a visible focus indicator.

Buttons inside navigation retain their native keyboard behavior.

T'Pico does not provide custom arrow-key navigation for ordinary navigation lists.

### Current Items

Current navigation items use the primary accent color.

Breadcrumb current items are an exception: they receive muted styling to distinguish the current location from the preceding navigable links.

## Customizing Navigation

T'Pico exposes several navigation-specific CSS variables.

These variables are declared on the `<nav>` element.

| Variable | Default | Purpose |
|---|---|---|
| `--t-pico-nav-element-spacing-horizontal` | `calc(var(--t-pico-spacing) * 0.5)` | Horizontal list-item spacing |
| `--t-pico-nav-element-spacing-vertical` | `var(--t-pico-spacing)` | Vertical list-item spacing |
| `--t-pico-nav-link-spacing-horizontal` | `calc(var(--t-pico-spacing) * 0.5)` | Horizontal link padding |
| `--t-pico-nav-link-spacing-vertical` | `calc(var(--t-pico-spacing) * 0.5)` | Vertical link padding |
| `--t-pico-nav-breadcrumb-divider` | `">"` | Breadcrumb separator |

Other relevant variables include:

- `--t-pico-primary` - Current link and accent color.
- `--t-pico-muted-color` - Breadcrumb separator and current-item color.
- `--t-pico-muted-border-color` - Nested sidebar border.
- `--t-pico-border-radius` - Navigation link corners.
- `--t-pico-border-width` - Nested sidebar border width.
- `--t-pico-spacing` - Shared spacing.

### Changing Navigation Spacing

For more compact navigation:

```css
nav {
	--t-pico-nav-element-spacing-horizontal: 0.25rem;
	--t-pico-nav-element-spacing-vertical: 0.5rem;
	--t-pico-nav-link-spacing-horizontal: 0.5rem;
	--t-pico-nav-link-spacing-vertical: 0.25rem;
}
```

This changes the shared spacing used by navigation links and list items.

### Changing the Breadcrumb Separator

To use a slash instead of the default greater-than symbol:

```css
nav[aria-label="Breadcrumb"] {
	--t-pico-nav-breadcrumb-divider: "/";
}
```

The divider is inserted through CSS rather than requiring additional HTML elements.

Remember that T'Pico has an RTL rule that may override the separator in right-to-left navigation. If you customize RTL breadcrumbs, test the resulting value in that writing direction.

### Customizing Sidebar Indentation

Nested sidebar lists use the shared spacing variable for indentation.

To change the indentation for a particular sidebar:

```css
#documentation-sidebar details > ul {
	padding-inline-start: 1.5rem;
}
```

The ID is an application-specific selector, not a requirement of T'Pico.

### Customizing a Specific Navigation

Applications can target a particular navigation element using an ID.

```html
<nav id="primary-navigation" aria-label="Main navigation">
	<a href="/">Home</a>
	<a href="/about">About</a>
</nav>
```

```css
#primary-navigation {
	--t-pico-nav-link-spacing-horizontal: 1rem;
	--t-pico-nav-link-spacing-vertical: 0.75rem;
}
```

Application-specific customizations should be placed in a stylesheet loaded after T'Pico.

For more information, see [CSS Variables](CSS-Variables).

## Accessibility Considerations

T'Pico's navigation component relies on native HTML landmarks, lists, links, buttons, and disclosure elements.

When building navigation:

- Use `<nav>` for major groups of navigation links.
- Provide meaningful accessible names when a page contains multiple navigation landmarks.
- Use ordinary anchors for navigation.
- Use native buttons for actions.
- Apply `aria-current` to the item representing the current location.
- Prefer `<ol>` for breadcrumbs.
- Use `<aside>` for supplementary navigation when that semantic relationship is appropriate.
- Use `<details>` and `<summary>` for expandable sidebar sections.
- Preserve visible keyboard focus indicators.
- Avoid adding ARIA menu or tree roles without implementing their expected keyboard behavior.
- Keep navigation structures understandable when displayed without CSS.
- Ensure nested navigation remains usable with a keyboard and assistive technology.

### Navigation Is Not Automatically a Menu Widget

Ordinary HTML navigation lists do not require `role="menu"` or `role="menuitem"`.

Those roles introduce additional accessibility expectations that T'Pico's ordinary navigation component does not implement.

Native links, buttons, and disclosure elements are generally more appropriate for website navigation.

### Avoid Using ARIA Solely for Styling

T'Pico uses meaningful HTML and ARIA attributes as styling hooks.

However, the attributes should still accurately describe the content.

For example, `aria-current="page"` should identify the current page, not merely make a link appear highlighted.

Likewise, `aria-label="Breadcrumb"` should identify actual breadcrumb navigation.

## Browser Considerations

T'Pico's navigation implementation relies primarily on modern CSS and native HTML.

| Feature | Purpose |
|---|---|
| Flexbox | Horizontal and vertical navigation layouts |
| `:where()` | Low-specificity selectors |
| `:is()` | Shared element matching |
| `:has()` | Identifying navigation structures |
| Logical properties | Direction-aware spacing and borders |
| `<details>` and `<summary>` | Expandable sidebar sections |
| `:dir()` | RTL breadcrumb separator adjustments |
| Popover API | Dropdown integration |
| CSS Anchor Positioning | Dropdown placement |

Horizontal and vertical navigation use widely supported CSS features.

More advanced dropdown positioning depends on newer browser capabilities.

T'Pico does not include JavaScript fallbacks for unsupported features.

### Forced-Colors Support

T'Pico includes a forced-colors adjustment for nested sidebar navigation.

When forced-colors mode is active, nested list borders use the system's `CanvasText` color.

This helps preserve the visual distinction between sidebar levels in high-contrast environments.

## Source Files

T'Pico separates its navigation styling into two primary files.

### Native Navigation

```text
src/elements/nav.css
```

This file defines:

- Shared navigation variables.
- Horizontal flexbox layout.
- Direct-child anchor styling.
- Hover behavior.
- Vertical navigation inside an aside.

### Navigation Component

```text
src/components/navigation.css
```

This file defines:

- List-based navigation.
- Navigation list spacing.
- Buttons and form controls inside navigation.
- Current-item styling.
- Vertical sidebar lists.
- Nested sidebar disclosures.
- Breadcrumbs.
- RTL breadcrumb separators.
- Forced-colors adjustments.

### Related Components

Navigation also integrates with:

- `src/components/dropdown.css` - Popover-based dropdowns.
- `src/components/accordion.css` - Native details and summary styling.
- `src/components/offcanvas.css` - Offcanvas navigation panels.
- `src/elements/link.css` - Link colors, hover states, and focus indicators.
- `src/elements/button.css` - Button styling and interaction states.

All navigation styles are included in the standard T'Pico distribution files.
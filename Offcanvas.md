# Offcanvas

T'Pico provides an Offcanvas component using the native HTML `<dialog>`, `<aside>`, and `<article>` elements.

Offcanvas panels are useful for displaying supplementary content, navigation, settings, and other information in a panel that slides into view from the side of the viewport.

The component shares the native interaction behavior of T'Pico's Modal component but uses a different layout.

T'Pico provides:

- A side-aligned panel.
- Responsive width and full viewport height.
- Native modal opening and closing.
- Backdrop styling.
- Optional sliding transitions.
- Support for light and dark themes.
- Direction-aware positioning.
- Scrollable content and a bottom-aligned footer.

No JavaScript is required for basic opening and closing in browsers that support declarative dialog commands.

## Basic Offcanvas

An Offcanvas component consists of a `<dialog>` containing an `<aside>`, which contains an `<article>`.

```html
<button
	type="button"
	command="show-modal"
	commandfor="example-offcanvas"
>
	Open Offcanvas
</button>

<dialog
	id="example-offcanvas"
	closedby="any"
	aria-labelledby="offcanvas-title"
>
	<aside>
		<article>
			<header>
				<button
					type="button"
					command="request-close"
					commandfor="example-offcanvas"
					aria-label="Close"
				></button>

				<h2 id="offcanvas-title">Offcanvas Panel</h2>
			</header>

			<p>
				This panel slides in from the side
				of the viewport.
			</p>

			<footer>
				<button
					type="button"
					command="request-close"
					commandfor="example-offcanvas"
				>
					Close
				</button>
			</footer>
		</article>
	</aside>
</dialog>
```

The browser manages the dialog's modal behavior.

T'Pico handles its position, dimensions, visual styling, and supported CSS transitions.

## Required HTML Structure

T'Pico distinguishes an offcanvas panel from an ordinary modal through its HTML structure.

The expected structure is:

```html
<dialog>
	<aside>
		<article>
			<header>
				<!-- Header content -->
			</header>

			<!-- Panel content -->

			<footer>
				<!-- Footer content -->
			</footer>
		</article>
	</aside>
</dialog>
```

The header and footer are optional.

However, the `<aside>` and `<article>` elements are important to the component's layout.

### How T'Pico Identifies Offcanvas

The framework identifies the outer dialog using:

```css
:where(dialog:has(> aside)) {
	/* Offcanvas dialog styling */
}
```

The `:has(> aside)` selector matches a dialog containing a direct-child `<aside>`.

It is this relationship that distinguishes Offcanvas from Modal.

### Direct-Child Relationships

T'Pico also styles the panel using:

```css
:where(dialog > aside) {
	/* Aside container styling */
}

:where(dialog > aside > article) {
	/* Panel content styling */
}
```

Consequently, the following structure is correct:

```html
<dialog id="example-offcanvas">
	<aside>
		<article>
			<p>Panel content.</p>
		</article>
	</aside>
</dialog>
```

Adding an unnecessary wrapper between the elements may prevent the Offcanvas styles from applying.

For example:

```html
<dialog id="example-offcanvas">
	<div>
		<aside>
			<article>
				<p>Panel content.</p>
			</article>
		</aside>
	</div>
</dialog>
```

This dialog does not match `dialog:has(> aside)` because the `<aside>` is not a direct child.

For predictable behavior, preserve the required structure.

## Opening and Closing

Offcanvas uses the same native dialog commands as Modal.

### Opening

Use `command="show-modal"` and `commandfor` to open the panel.

```html
<button
	type="button"
	command="show-modal"
	commandfor="settings-offcanvas"
>
	Open Settings
</button>
```

The `commandfor` value must match the target dialog's `id`.

```html
<dialog id="settings-offcanvas">
	<aside>
		<article>
			<p>Settings content.</p>
		</article>
	</aside>
</dialog>
```

When the button is activated, the browser opens the dialog modally.

This places the dialog in the top layer and makes the underlying document inert.

### Closing

Use `command="request-close"` to request that the browser close the panel.

```html
<button
	type="button"
	command="request-close"
	commandfor="settings-offcanvas"
>
	Close
</button>
```

The request triggers a cancelable `cancel` event before the dialog closes.

Applications can use this event to prevent dismissal when necessary, such as when unsaved changes require confirmation.

The native `command="close"` command is also supported, but it closes the dialog without the same cancelable close-request step.

For ordinary dismissal controls, `request-close` is generally preferable.

## Dismissal Behavior

The `closedby` attribute controls which user actions can dismiss a dialog.

T'Pico does not add custom outside-click handling.

### Light Dismissal

Use `closedby="any"` to permit dismissal by clicking outside the panel in supporting browsers.

```html
<dialog id="navigation-offcanvas" closedby="any">
	<aside>
		<article>
			<p>Navigation content.</p>
		</article>
	</aside>
</dialog>
```

This setting permits native light dismissal and platform close requests such as Escape.

It is useful for temporary navigation panels and supplementary information.

### Close Requests Only

Use `closedby="closerequest"` when outside-click dismissal should not close the panel.

```html
<dialog id="settings-offcanvas" closedby="closerequest">
	<aside>
		<article>
			<p>Settings content.</p>
		</article>
	</aside>
</dialog>
```

Platform close requests remain available.

This is also the default behavior for a modal dialog when `closedby` is omitted.

### Explicit Closing Only

Use `closedby="none"` when ordinary platform dismissal should be unavailable.

```html
<dialog id="important-offcanvas" closedby="none">
	<aside>
		<article>
			<p>Important content.</p>
		</article>
	</aside>
</dialog>
```

Developer-provided close controls remain available.

### Dismissal Summary

| `closedby` value | Outside click | Escape | Explicit close |
|---|---|---|---|
| `any` | Yes | Yes | Yes |
| `closerequest` | No | Yes | Yes |
| `none` | No | No | Yes |

Support for `closedby` depends on the browser. Older browsers may not support all dismissal options.

T'Pico does not include JavaScript fallbacks.

## Side Positioning

T'Pico positions the Offcanvas panel at the inline-start edge of the viewport.

The relevant CSS is:

```css
:where(dialog:has(> aside)) {
	inset-block: 0;
	inset-inline-end: auto;
	inset-inline-start: 0;
	margin: 0;
}
```

Unlike an ordinary modal, the offcanvas dialog is not centered.

The `margin: 0` declaration also overrides the centering behavior inherited from the shared modal styling.

### Left-to-Right Documents

In a left-to-right document, inline-start corresponds to the left side.

```html
<html lang="en" dir="ltr">
```

The Offcanvas panel opens from the left.

### Right-to-Left Documents

In a right-to-left document, inline-start corresponds to the right side.

```html
<html lang="ar" dir="rtl">
```

The panel opens from the right.

This direction-aware behavior comes from CSS logical properties and the framework's separate RTL transition rules.

It does not require a custom alignment attribute.

### Alignment Options

T'Pico does not provide built-in classes or attributes for choosing a left- or right-aligned panel independently of document direction.

Applications that need a different position can override the component's CSS.

When changing the side of the panel, remember that its opening and closing transforms must also be adjusted to match the new position.

## Responsive Width

Offcanvas width is determined by the viewport.

T'Pico uses:

```css
:where(dialog:has(> aside)) {
	inline-size: min(100dvw, max(400px, 33vw));
}
```

This produces the following behavior:

- On narrow viewports, the panel can occupy the full available width.
- On medium viewports, it is generally 400px wide.
- On sufficiently wide viewports, it grows to approximately one-third of the viewport width.

For example:

| Viewport width | Panel width |
|---|---|
| 320px | 320px |
| 768px | 400px |
| 1200px | 400px |
| 1600px | 528px |

These dimensions are based on the CSS calculation and assume ordinary CSS pixel viewport dimensions.

### No Fixed Maximum Width

The panel does not have a separate fixed maximum width.

On wide displays, the `33vw` portion of the calculation allows it to grow beyond 400px.

The `min(100dvw, ...)` expression prevents the calculated width from exceeding the dynamic viewport width.

### Customizing Width

To assign a different width to one panel:

```html
<dialog id="compact-offcanvas">
	<aside>
		<article>
			<p>Compact panel content.</p>
		</article>
	</aside>
</dialog>
```

```css
#compact-offcanvas {
	inline-size: min(100dvw, 320px);
}
```

This limits the panel to 320px while allowing it to shrink on narrower screens.

Application-specific CSS should be loaded after T'Pico.

## Full-Height Layout

T'Pico makes the Offcanvas dialog occupy the full dynamic viewport height.

```css
:where(dialog:has(> aside)) {
	block-size: 100dvh;
}
```

The direct-child aside fills the available height:

```css
:where(dialog > aside) {
	block-size: 100%;
	inline-size: 100%;
	margin: 0;
	min-block-size: 0;
}
```

The article also fills the container:

```css
:where(dialog > aside > article) {
	block-size: 100%;
	border-radius: 0;
	display: flex;
	flex-direction: column;
	inline-size: 100%;
	margin: 0;
	max-block-size: none;
	overflow: auto;
}
```

This creates a full-height content panel with a vertical flex layout.

### Square Corners

Unlike an ordinary card or centered modal, Offcanvas removes the article's rounded corners.

```css
border-radius: 0;
```

This allows the panel to meet the viewport edges without visible gaps at its corners.

### Scrollable Content

The article uses:

```css
overflow: auto;
```

When the panel's content exceeds the available height, the article can scroll.

The panel itself remains positioned at the side of the viewport.

T'Pico does not create a separate fixed header or independently scrolling body region.

The article is the scrolling container, so its header and footer participate in that same scrollable content.

## Headers

Offcanvas reuses the card component's direct-child header styling.

```html
<dialog id="help-offcanvas">
	<aside>
		<article>
			<header>
				<button
					type="button"
					command="request-close"
					commandfor="help-offcanvas"
					aria-label="Close"
				></button>

				<h2>Help</h2>
			</header>

			<p>Help information goes here.</p>
		</article>
	</aside>
</dialog>
```

The header receives a contrasting background, a bottom separator border, and consistent padding.

### Close Icon

T'Pico's modal styling also applies to the close button inside an Offcanvas header.

A button matching the supported close-command selector receives a CSS-generated X icon.

The default icon uses:

- A transparent background.
- A 1rem icon size.
- No visible border or shadow.
- Reduced opacity in its default state.
- Full opacity on hover or visible keyboard focus.

Provide an accessible name using `aria-label="Close"` because the icon-only button has no visible text.

### Header Layout Difference

Unlike the centered Modal component, the Offcanvas header does not receive the modal's `flex-direction: row-reverse` rule.

The close button instead uses the shared icon styling, including `float: inline-end`.

This positions the close icon at the inline-end side of the header.

For ordinary left-to-right layouts, that is the right side.

## Bottom-Aligned Footer

T'Pico uses flexbox to push the Offcanvas footer toward the bottom of the panel when sufficient space is available.

```css
:where(dialog > aside > article > footer) {
	flex-shrink: 0;
	margin-block-start: auto;
}
```

### Example

```html
<dialog id="filters-offcanvas">
	<aside>
		<article>
			<header>
				<button
					type="button"
					command="request-close"
					commandfor="filters-offcanvas"
					aria-label="Close"
				></button>

				<h2>Filters</h2>
			</header>

			<p>Select the filters to apply.</p>

			<footer>
				<button
					type="button"
					command="request-close"
					commandfor="filters-offcanvas"
				>
					Cancel
				</button>

				<button type="button">
					Apply Filters
				</button>
			</footer>
		</article>
	</aside>
</dialog>
```

When the content is short, the footer appears at the bottom of the panel.

When the content is taller than the available space, it follows the content and can be reached by scrolling.

**The footer is bottom-aligned, not sticky.**

It does not remain permanently visible while users scroll through long panel content.

The Apply Filters button in this example requires application logic to perform its action.

## Offcanvas Navigation

One of the most useful applications of Offcanvas is displaying navigation on smaller screens.

Because the panel contains an `<aside>`, T'Pico automatically applies its vertical navigation rules to a nested `<nav>`.

### Navigation Example

```html
<button
	type="button"
	command="show-modal"
	commandfor="navigation-offcanvas"
>
	Open Navigation
</button>

<dialog
	id="navigation-offcanvas"
	closedby="any"
	aria-labelledby="navigation-title"
>
	<aside>
		<article>
			<header>
				<button
					type="button"
					command="request-close"
					commandfor="navigation-offcanvas"
					aria-label="Close"
				></button>

				<h2 id="navigation-title">Navigation</h2>
			</header>

			<nav aria-label="Main navigation">
				<ul>
					<li>
						<a href="/" aria-current="page">Home</a>
					</li>
					<li>
						<a href="/documentation">Documentation</a>
					</li>
					<li>
						<a href="/examples">Examples</a>
					</li>
					<li>
						<a href="/about">About</a>
					</li>
				</ul>
			</nav>

			<footer>
				<button
					type="button"
					command="request-close"
					commandfor="navigation-offcanvas"
				>
					Close
				</button>
			</footer>
		</article>
	</aside>
</dialog>
```

The navigation is displayed vertically because it is inside an aside.

T'Pico handles the layout automatically.

### Nested Navigation

Offcanvas can also contain nested navigation using `<details>` and `<summary>`.

```html
<nav aria-label="Documentation navigation">
	<ul>
		<li>
			<a href="/documentation">Introduction</a>
		</li>

		<li>
			<details>
				<summary>Components</summary>

				<ul>
					<li><a href="/accordion">Accordion</a></li>
					<li><a href="/modal">Modal</a></li>
					<li><a href="/navigation">Navigation</a></li>
				</ul>
			</details>
		</li>
	</ul>
</nav>
```

T'Pico applies its existing nested sidebar navigation styling.

This includes indentation, vertical spacing, and borders for subordinate lists.

The browser handles the disclosure behavior without JavaScript.

See [Navigation](Navigation) for more information about these structures.

## Sliding Transitions

T'Pico provides optional CSS-only opening and closing transitions.

The shared Modal component defines opacity, display, overlay, and transform transitions.

Offcanvas overrides the modal's vertical movement with a horizontal sliding effect.

### Left-to-Right Transition

In a left-to-right layout, the closed-state transform is:

```css
:where(dialog:has(> aside)) {
	transform: translateX(-100%);
}
```

This places the panel outside the viewport on the left.

When opened, the transform becomes:

```css
:where(dialog:has(> aside)[open]) {
	transform: none;
}
```

The panel transitions into its visible position.

### Right-to-Left Transition

For right-to-left layouts, T'Pico reverses the transform direction.

```css
:where(dialog:has(> aside):dir(rtl)) {
	transform: translateX(100%);
}
```

The open state restores the panel's normal position:

```css
:where(dialog:has(> aside)[open]:dir(rtl)) {
	transform: none;
}
```

This makes the panel slide inward from the right side.

The physical translation direction changes with the document's writing direction.

### Starting Styles

The component uses `@starting-style` to define the initial transform when a hidden dialog becomes visible.

For example:

```css
@starting-style {
	:where(dialog:has(> aside)[open]) {
		transform: translateX(-100%);
	}

	:where(dialog:has(> aside)[open]:dir(rtl)) {
		transform: translateX(100%);
	}
}
```

These starting styles help supporting browsers animate the panel when it first opens.

### Closing Transitions

Offcanvas inherits the shared Modal component's discrete transition handling.

This includes:

```css
transition-behavior: allow-discrete;
```

The shared transition list also includes `display` and `overlay`.

These properties allow supporting browsers to keep the dialog visible and in the top layer while its closing transition completes.

Where the required browser features are unavailable, the panel may close immediately instead of sliding out.

T'Pico does not use JavaScript to reproduce the effect.

## Reduced Motion

Offcanvas transitions are defined inside:

```css
@media (prefers-reduced-motion: no-preference) {
	/* Offcanvas transitions */
}
```

When the user requests reduced motion, the horizontal sliding transitions are not applied.

The shared Modal component also omits its optional opacity and transform transitions.

The panel continues to open and close using the browser's native dialog behavior.

This allows T'Pico to respect motion preferences without JavaScript.

## Backdrop

Offcanvas uses the same native backdrop styling as Modal.

The backdrop is provided by the `<dialog>` element when opened modally.

T'Pico styles it using:

```css
:where(dialog)::backdrop {
	backdrop-filter: var(--t-pico-modal-overlay-backdrop-filter);
	background-color: var(--t-pico-modal-overlay-background-color);
}
```

By default, the backdrop uses a semi-transparent, theme-aware color and a blur effect.

### Customizing the Backdrop

To remove the blur:

```css
dialog:has(> aside) {
	--t-pico-modal-overlay-backdrop-filter: none;
}
```

To customize the backdrop color:

```css
dialog:has(> aside) {
	--t-pico-modal-overlay-background-color: light-dark(
		oklch(0% 0 0 / 50%),
		oklch(0% 0 0 / 75%)
	);
}
```

The customization applies to Offcanvas dialogs without changing ordinary modals.

The backdrop is a native dialog feature. It is not an additional HTML element created by T'Pico.

## Customizing Offcanvas

Offcanvas uses the shared design tokens from T'Pico's Modal and Card components.

| Variable | Purpose |
|---|---|
| `--t-pico-spacing` | General spacing |
| `--t-pico-block-spacing-horizontal` | Panel content padding |
| `--t-pico-block-spacing-vertical` | Panel content spacing |
| `--t-pico-card-background-color` | Panel background |
| `--t-pico-card-box-shadow` | Panel shadow |
| `--t-pico-card-sectioning-background-color` | Header and footer backgrounds |
| `--t-pico-modal-overlay-backdrop-filter` | Backdrop blur |
| `--t-pico-modal-overlay-background-color` | Backdrop color |
| `--t-pico-icon-close` | Close button icon |
| `--t-pico-transition` | Transition timing |

### Changing the Background

The visible panel is an article.

To change its background:

```css
dialog > aside > article {
	--t-pico-card-background-color: light-dark(
		oklch(98% 0.01 250),
		oklch(20% 0.01 250)
	);
}
```

The variable is declared on the article, so the override should target that element.

### Removing the Shadow

```css
dialog > aside > article {
	--t-pico-card-box-shadow: none;
}
```

This changes Offcanvas panel shadows without affecting ordinary cards.

### Changing Transition Duration

```css
dialog:has(> aside) {
	--t-pico-transition: 0.3s ease-in-out;
}
```

This customizes the timing inherited from the shared Modal component.

Transitions remain subject to the user's reduced-motion preference.

### Customizing One Panel

Applications can target individual panels using native HTML IDs.

```html
<dialog id="settings-offcanvas">
	<aside>
		<article>
			<p>Settings content.</p>
		</article>
	</aside>
</dialog>
```

```css
#settings-offcanvas {
	inline-size: min(100dvw, 480px);
}

#settings-offcanvas > aside > article {
	--t-pico-card-box-shadow: none;
}
```

T'Pico does not require classes or custom attributes for its default styling.

Application-specific CSS can be used when a particular panel needs additional customization.

## Accessibility Considerations

Offcanvas relies on the native HTML Dialog API for modal interaction behavior.

When opened using `show-modal`, the browser manages focus and makes the underlying document inert.

However, accessible behavior also depends on the panel's content and purpose.

### Accessible Names

Every Offcanvas dialog should have a meaningful accessible name.

Use `aria-labelledby` to associate the dialog with a visible heading.

```html
<dialog
	id="help-offcanvas"
	aria-labelledby="help-title"
>
	<aside>
		<article>
			<header>
				<button
					type="button"
					command="request-close"
					commandfor="help-offcanvas"
					aria-label="Close"
				></button>

				<h2 id="help-title">Help</h2>
			</header>

			<p>Help information.</p>
		</article>
	</aside>
</dialog>
```

The accessible name helps users understand the purpose of the dialog.

### Close Controls

Provide an obvious way to dismiss the panel.

For icon-only close buttons, include an accessible name such as `aria-label="Close"`.

Do not rely solely on outside-click dismissal.

### Keyboard Interaction

Native modal dialogs support ordinary keyboard navigation.

- Tab and Shift+Tab move between focusable controls.
- Enter and Space activate native buttons.
- Escape requests dismissal when permitted.
- Focus is managed by the browser while the dialog is modal.

T'Pico does not implement a separate JavaScript focus trap.

### Using an Aside

The `<aside>` element represents content that is complementary to the surrounding content or context.

This aligns with common Offcanvas use cases, particularly supplementary navigation, filters, and related settings.

However, developers should consider whether the panel's content genuinely fits that semantic purpose.

The presence of `<aside>` is required by T'Pico's Offcanvas implementation, so this is an intentional structural convention.

### General Recommendations

When using Offcanvas:

- Provide a meaningful dialog title.
- Associate the title using `aria-labelledby`.
- Use native buttons for actions and anchors for navigation.
- Provide an accessible name for icon-only close controls.
- Preserve visible keyboard focus indicators.
- Test keyboard navigation and dismissal behavior.
- Avoid placing essential information exclusively in a panel when it should always be visible.
- Consider whether modal interaction is appropriate for the panel's purpose.
- Ensure long content remains readable and scrollable.
- Test the layout in both light and dark themes.
- Verify right-to-left behavior when supporting RTL languages.

T'Pico provides the styling and native dialog integration, but the consuming application remains responsible for its content and behavior.

## Browser Considerations

Offcanvas uses the same modern browser capabilities as Modal, along with additional CSS layout and positioning features.

| Feature | Purpose |
|---|---|
| `<dialog>` | Native dialog behavior |
| Invoker Commands API | Declarative opening and closing |
| `closedby` | Native dismissal behavior |
| `:has()` | Identifying Offcanvas dialogs |
| `::backdrop` | Modal backdrop |
| Flexbox | Vertical panel content and footer alignment |
| Logical properties | Direction-aware positioning |
| `:dir()` | RTL sliding direction |
| Dynamic viewport units | Responsive sizing |
| `@starting-style` | Opening transitions |
| `transition-behavior: allow-discrete` | Closing transitions |
| `overlay` transition | Delayed removal from the top layer |

Not all browsers support every feature identically.

In particular, the advanced transition features may not behave consistently across browser versions.

Where a browser cannot animate the dialog's exit transition, the panel may close abruptly.

T'Pico deliberately accepts this limitation rather than introducing JavaScript fallbacks.

## Offcanvas vs. Modal

Both components use the native `<dialog>` element and share much of their underlying styling.

The main differences are structural and presentational.

| Feature | Modal | Offcanvas |
|---|---|---|
| Structure | `dialog > article` | `dialog > aside > article` |
| Position | Centered | Inline-start edge |
| Width | Responsive maximum widths | Viewport-based side panel |
| Height | Limited by viewport | Full viewport |
| Corners | Rounded | Square |
| Transition | Vertical movement | Horizontal sliding |
| Footer | Normal document flow | Pushed to bottom when space permits |
| Backdrop | Native dialog backdrop | Native dialog backdrop |

Choose Modal when the content should appear in a centered dialog.

Choose Offcanvas when a side panel is more appropriate, such as for navigation, filters, settings, or other supplementary interfaces.

See [Modal](Modal) for more information about the shared dialog behavior.

## Source Files

T'Pico's Offcanvas implementation is defined in:

```text
src/components/offcanvas.css
```

It also depends on styling provided by:

- `src/components/modal.css` - Shared dialog presentation, backdrop, close buttons, and transitions.
- `src/components/card.css` - Article, header, and footer styling.
- `src/components/navigation.css` - Vertical and nested navigation.
- `src/elements/nav.css` - Navigation layout inside an aside.
- `src/elements/button.css` - Native button appearance.
- `src/core/accessibility.css` - Reduced-motion handling.
- `src/core/root.css` - Shared spacing and transition variables.

The Offcanvas component is included in every T'Pico distribution stylesheet and does not require separate CSS or JavaScript dependencies.
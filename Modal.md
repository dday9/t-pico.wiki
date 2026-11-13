# Modal

T'Pico provides a modal component using the native HTML `<dialog>` element.

Modals are useful for presenting information or requesting user input that requires attention before returning to the main page.

T'Pico builds on the browser's native dialog functionality, adding consistent styling, responsive sizing, a backdrop, close buttons, and optional transitions.

The component does not require JavaScript for basic opening and closing behavior in browsers that support declarative dialog commands.

## Basic Modal

A modal consists of a `<dialog>` containing an `<article>` element.

Use a button with `command="show-modal"` to open it.

```html
<button
	type="button"
	command="show-modal"
	commandfor="example-modal"
>
	Open Modal
</button>

<dialog id="example-modal" closedby="any" aria-labelledby="modal-title">
	<article>
		<header>
			<button
				type="button"
				command="request-close"
				commandfor="example-modal"
				aria-label="Close"
			></button>

			<h2 id="modal-title">Example Modal</h2>
		</header>

		<p>
			This modal uses native HTML and CSS
			without requiring JavaScript.
		</p>

		<footer>
			<button
				type="button"
				command="request-close"
				commandfor="example-modal"
			>
				Close
			</button>
		</footer>
	</article>
</dialog>
```

T'Pico automatically provides:

- A centered dialog.
- A card-style content container.
- Responsive width and height constraints.
- A semi-transparent, blurred backdrop.
- A header with an icon-only close button.
- A footer for actions.
- Optional opening and closing transitions.

The browser manages the modal's visibility, keyboard interaction, and focus behavior.

## HTML Structure

T'Pico's modal styling relies on the following structure:

```html
<dialog>
	<article>
		<header>
			<!-- Header content -->
		</header>

		<!-- Modal content -->

		<footer>
			<!-- Footer content -->
		</footer>
	</article>
</dialog>
```

The `<dialog>` element provides the native interaction behavior.

The `<article>` element provides the visible card appearance.

The header and footer are optional.

### Why Use an Article?

T'Pico's card component already styles `<article>` elements with backgrounds, padding, rounded corners, and shadows.

The modal component reuses this styling rather than introducing a separate visual container.

The dialog itself has a transparent background, no border, and no padding.

The article becomes the visible modal panel.

### Direct-Child Relationships

The structure is important because T'Pico uses direct-child selectors.

For example:

```css
:where(dialog > article) {
	/* Modal panel styling */
}
```

A directly nested article receives the expected modal sizing and overflow behavior.

The same applies to the modal header:

```css
:where(dialog > article > header) {
	/* Modal header layout */
}
```

Adding unnecessary wrapper elements between these components can prevent the expected styling from applying.

## Opening a Modal

T'Pico uses the native Invoker Commands API to open modal dialogs.

```html
<button
	type="button"
	command="show-modal"
	commandfor="settings-modal"
>
	Open Settings
</button>
```

The `commandfor` attribute identifies the target dialog.

Its value must match the dialog's `id`.

```html
<dialog id="settings-modal">
	<article>
		<p>Settings content.</p>
	</article>
</dialog>
```

The `show-modal` command opens the dialog as a modal, equivalent to calling the native `showModal()` method.

### Native Modal Behavior

When opened modally, the browser:

- Places the dialog in the top layer.
- Makes the rest of the document inert.
- Manages focus within the dialog.
- Provides a backdrop.
- Supports platform-specific dismissal behavior.

T'Pico supplies the visual presentation, while the browser manages these interactions.

### Modal vs. Non-Modal Dialogs

The `<dialog>` element can be opened in different ways.

| Method | Behavior |
|---|---|
| `command="show-modal"` | Opens a modal dialog |
| `showModal()` | Opens a modal dialog through JavaScript |
| `show()` | Opens a non-modal dialog through JavaScript |
| `open` attribute | Displays a non-modal dialog |

The distinction matters.

For example:

```html
<dialog open>
	<article>
		<p>This dialog is displayed non-modally.</p>
	</article>
</dialog>
```

Although T'Pico applies its dialog styling, the `open` attribute alone does not place the dialog in the top layer or make the background inert.

For ordinary T'Pico modals, use `command="show-modal"` rather than manually adding the `open` attribute.

## Closing a Modal

T'Pico supports native declarative close commands.

### Request Close

The recommended close command for dismissing a modal is `request-close`.

```html
<button
	type="button"
	command="request-close"
	commandfor="example-modal"
>
	Cancel
</button>
```

This requests that the browser close the dialog.

Before closing, the browser dispatches a cancelable `cancel` event.

Application logic can intercept that event when necessary, such as to prevent a dialog from closing while unsaved changes require confirmation.

If the close request is not canceled, the dialog closes.

### Close

The `close` command closes the dialog directly.

```html
<button
	type="button"
	command="close"
	commandfor="example-modal"
>
	Done
</button>
```

Unlike `request-close`, the `close` command does not provide the same opportunity to cancel the close operation.

Both commands are supported by the native HTML API in compatible browsers.

### Choosing a Close Command

| Command | Purpose |
|---|---|
| `show-modal` | Opens the dialog modally |
| `request-close` | Requests dismissal and allows the `cancel` event |
| `close` | Closes the dialog directly |

For ordinary Cancel and Close controls, `request-close` is generally a good choice.

Use `close` when the application intends to complete the closing operation directly.

T'Pico provides close-icon styling for buttons with either close command when they appear in an article header.

## Close Button

T'Pico includes a CSS-generated close icon.

Place an empty button with `command="request-close"` inside the modal header.

```html
<header>
	<button
		type="button"
		command="request-close"
		commandfor="example-modal"
		aria-label="Close"
	></button>

	<h2>Example Modal</h2>
</header>
```

T'Pico automatically displays an X-shaped icon using a CSS background image.

No additional SVG markup or icon library is required.

### Header Ordering

The modal header uses:

```css
:where(dialog > article > header) {
	align-items: center;
	display: flex;
	flex-direction: row-reverse;
	justify-content: space-between;
}
```

Because of the reversed flex direction, place the close button before the heading in the HTML to display it on the right side in a left-to-right layout.

This also keeps the button's location predictable without requiring additional classes.

### Icon Appearance

The close button uses:

- A transparent background.
- A built-in X-shaped icon.
- A 1rem width and height.
- No visible border or box shadow.
- Reduced opacity by default.
- Full opacity on hover or visible keyboard focus.

The default icon is provided directly by `src/components/modal.css`.

### Accessible Name

Because the button contains no visible text, it must have an accessible name.

```html
<button
	type="button"
	command="request-close"
	commandfor="example-modal"
	aria-label="Close"
></button>
```

The `aria-label` attribute allows assistive technology to identify the control.

Without it, the icon-only button would not have an adequate accessible name.

### Alternative Close Button

A modal does not have to use the icon-only control.

An ordinary text button can be placed in the footer.

```html
<footer>
	<button
		type="button"
		command="request-close"
		commandfor="example-modal"
	>
	Cancel
	</button>
</footer>
```

This button retains the framework's normal button styling.

## Dismissal Behavior

The HTML `closedby` attribute controls which user actions can dismiss a dialog.

T'Pico does not implement custom backdrop-click handling.

Instead, it relies on the browser's native behavior.

### Light Dismiss

To allow the user to close the modal by clicking outside it, use:

```html
<dialog id="example-modal" closedby="any">
	<article>
		<p>Modal content.</p>
	</article>
</dialog>
```

In supporting browsers, `closedby="any"` allows dismissal through:

- Clicking outside the dialog.
- Pressing Escape or using an equivalent platform action.
- Explicit developer-provided close mechanisms.

This is useful for informational dialogs that do not require an explicit decision.

### Close Requests Only

Use `closedby="closerequest"` to disable light dismissal while allowing platform close requests.

```html
<dialog id="example-modal" closedby="closerequest">
	<article>
		<p>Modal content.</p>
	</article>
</dialog>
```

For a dialog opened with `show-modal`, this is also the default behavior when `closedby` is omitted.

### Explicit Closing

Use `closedby="none"` when ordinary platform dismissal should be unavailable.

```html
<dialog id="example-modal" closedby="none">
	<article>
		<p>Please complete the required action.</p>
	</article>
</dialog>
```

Developer-provided close commands can still dismiss the dialog.

### Summary

| Value | Outside Click | Escape | Explicit Close |
|---|---|---|---|
| `any` | Yes | Yes | Yes |
| `closerequest` | No | Yes | Yes |
| `none` | No | No | Yes |

The behavior shown depends on browser support for the `closedby` attribute.

In browsers without support for this attribute, modal dialogs generally retain their default Escape behavior, but outside-click dismissal may not be available.

T'Pico does not provide a JavaScript fallback.

## Modal Headers

A modal header can contain a heading and a close button.

```html
<header>
	<button
		type="button"
		command="request-close"
		commandfor="notification-modal"
		aria-label="Close"
	></button>

	<h2 id="notification-title">Notification</h2>
</header>
```

T'Pico places the controls at opposite sides of the header and aligns them vertically.

Headings inside modal and offcanvas article headers have their bottom margins removed.

This prevents unnecessary spacing within the header.

The header also inherits the card component's background, padding, and separator border.

### Heading Levels

You can use any appropriate heading level from `<h1>` through `<h6>`.

Choose the level based on the surrounding document hierarchy rather than the visual appearance.

The modal does not require a particular heading level.

## Modal Footers

A modal footer contains actions related to the dialog.

```html
<footer>
	<button
		type="button"
		command="request-close"
		commandfor="example-modal"
	>
	Cancel
	</button>

	<button type="button">
		Confirm
	</button>
</footer>
```

T'Pico aligns footer content toward the end of the inline direction.

It also removes the bottom margins from direct-child buttons and button-styled links.

When multiple buttons are present, the framework adds horizontal spacing between them.

### Action Behavior

The Confirm button in this example has no functionality on its own.

T'Pico does not automatically submit forms, save data, or perform application operations.

The consuming application must implement actions that are not already provided by native HTML.

### Choosing Button Types

Buttons used solely to close a dialog should generally include:

```html
type="button"
```

This prevents accidental form submission when the dialog contains a form.

Use `type="submit"` when the button is intended to submit an associated form.

## Modals with Forms

A modal can contain native form controls.

```html
<button
	type="button"
	command="show-modal"
	commandfor="profile-modal"
>
	Edit Profile
</button>

<dialog id="profile-modal" closedby="closerequest" aria-labelledby="profile-title">
	<article>
		<header>
			<button
				type="button"
				command="request-close"
				commandfor="profile-modal"
				aria-label="Close"
			></button>

			<h2 id="profile-title">Edit Profile</h2>
		</header>

		<form id="profile-form" action="/profile" method="post">
			<label for="profile-name">Name</label>
			<input
				type="text"
				id="profile-name"
				name="name"
				required
			>

			<label for="profile-email">Email</label>
			<input
				type="email"
				id="profile-email"
				name="email"
				required
			>
		</form>

		<footer>
			<button
				type="button"
				command="request-close"
				commandfor="profile-modal"
			>
				Cancel
			</button>

			<button type="submit" form="profile-form">
				Save Changes
			</button>
		</footer>
	</article>
</dialog>
```

The form retains T'Pico's standard input, label, and validation styling.

The footer remains a direct child of the article, so it receives the modal's footer styling.

The Save Changes button uses the native `form` attribute to submit the form even though it is outside the `<form>` element.

This example requires an application endpoint at `/profile` to process the submitted data.

### Form Submission vs. Dialog Dismissal

Submitting a form and closing a dialog are separate operations.

A normal form submission follows the form's `action` and `method` attributes.

If you want to close a dialog without submitting data to a server, HTML also provides `method="dialog"`.

```html
<form method="dialog">
	<button type="submit">Done</button>
</form>
```

Submitting this form closes the containing dialog rather than making a normal HTTP form submission.

This behavior is provided by the browser.

For forms that save data asynchronously, application logic must handle the operation and determine when the dialog should close.

## Responsive Sizing

T'Pico automatically adjusts modal dimensions according to the available viewport.

The modal's width is based on the viewport, with spacing on both sides.

```css
:where(dialog) {
	inline-size: calc(100% - var(--t-pico-spacing) * 2);
}
```

The framework also applies maximum widths at larger viewports.

| Viewport Width | Maximum Modal Width |
|---|---|
| Below 576px | Available width minus surrounding spacing |
| 576px and above | 510px |
| 768px and above | 700px |

These limits apply to ordinary modals rather than offcanvas panels.

### Modal Height

The article inside the dialog uses:

```css
:where(dialog > article) {
	max-block-size: calc(100dvh - var(--t-pico-spacing) * 2);
	overflow: auto;
}
```

This prevents the visible panel from extending beyond the viewport height, allowing for spacing around it.

If the content is taller than the available space, the article becomes scrollable.

The dialog remains centered while its content can scroll independently.

### Mobile Viewports

The use of dynamic viewport units allows the maximum content height to respond to changes in available viewport space.

This is particularly useful on mobile devices where browser interface elements can affect the available height.

T'Pico does not require separate mobile-specific modal markup.

## Backdrop

Modal dialogs display a backdrop behind the visible content.

T'Pico styles the native `::backdrop` pseudo-element.

```css
:where(dialog)::backdrop {
	backdrop-filter: var(--t-pico-modal-overlay-backdrop-filter);
	background-color: var(--t-pico-modal-overlay-background-color);
}
```

The default backdrop uses a semi-transparent color appropriate for the active light or dark theme.

A blur filter provides additional visual separation between the dialog and the underlying page.

### Backdrop Variables

| Variable | Default Purpose |
|---|---|
| `--t-pico-modal-overlay-backdrop-filter` | Blur effect |
| `--t-pico-modal-overlay-background-color` | Theme-aware overlay color |

The default blur is:

```css
blur(0.375rem)
```

### Removing the Blur

To remove the blur while preserving the backdrop color:

```css
dialog {
	--t-pico-modal-overlay-backdrop-filter: none;
}
```

### Changing the Backdrop Color

```css
dialog {
	--t-pico-modal-overlay-background-color: light-dark(
		oklch(0% 0 0 / 50%),
		oklch(0% 0 0 / 75%)
	);
}
```

This changes the overlay opacity separately for light and dark themes.

The backdrop variables are declared directly on `<dialog>`, so targeting that element is preferable to overriding them only on `:root`.

### Non-Modal Dialogs

A non-modal dialog opened through the `open` attribute or `show()` method does not receive the same modal backdrop behavior.

The browser provides the backdrop for dialogs opened modally.

## Transitions and Reduced Motion

T'Pico includes optional transitions for opening and closing dialogs.

These transitions are enabled only when the user has not requested reduced motion.

### Opening Transition

When a modal opens, T'Pico transitions it from:

- Opacity `0` to `1`.
- A slight downward offset to its normal position.

The initial transform is:

```css
transform: translateY(0.5rem);
```

The final open state uses:

```css
transform: none;
```

This creates a subtle fade-and-move effect.

### Closing Transition

T'Pico uses modern CSS features to support exit transitions.

These include:

```css
transition-behavior: allow-discrete;
```

The dialog also transitions its `display` and `overlay` properties alongside opacity and transform.

These discrete transitions allow supporting browsers to keep the dialog visible long enough for its closing transition to complete.

### Starting Styles

The component uses `@starting-style` to establish the initial appearance when a previously hidden dialog opens.

```css
@starting-style {
	:where(dialog[open]) {
		opacity: 0;
		transform: translateY(0.5rem);
	}
}
```

This allows the opening transition to run when the dialog first becomes visible.

### Reduced Motion

The transitions are defined inside:

```css
@media (prefers-reduced-motion: no-preference) {
	/* Modal transitions */
}
```

When the user requests reduced motion, these optional modal transitions are not applied.

The dialog continues to open and close through native browser behavior.

### Browser Differences

Not every browser supports all of the CSS features necessary for identical opening and closing transitions.

For example, browsers without the required discrete transition support may close dialogs immediately rather than displaying the exit animation.

T'Pico accepts these differences rather than introducing JavaScript fallbacks.

The underlying modal interaction does not depend on the animation.

## Customizing Modals

T'Pico exposes several variables and ordinary CSS properties that can be used to customize the modal appearance.

| Variable | Purpose |
|---|---|
| `--t-pico-modal-overlay-backdrop-filter` | Backdrop blur |
| `--t-pico-modal-overlay-background-color` | Backdrop color |
| `--t-pico-icon-close` | Close icon |
| `--t-pico-spacing` | Viewport spacing and internal layout |
| `--t-pico-transition` | Opening and closing transition timing |
| `--t-pico-border-radius` | Card and close-button corners |
| `--t-pico-outline-width` | Close-button focus outline |
| `--t-pico-primary-focus` | Focus indicator color |

The visible panel also inherits the card component's styling variables.

### Changing Modal Width

To customize one modal's maximum width:

```html
<dialog id="wide-modal">
	<article>
		<p>Modal content.</p>
	</article>
</dialog>
```

```css
#wide-modal {
	max-inline-size: 900px;
}
```

This overrides the framework's default responsive maximum widths.

Remember that the modal's actual width is still constrained by the viewport.

### Removing Card Shadows

```css
dialog > article {
	--t-pico-card-box-shadow: none;
}
```

This removes the card shadow inside modals without affecting ordinary articles elsewhere on the page.

### Changing the Close Icon

T'Pico uses `--t-pico-icon-close` to define the background image of its icon-only close button.

```css
dialog {
	--t-pico-icon-close: url("/images/custom-close.svg");
}
```

The replacement image should remain recognizable at the framework's default icon size of 1rem.

### Changing Transition Timing

```css
dialog {
	--t-pico-transition: 0.3s ease-in-out;
}
```

This changes the timing used by the modal's transitions.

When the user requests reduced motion, T'Pico still suppresses the optional animation behavior.

### Customizing One Modal

Applications may also target specific dialogs using an ordinary HTML ID.

```css
#settings-modal {
	--t-pico-modal-overlay-backdrop-filter: blur(0.5rem);
}

#settings-modal > article {
	--t-pico-card-box-shadow: none;
}
```

T'Pico does not require IDs or classes for its default styling, but application-specific selectors are permitted.

See [CSS Variables](CSS-Variables) for more information about customization and cascade layers.

## Accessibility Considerations

Native modal dialogs provide important accessibility behavior through the browser.

When opened using `show-modal`, the browser manages focus and makes the rest of the document inert.

However, accessible modal design also depends on the application's markup and content.

### Accessible Names

Every modal should have an accessible name.

A common approach is to connect the dialog to its visible heading using `aria-labelledby`.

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

		<p>Help information goes here.</p>
	</article>
</dialog>
```

This allows assistive technology to identify the dialog by its heading.

### Descriptions

For dialogs containing a short, meaningful description, `aria-describedby` can provide additional context.

```html
<dialog
	id="confirmation-modal"
	aria-labelledby="confirmation-title"
	aria-describedby="confirmation-description"
>
	<article>
		<header>
			<button
				type="button"
				command="request-close"
				commandfor="confirmation-modal"
				aria-label="Close"
			></button>

			<h2 id="confirmation-title">Confirm Action</h2>
		</header>

		<p id="confirmation-description">
			Are you sure you want to continue?
		</p>

		<footer>
			<button
				type="button"
				command="request-close"
				commandfor="confirmation-modal"
			>
				Cancel
			</button>

			<button type="button">
				Continue
			</button>
		</footer>
	</article>
</dialog>
```

The Continue button is a visual example and requires application logic to perform an action.

For long or complex dialog content, avoid associating the entire content region as one long accessible description.

### Focus Management

The browser provides native focus management for modal dialogs.

When a dialog opens, focus moves into the dialog according to the browser's dialog focusing rules.

When the dialog closes, focus generally returns to the element that opened it, when appropriate.

Applications should still verify that the initial focus location makes sense for the dialog's purpose.

For complex dialogs, additional application logic or an appropriate `autofocus` attribute may be necessary.

### Keyboard Interaction

Native modal dialogs support keyboard interaction.

- Tab and Shift+Tab navigate between focusable controls.
- Enter and Space activate native buttons.
- Escape requests dismissal when permitted.
- Background content is inert while the modal is open.

T'Pico does not implement a separate JavaScript focus trap.

### General Recommendations

When using modals:

- Provide a clear and descriptive dialog title.
- Use `aria-labelledby` to associate the title with the dialog.
- Give icon-only buttons accessible names.
- Provide an obvious way to dismiss the dialog.
- Use `closedby` according to the interaction's purpose.
- Avoid accidental dismissal when unsaved information could be lost.
- Use native buttons for actions.
- Preserve visible focus indicators.
- Test the dialog using keyboard navigation.
- Avoid opening modals unnecessarily when ordinary page content would be sufficient.
- Verify behavior in both light and dark themes.

T'Pico provides the styling and relies on native interaction behavior, but the application remains responsible for appropriate dialog content and actions.

## Browser Considerations

The Modal component relies on several modern HTML and CSS capabilities.

| Feature | Purpose |
|---|---|
| `<dialog>` | Native dialog behavior |
| Invoker Commands API | Declarative opening and closing |
| `closedby` | Native dismissal configuration |
| `::backdrop` | Background overlay |
| `backdrop-filter` | Background blur |
| `light-dark()` | Theme-aware colors |
| `@starting-style` | Opening transition |
| `transition-behavior: allow-discrete` | Discrete visibility transitions |
| `overlay` transition | Delayed top-layer removal |
| Dynamic viewport units | Responsive sizing |

T'Pico targets modern evergreen browsers.

Not all of these features have identical support across browser versions.

In particular, the `closedby` attribute and the more advanced transition features may behave differently or be unavailable in some browsers.

The framework does not provide JavaScript compatibility fallbacks.

Applications should test modal opening, closing, dismissal, focus behavior, and scrolling in their target browsers.

## Modal vs. Offcanvas

T'Pico also provides an Offcanvas component using the same native `<dialog>` element.

The distinction comes from the HTML structure.

A modal uses:

```html
<dialog>
	<article>
		<!-- Modal content -->
	</article>
</dialog>
```

An offcanvas panel uses:

```html
<dialog>
	<aside>
		<article>
			<!-- Offcanvas content -->
		</article>
	</aside>
</dialog>
```

T'Pico identifies an offcanvas panel using the presence of a direct-child `<aside>`.

This allows the two components to share dialog behavior while receiving different layouts.

The Modal component is centered and width-constrained.

The Offcanvas component is positioned at the side of the viewport and uses a full-height panel.

See [Offcanvas](Offcanvas) for more information.

## Source Files

The Modal component is defined in:

```text
src/components/modal.css
```

Related styling is provided by:

- `src/components/card.css` - Article backgrounds, padding, borders, and shadows.
- `src/components/offcanvas.css` - Side-panel behavior for dialogs containing an aside.
- `src/elements/button.css` - Native button appearance and interaction states.
- `src/core/accessibility.css` - Reduced-motion adjustments.
- `src/core/root.css` - Shared spacing, border radius, and transition variables.
- `src/themes/colors.css` - Theme-aware text and background colors.

The Modal component is included in all T'Pico distribution stylesheets and does not require additional CSS or JavaScript dependencies for its basic native interactions.
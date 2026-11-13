# Browser Support

T'Pico is designed for modern, evergreen web browsers.

The framework uses modern CSS and native HTML capabilities rather than maintaining compatibility with older browser implementations.

Its primary targets are:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Apple Safari

T'Pico also targets the corresponding modern mobile browsers, including Chrome for Android, Firefox for Android, and Safari on iOS.

However, not every browser implements every feature identically.

Some T'Pico components depend on relatively recent browser capabilities, and certain visual effects or interactions may behave differently across browsers.

**T'Pico does not provide JavaScript polyfills or compatibility fallbacks for unsupported browser features.**

## Browser Compatibility Philosophy

T'Pico prioritizes modern web standards over backward compatibility.

This is a deliberate design decision.

Rather than recreating native browser functionality with JavaScript, the framework uses HTML and CSS capabilities such as:

- CSS cascade layers.
- Modern CSS selectors.
- CSS custom properties.
- OKLCH colors.
- The `light-dark()` function.
- Native HTML dialogs.
- The Popover API.
- CSS Anchor Positioning.
- Native disclosure elements.
- Modern CSS transitions.

These features allow T'Pico to remain classless and CSS-only.

### Progressive Enhancement

Some modern CSS features are used to enhance existing browser behavior.

For example, an accordion uses native `<details>` and `<summary>` elements.

Even when a browser does not support T'Pico's optional accordion transitions, the browser can still open and close the disclosure.

Other features have a more significant dependency.

For example, T'Pico's Modal component uses declarative dialog commands. A browser that does not support these commands cannot open the modal through the documented HTML-only approach.

The distinction between essential functionality and optional presentation is important.

## Browser Support Overview

T'Pico targets current releases of the following browser families:

| Browser | Target |
|---|---|
| Chrome | Current stable release |
| Edge | Current stable release |
| Firefox | Current stable release |
| Safari | Current stable release |
| Chrome for Android | Current stable release |
| Firefox for Android | Current stable release |
| Safari on iOS | Current stable release |

This is a statement of the project's intended browser targets, not a certification that every component has been fully tested in each release.

T'Pico does not currently publish a minimum-version compatibility guarantee.

Older versions may support portions of the framework, but full functionality should not be assumed.

Internet Explorer and other legacy browsers are not supported.

## Core CSS Requirements

T'Pico relies on several modern CSS features throughout its source.

These features are foundational to the framework's appearance and customization system.

| Feature | Purpose |
|---|---|
| CSS cascade layers (`@layer`) | Organize styles and control precedence |
| CSS custom properties | Define reusable design tokens |
| `:where()` | Keep selector specificity low |
| `:is()` | Combine related selectors |
| `:has()` | Style elements based on their descendants or siblings |
| OKLCH | Define modern color scales |
| `color-mix()` | Generate related colors and transparency |
| `light-dark()` | Select colors according to the active theme |
| Logical properties | Support direction-aware spacing and layout |
| Flexbox | Arrange navigation, groups, and toolbars |

These capabilities are used throughout the framework rather than being isolated to one component.

### Color System Requirements

T'Pico defines its primitive color scales using OKLCH.

For example:

```css
--t-pico-azure-550: oklch(55% 0.15 245);
```

The framework also uses `color-mix()` to produce related colors:

```css
color-mix(in srgb, var(--t-pico-primary) 50%, transparent)
```

Light and dark colors are selected using `light-dark()`:

```css
--t-pico-primary: light-dark(
	var(--t-pico-accent-primary-light),
	var(--t-pico-accent-primary-dark)
);
```

Browsers without support for these features may not render the intended colors.

T'Pico does not provide a separate legacy RGB or hexadecimal fallback palette.

### Cascade Layers

T'Pico organizes its styles using:

```css
@layer reset, tokens, themes, core, elements, components;
```

The layer order is established by the shared base stylesheet.

Browsers must support CSS cascade layers to reproduce the intended cascade behavior.

Developers can customize T'Pico using a separate stylesheet loaded after its distribution file.

See [CSS Variables](CSS-Variables) for more information.

## Component Compatibility

Different T'Pico components rely on different HTML and CSS capabilities.

| Component | Important Browser Features | Compatibility Considerations |
|---|---|---|
| Accordion | `<details>`, `<summary>`, `::details-content` | Content animation may vary |
| Card | CSS logical properties, `light-dark()` | Primarily presentational |
| Dropdown | Popover API, `:has()`, CSS Anchor Positioning | Placement depends on anchor support |
| Group | Flexbox, `:has()` | Focus styling depends on modern selectors |
| Loading | CSS pseudo-elements and animations | Rotation is disabled for reduced motion |
| Modal | `<dialog>`, Invoker Commands API, `closedby` | Dismissal and exit transitions may vary |
| Navigation | Flexbox, `:has()`, `<details>` | Dropdowns have additional requirements |
| Offcanvas | `<dialog>`, `:has()`, logical positioning | Sliding transitions may vary |
| Switch | Checkbox, CSS pseudo-elements | Native behavior with custom presentation |
| Toolbar | `<menu>`, `:has()`, `:checked` | Checkbox toggle appearance requires modern selectors |

The following sections explain the most significant differences.

## Accordion Compatibility

T'Pico's Accordion component uses native `<details>` and `<summary>` elements.

```html
<details>
	<summary>Additional Information</summary>
	<p>Expandable content.</p>
</details>
```

The browser manages opening and closing.

T'Pico also uses `::details-content` to style and animate the expandable content.

```css
:where(details)::details-content {
	opacity: 0;
	transition:
		content-visibility var(--t-pico-accordion-fade-duration) allow-discrete,
		opacity var(--t-pico-accordion-fade-duration) ease-in-out;
}
```

### Browser Differences

The `::details-content` pseudo-element is supported in modern Chrome, Edge, Firefox, and Safari releases.

However, support for transitioning discrete properties such as `content-visibility` is not identical across browsers.

In browsers that cannot animate the content's visibility transition, the content may appear or disappear immediately.

The native disclosure behavior continues to work.

T'Pico does not include JavaScript animation fallbacks.

See [Accordion](Accordion) for more information.

## Dropdown Compatibility

Dropdowns use the native Popover API.

```html
<button type="button" popovertarget="example-dropdown">
	Options
</button>

<ul id="example-dropdown" popover>
	<li><a href="#settings">Settings</a></li>
	<li><a href="#help">Help</a></li>
</ul>
```

The Popover API manages the opening, closing, and top-layer behavior.

T'Pico uses CSS Anchor Positioning to place the dropdown relative to its trigger.

### Anchor Positioning

The dropdown implementation uses:

```css
position-area: block-end span-inline-end;
position-try-fallbacks: flip-block, flip-inline, flip-block flip-inline;
```

It also uses:

```css
min-inline-size: anchor-size(width);
```

These features allow T'Pico to:

- Position dropdowns relative to their triggers.
- Match the trigger's minimum width.
- Reposition dropdowns near viewport boundaries.

CSS Anchor Positioning became available across the latest major browser families during 2026.

Older browser versions may support the Popover API without supporting all of T'Pico's positioning rules.

### Behavior Without Anchor Positioning

If the browser supports popovers but lacks the required anchor positioning features, the dropdown may still open.

However, it may not appear in the intended position relative to its trigger.

Likewise, the automatic position-flipping rules may not work.

T'Pico does not include JavaScript positioning logic.

Applications requiring precise dropdown placement should test their supported browser versions.

See [Dropdown](Dropdown) for the expected HTML structure.

## Modal Compatibility

T'Pico's Modal component uses the native `<dialog>` element.

However, native dialog support alone is not sufficient for the documented HTML-only interactions.

### Declarative Dialog Commands

T'Pico opens dialogs using:

```html
<button
	type="button"
	command="show-modal"
	commandfor="example-modal"
>
	Open Modal
</button>
```

The Invoker Commands API allows the browser to open the dialog without JavaScript.

Closing uses commands such as:

```html
<button
	type="button"
	command="request-close"
	commandfor="example-modal"
>
	Close
</button>
```

Support for these declarative commands is newer than basic `<dialog>` support.

A browser that supports `<dialog>` but does not support `command` and `commandfor` will not automatically open the modal using this markup.

T'Pico does not provide a JavaScript fallback.

### The `closedby` Attribute

T'Pico also supports native dismissal configuration through the dialog's `closedby` attribute.

```html
<dialog id="example-modal" closedby="any">
	<article>
		<p>Modal content.</p>
	</article>
</dialog>
```

In supporting browsers, `closedby="any"` permits outside-click dismissal.

However, this attribute does not have universal support across the latest browser families.

As of November 2026:

| Browser | `closedby` Support |
|---|---|
| Chrome | Supported |
| Edge | Supported |
| Firefox | Supported |
| Safari | Not supported in stable releases |

Safari's lack of support means that outside-click dismissal cannot be assumed to work.

The dialog can still be opened and closed through supported native dialog commands.

T'Pico does not add JavaScript to reproduce unsupported light-dismissal behavior.

### Modal Transitions

T'Pico uses `@starting-style` and discrete transitions to animate the appearance and disappearance of dialogs.

```css
transition:
	display var(--t-pico-transition),
	opacity var(--t-pico-transition),
	overlay var(--t-pico-transition),
	transform var(--t-pico-transition);

transition-behavior: allow-discrete;
```

These features allow supporting browsers to keep the dialog visible while its closing animation completes.

However, Firefox does not currently provide the same complete `display` transition behavior as Chromium and Safari.

Consequently, a modal may close immediately in Firefox rather than displaying its full exit transition.

The underlying dialog interaction is unaffected.

See [Modal](Modal) for complete usage details.

## Offcanvas Compatibility

Offcanvas uses the same native dialog behavior as Modal.

It additionally relies on `:has()` to distinguish its HTML structure.

```css
:where(dialog:has(> aside)) {
	/* Offcanvas styling */
}
```

The panel's position is determined using CSS logical properties.

Its opening and closing animations use horizontal transforms.

### Browser Differences

Offcanvas shares the following requirements with Modal:

- Native dialog support.
- Declarative dialog commands.
- Optional `closedby` support for outside-click dismissal.
- Advanced CSS transitions for animated closing.

In browsers without complete discrete transition support, the Offcanvas panel may close abruptly.

This is an accepted limitation of T'Pico's CSS-only approach.

The panel does not require JavaScript animation or positioning fallbacks.

See [Offcanvas](Offcanvas) for more information.

## Form Control Differences

T'Pico styles native HTML form controls.

However, several controls have browser-specific interfaces.

Examples include:

- Date and time pickers.
- File inputs.
- Color pickers.
- Select menus.
- Range sliders.
- Progress indicators.
- Meters.

T'Pico customizes their appearance where browser styling APIs allow it.

### Date and Time Controls

The native date and time selection interfaces are provided by the browser and operating system.

T'Pico does not replace these interfaces with custom widgets.

Consequently, the appearance and interaction of a date input may differ between Chrome, Firefox, and Safari.

### Select Menus

T'Pico styles the outer `<select>` element and provides a custom chevron.

However, the appearance of the expanded options list remains partly browser-controlled.

The framework does not guarantee that native option menus will look identical across operating systems.

### Progress and Meter

T'Pico uses browser-specific pseudo-elements to style progress indicators and meters.

For example:

```css
:where(progress)::-webkit-progress-value {
	background-color: var(--t-pico-progress-color);
}

:where(progress)::-moz-progress-bar {
	background-color: var(--t-pico-progress-color);
}
```

Similar browser-specific selectors are used for meters.

These differences are intentional.

T'Pico uses the available browser interfaces rather than replacing the native elements with custom HTML and JavaScript.

Exact rendering may vary.

## Reduced Motion

T'Pico supports the `prefers-reduced-motion` media feature.

When reduced motion is requested, the framework minimizes CSS transitions and animations.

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

Some components also enable their optional animation only when the user has not requested reduced motion.

```css
@media (prefers-reduced-motion: no-preference) {
	/* Optional animation styles */
}
```

For example, the Loading component's spinner does not continuously rotate when reduced motion is requested.

T'Pico relies entirely on CSS media queries for this behavior.

## Forced-Colors Support

T'Pico includes targeted styling for forced-colors mode.

The framework uses:

```css
@media (forced-colors: active) {
	/* Forced-colors adjustments */
}
```

Dedicated adjustments are included for:

- Toolbar links and checkbox toggles.
- Nested sidebar navigation borders.

Other controls generally rely on the browser's native forced-color behavior and color substitutions.

The framework does not guarantee identical high-contrast rendering across browsers and operating systems.

Developers should test custom-styled controls, including checkboxes, radio buttons, switches, and icon-based elements, in the environments they intend to support.

See [Accessibility](Accessibility) for more information.

## Right-to-Left Layouts

T'Pico uses CSS logical properties throughout much of its implementation.

It also includes specific RTL adjustments for certain elements.

Examples include:

- Breadcrumb separators.
- Offcanvas positioning and transitions.
- Search and select indicators.
- Form validation icons.
- Indeterminate progress animations.

However, **complete right-to-left compatibility is not guaranteed**.

T'Pico is a complete rewrite of Pico CSS and does not attempt to preserve every RTL behavior from the original framework.

Applications supporting RTL languages should test the relevant components in their target browsers.

## Build Output and Browser Compatibility

T'Pico uses Lightning CSS to bundle and minify its distribution files.

The build process is defined in:

```text
scripts/build-css.mjs
```

The build uses Lightning CSS's `bundle()` function with minification enabled.

```js
const { code } = bundle({
	filename: source,
	minify: true
});
```

The current build script does not specify explicit browser targets.

It also does not include JavaScript polyfills.

### Important Distinction

Minification does not mean that a stylesheet will work in every browser.

The resulting distribution files still rely on the modern HTML and CSS capabilities used by T'Pico.

In particular, the build cannot provide missing browser support for native dialog commands, the Popover API, or other HTML interactions.

The framework's browser compatibility should therefore be evaluated based on its actual features rather than whether the stylesheet was successfully compiled.

## Testing Recommendations

Because T'Pico relies on modern browser functionality, cross-browser testing is an important part of development.

At a minimum, applications should test:

- [ ] Typography and general document layout.
- [ ] Light and dark themes.
- [ ] Forms and native control appearance.
- [ ] Checkbox, radio, and switch interactions.
- [ ] Dropdown opening, closing, and positioning.
- [ ] Accordion disclosure and transitions.
- [ ] Modal opening and closing.
- [ ] Modal dismissal using Escape and outside clicks.
- [ ] Offcanvas positioning and dismissal.
- [ ] Keyboard navigation and visible focus indicators.
- [ ] Reduced-motion behavior.
- [ ] Forced-colors rendering where available.
- [ ] Narrow mobile viewports.
- [ ] RTL layouts when required by the application.

Developers should pay particular attention to the browser features on which their applications depend.

For example, a website that does not use dropdowns or dialogs may have fewer compatibility considerations than an application that relies heavily on those components.

## Compatibility References

Browser support changes as browser vendors release new versions.

For up-to-date compatibility information, consult:

- [MDN Web Docs](https://developer.mozilla.org/) - HTML, CSS, and browser compatibility references.
- [Can I Use](https://caniuse.com/) - Browser support tables.
- [Web Platform Features](https://web-platform-dx.github.io/web-features-explorer/) - Browser interoperability and Baseline information.

Particularly relevant references include:

- [CSS Anchor Positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Anchor_positioning)
- [Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API)
- [HTML Dialog](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog)
- [Button Commands](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/button)
- [Discrete CSS Transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transition-behavior)
- [`::details-content`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::details-content)

T'Pico's source code remains the authoritative reference for the features the framework actually uses.

## Related Documentation

- [Getting Started](Getting-Started) - Install T'Pico and create your first page.
- [Accessibility](Accessibility) - Understand accessibility considerations.
- [Dropdown](Dropdown) - Learn about popovers and anchor positioning.
- [Accordion](Accordion) - Understand native disclosure behavior.
- [Modal](Modal) - Learn about dialog commands and dismissal.
- [Offcanvas](Offcanvas) - Explore native side panels and transitions.
- [Development](Development) - Review the framework's architecture and build process.
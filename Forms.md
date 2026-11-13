# Forms

T'Pico provides consistent styling for native HTML forms without requiring classes, utility attributes, or JavaScript.

The framework styles text fields, selects, textareas, checkboxes, radio buttons, switches, sliders, file inputs, and other native form controls.

Forms use the selected color palette and support light and dark color schemes.

T'Pico handles presentation. The browser remains responsible for native form interactions and constraint validation, while application code handles data processing and submission when necessary.

## Basic Form

A typical form consists of labels, form controls, and a submit button.

```html
<form action="/contact" method="post">
	<label for="name">Name</label>
	<input
		type="text"
		id="name"
		name="name"
		required
	>

	<label for="email">Email</label>
	<input
		type="email"
		id="email"
		name="email"
		required
	>

	<label for="message">Message</label>
	<textarea
		id="message"
		name="message"
		rows="5"
		required
	></textarea>

	<button type="submit">Send Message</button>
</form>
```

T'Pico automatically applies spacing, borders, colors, and focus styling to the form controls.

Text inputs, selects, textareas, and submit buttons occupy the available width by default.

The `action` and `method` attributes use native HTML submission behavior. This example requires an application endpoint at `/contact` to process the submitted data.

## Labels

The `<label>` element identifies a form control and provides its accessible name.

T'Pico styles labels using the document's text color and applies consistent spacing below them.

### Explicit Labels

The recommended approach is to associate a label with its control using `for` and `id`.

```html
<label for="username">Username</label>
<input type="text" id="username" name="username">
```

Clicking the label focuses the corresponding input.

### Implicit Labels

A label can also contain its associated control.

```html
<label>
	Username
	<input type="text" name="username">
</label>
```

T'Pico supports both approaches and provides appropriate spacing for controls nested inside labels.

### Required Fields

The native `required` attribute identifies a field that must be completed before submission.

```html
<label for="email">Email (required)</label>
<input type="email" id="email" name="email" required>
```

T'Pico does not automatically add an asterisk or other required-field indicator.

Developers should communicate required fields clearly in the form's labels or instructions.

## Text Inputs

The `<input>` element supports numerous input types, each with its own browser behavior.

T'Pico applies shared styling to the appropriate input types, including consistent borders, padding, width, and colors.

### Text

```html
<label for="first-name">First Name</label>
<input
	type="text"
	id="first-name"
	name="first_name"
	placeholder="Enter your first name"
>
```

The `placeholder` attribute provides a hint about the expected input.

It should not replace a visible label.

### Email

```html
<label for="contact-email">Email Address</label>
<input
	type="email"
	id="contact-email"
	name="email"
	autocomplete="email"
	required
>
```

The browser provides email-specific validation when the form is submitted.

### Password

```html
<label for="password">Password</label>
<input
	type="password"
	id="password"
	name="password"
	autocomplete="current-password"
	required
>
```

The browser masks the entered characters.

T'Pico does not introduce a custom password visibility button.

### Numbers

```html
<label for="quantity">Quantity</label>
<input
	type="number"
	id="quantity"
	name="quantity"
	min="1"
	max="100"
	step="1"
	value="1"
>
```

The `min`, `max`, and `step` attributes describe the permitted values.

Native browser validation remains responsible for enforcing these constraints during form submission.

### Other Input Types

T'Pico also supports ordinary HTML input types such as:

```html
<input type="tel" name="phone">
<input type="url" name="website">
<input type="hidden" name="source" value="website">
```

The hidden input participates in form submission without producing a visible control.

Whenever an input is visible and interactive, provide an appropriate accessible label.

## Search Inputs

The `search` input type is used for entering search terms.

```html
<label for="site-search">Search</label>
<input
	type="search"
	id="site-search"
	name="query"
	placeholder="Search documentation"
>
```

T'Pico gives search inputs a pill-shaped border and displays a search icon inside the control.

The icon is supplied by the framework through CSS.

No additional markup or icon library is necessary.

Search inputs retain their native browser behavior, including any built-in clear control provided by the browser.

For search forms that combine a field and button, T'Pico also supports grouped layouts through `role="search"`.

See [Group](Group) for the supported grouped-control markup.

## Textareas

The `<textarea>` element allows users to enter multiline text.

```html
<label for="description">Description</label>
<textarea
	id="description"
	name="description"
	rows="5"
	placeholder="Enter a description"
></textarea>
```

T'Pico gives textareas the same general colors, borders, and spacing as text inputs.

Textareas occupy the available width and can be resized vertically.

The `rows` attribute provides an initial height.

### Readonly Textarea

```html
<label for="generated-text">Generated Text</label>
<textarea id="generated-text" readonly>
This content cannot be edited.
</textarea>
```

A readonly textarea remains focusable and its value can be selected or copied.

T'Pico excludes readonly textareas from its normal active and focus styling rules.

## Select Menus

The `<select>` element allows users to choose from predefined options.

### Basic Select

```html
<label for="country">Country</label>
<select id="country" name="country">
	<option value="">Select a country</option>
	<option value="us">United States</option>
	<option value="ca">Canada</option>
	<option value="fr">France</option>
</select>
```

T'Pico applies consistent form-control styling and displays a chevron icon on ordinary single-selection controls.

The browser provides the native selection behavior.

### Option Groups

The `<optgroup>` element organizes related options.

```html
<label for="vegetable">Vegetable</label>
<select id="vegetable" name="vegetable">
	<optgroup label="Peppers">
		<option value="bell">Bell Pepper</option>
		<option value="jalapeno">Jalapeno</option>
		<option value="serrano">Serrano</option>
	</optgroup>
	<optgroup label="Other">
		<option value="eggplant">Eggplant</option>
		<option value="okra">Okra</option>
	</optgroup>
</select>
```

The `<optgroup>` labels help distinguish groups of related choices.

### Multiple Selection

Add the `multiple` attribute to allow more than one option to be selected.

```html
<label for="interests">Interests</label>
<select id="interests" name="interests" multiple size="4">
	<option value="html">HTML</option>
	<option value="css">CSS</option>
	<option value="javascript">JavaScript</option>
	<option value="accessibility">Accessibility</option>
</select>
```

T'Pico applies a selected-option background to checked options in multiple-selection controls.

Unlike ordinary single-selection menus, multiple-selection controls do not receive the decorative chevron.

Because selection interactions may differ by operating system, consider providing instructions when users are expected to select multiple items.

## Checkboxes

Checkboxes represent independent selections or boolean choices.

```html
<label>
	<input type="checkbox" name="newsletter">
	Subscribe to the newsletter
</label>
```

T'Pico replaces the default checkbox appearance with a custom control that uses the active palette.

When checked, the checkbox displays a checkmark.

The appearance is handled by CSS, while the browser manages the checked state.

### Multiple Checkboxes

Use a `<fieldset>` and `<legend>` to group related choices.

```html
<fieldset>
	<legend>Preferred Notifications</legend>

	<label>
		<input type="checkbox" name="notifications" value="email">
		Email
	</label>

	<label>
		<input type="checkbox" name="notifications" value="sms">
		Text Messages
	</label>

	<label>
		<input type="checkbox" name="notifications" value="push">
		Push Notifications
	</label>
</fieldset>
```

Each checkbox can be selected independently.

### Checked by Default

Use the native `checked` attribute to provide an initial checked state.

```html
<label>
	<input type="checkbox" name="updates" checked>
	Receive Updates
</label>
```

### Indeterminate Checkboxes

T'Pico also provides a visual style for the native indeterminate state.

Instead of a checkmark, the control displays a horizontal line.

The indeterminate state cannot be declared using a standard HTML attribute. It must be assigned through the checkbox's DOM property by application logic.

T'Pico supplies the visual styling once the state is active.

## Radio Buttons

Radio buttons represent mutually exclusive choices.

```html
<fieldset>
	<legend>Preferred Contact Method</legend>

	<label>
		<input type="radio" name="contact" value="email" checked>
		Email
	</label>

	<label>
		<input type="radio" name="contact" value="phone">
		Phone
	</label>

	<label>
		<input type="radio" name="contact" value="mail">
		Mail
	</label>
</fieldset>
```

Radio buttons sharing the same `name` form a selection group.

Selecting one radio button deselects the others in that group.

T'Pico uses a circular appearance and changes the border and center appearance when a radio button is selected.

Use `<fieldset>` and `<legend>` to provide an accessible name for the group.

## Switches

T'Pico includes a switch component based on the native checkbox element.

To display a checkbox as a switch, add `role="switch"`.

```html
<label>
	<input type="checkbox" role="switch" name="notifications">
	Enable Notifications
</label>
```

The switch uses a pill-shaped track and a circular thumb.

When checked, the thumb moves to the opposite side and the track uses the primary accent color.

### Checked Switch

```html
<label>
	<input type="checkbox" role="switch" name="dark-mode" checked>
	Enable Dark Mode
</label>
```

The `checked` attribute determines the initial state.

This example only demonstrates the appearance of a checked switch. Changing it does not automatically modify the website's theme.

### Switch Semantics

The `role="switch"` attribute communicates an on/off control to assistive technology.

T'Pico deliberately limits its switch styling to:

```css
input[type="checkbox"][role="switch"]
```

Radio buttons and other control types do not receive switch styling.

Because switches are native checkboxes, they retain native keyboard interaction and form participation.

Use a switch when the control represents an on/off setting. Use an ordinary checkbox when the control represents a general selection.

## Range Inputs

The `range` input type provides a slider for selecting a numeric value within a range.

```html
<label for="volume">Volume</label>
<input
	type="range"
	id="volume"
	name="volume"
	min="0"
	max="100"
	value="50"
>
```

T'Pico provides custom styling for the slider track and thumb.

The thumb uses a secondary color by default and changes to the primary accent during interaction.

When actively dragged, the thumb increases in size to provide additional visual feedback.

The `min`, `max`, `step`, and `value` attributes determine the permitted values.

T'Pico does not automatically display the selected numeric value or synchronize it with another element.

Applications that require a visible live value must implement that behavior separately.

## Date and Time Inputs

T'Pico supports the native HTML date and time input types.

These include:

| Type | Purpose |
|---|---|
| `date` | Calendar date |
| `datetime-local` | Local date and time |
| `month` | Month and year |
| `time` | Time |
| `week` | Week of the year |

### Date

```html
<label for="appointment-date">Appointment Date</label>
<input
	type="date"
	id="appointment-date"
	name="appointment_date"
>
```

### Date and Time

```html
<label for="appointment-time">Appointment Date and Time</label>
<input
	type="datetime-local"
	id="appointment-time"
	name="appointment_time"
>
```

### Time

```html
<label for="start-time">Start Time</label>
<input
	type="time"
	id="start-time"
	name="start_time"
>
```

T'Pico provides the shared form-control styling and allows these inputs to shrink appropriately within constrained layouts.

It otherwise relies on the browser's native date and time interfaces.

Picker appearance and availability may vary between browsers and operating systems.

T'Pico does not provide custom date-picker components or JavaScript replacements.

## Color Inputs

The native color input provides an interface for selecting a color.

```html
<label for="accent-color">Accent Color</label>
<input
	type="color"
	id="accent-color"
	name="accent_color"
	value="#0172ad"
>
```

T'Pico styles the input using its form-control foundation and adjusts the appearance of the native color swatch.

The color-picker interface itself remains browser-controlled.

Selecting a color does not automatically change the T'Pico palette. An application would need to use the selected value to update its own styles.

## File Inputs

The `file` input type allows users to select files from their device.

```html
<label for="attachment">Attachment</label>
<input
	type="file"
	id="attachment"
	name="attachment"
>
```

T'Pico gives the native file-selection button its secondary button appearance.

The input retains the browser's file-picker functionality.

### Accepting Specific File Types

Use `accept` to indicate preferred file types.

```html
<label for="profile-image">Profile Image</label>
<input
	type="file"
	id="profile-image"
	name="profile_image"
	accept="image/png,image/jpeg"
>
```

The `accept` attribute guides the browser's file picker but does not replace server-side file validation.

### Multiple Files

```html
<label for="documents">Documents</label>
<input
	type="file"
	id="documents"
	name="documents"
	multiple
>
```

The `multiple` attribute allows the user to select more than one file.

Applications must process uploaded files through an appropriate submission endpoint.

## Fieldsets and Legends

The `<fieldset>` element groups related form controls.

The `<legend>` element gives the group an accessible name.

```html
<fieldset>
	<legend>Shipping Address</legend>

	<label for="street">Street Address</label>
	<input type="text" id="street" name="street">

	<label for="city">City</label>
	<input type="text" id="city" name="city">

	<label for="postal-code">Postal Code</label>
	<input type="text" id="postal-code" name="postal_code">
</fieldset>
```

T'Pico removes the default fieldset border and applies vertical spacing.

The legend uses the framework's text color and label font weight.

This provides a semantic grouping without introducing a decorative box around every fieldset.

### Disabled Fieldsets

The `disabled` attribute can disable an entire group of form controls.

```html
<fieldset disabled>
	<legend>Billing Information</legend>

	<label for="billing-name">Name</label>
	<input type="text" id="billing-name" name="billing_name">

	<button type="submit">Save</button>
</fieldset>
```

The browser disables the applicable descendant controls.

T'Pico reduces the opacity of disabled inputs, selects, and textareas and applies disabled styling to buttons.

## Validation States

HTML provides native constraint validation through attributes such as:

- `required`
- `min` and `max`
- `minlength` and `maxlength`
- `pattern`
- `step`
- Appropriate input types, such as `email` and `url`

T'Pico preserves this browser behavior.

However, T'Pico's custom valid and invalid visual states are controlled by the `aria-invalid` attribute.

### Invalid State

Use `aria-invalid="true"` to indicate an invalid value.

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

T'Pico applies an invalid border color and, for supported text controls, an error icon.

The adjacent `<small>` element also receives the invalid text color.

### Valid State

Use `aria-invalid="false"` when a value has been successfully validated.

```html
<label for="valid-email">Email Address</label>
<input
	type="email"
	id="valid-email"
	name="email"
	value="user@example.com"
	aria-invalid="false"
	aria-describedby="email-success"
>
<small id="email-success">
	Email address accepted.
</small>
```

T'Pico applies a valid border color and, for supported text controls, a success icon.

The adjacent `<small>` element uses the valid text color.

### Helper Text

T'Pico also styles a `<small>` element immediately following an input, select, textarea, or fieldset.

```html
<label for="new-password">Password</label>
<input
	type="password"
	id="new-password"
	name="password"
	aria-describedby="password-help"
>
<small id="password-help">
	Use at least 12 characters.
</small>
```

Without a validation state, the helper text uses the muted text color.

The `aria-describedby` attribute associates the explanation with the input for assistive technology.

### Important Validation Distinctions

The following behaviors are worth understanding:

1. `required` enables native browser constraint validation, but does not automatically apply T'Pico's green or red validation styling.
2. `aria-invalid="true"` applies T'Pico's invalid styling but does not, by itself, prevent a form from being submitted.
3. `aria-invalid="false"` applies T'Pico's valid styling but does not prove that a field satisfies its HTML constraints.
4. T'Pico does not automatically add or remove `aria-invalid` in response to user input.
5. Validation icons are not displayed identically for every input type. Checkboxes, radios, date inputs, range inputs, and selects have different presentation rules.

Applications should update `aria-invalid` to reflect their actual validation results.

Avoid marking an untouched field as invalid before the user has had a reasonable opportunity to complete it.

## Disabled and Readonly Controls

T'Pico supports the native `disabled` and `readonly` attributes.

They are not interchangeable.

### Disabled

```html
<label for="disabled-field">Disabled Field</label>
<input
	type="text"
	id="disabled-field"
	value="Unavailable"
	disabled
>
```

Disabled controls cannot be edited or focused through ordinary keyboard navigation, and their values are not included in form submission.

T'Pico visually reduces their opacity.

### Readonly

```html
<label for="readonly-field">Readonly Field</label>
<input
	type="text"
	id="readonly-field"
	name="reference"
	value="ABC-123"
	readonly
>
```

Readonly controls cannot be edited, but generally remain focusable and can participate in form submission.

T'Pico excludes readonly text inputs and textareas from its normal active-state styling.

The `readonly` attribute is not supported by every type of form control.

### ARIA Disabled State

T'Pico also recognizes `aria-disabled="true"` on labels for visual presentation.

However, ARIA does not automatically disable a form control.

When an input should actually be disabled, use the native `disabled` attribute.

## Customizing Forms

T'Pico exposes CSS custom properties for form controls.

Common variables include:

| Variable | Purpose |
|---|---|
| `--t-pico-form-element-spacing-horizontal` | Horizontal padding |
| `--t-pico-form-element-spacing-vertical` | Vertical padding |
| `--t-pico-form-element-background-color` | Control background |
| `--t-pico-form-element-border-color` | Control border |
| `--t-pico-form-element-color` | Control text |
| `--t-pico-form-element-active-background-color` | Active background |
| `--t-pico-form-element-active-border-color` | Active border |
| `--t-pico-form-element-focus-color` | Focus indicator |
| `--t-pico-form-element-disabled-opacity` | Disabled opacity |
| `--t-pico-form-element-valid-border-color` | Valid border |
| `--t-pico-form-element-invalid-border-color` | Invalid border |

### Changing Form Spacing

The form spacing variables are declared globally.

```css
:root {
	--t-pico-form-element-spacing-horizontal: 1.25rem;
	--t-pico-form-element-spacing-vertical: 0.5rem;
}
```

This changes the padding of text inputs, selects, textareas, and other controls that use these variables.

### Changing Control Colors

Many form color variables are declared directly on `input`, `select`, and `textarea`.

Override them on those elements rather than only on `:root`.

```css
:where(input, select, textarea) {
	--t-pico-form-element-background-color: light-dark(
		oklch(98% 0.005 250),
		oklch(22% 0.01 250)
	);
	--t-pico-form-element-border-color: light-dark(
		oklch(80% 0.01 250),
		oklch(40% 0.01 250)
	);
}
```

These overrides should be placed in an application stylesheet loaded after T'Pico.

### Customizing Switches

Switches have their own color variables.

```css
input[type="checkbox"][role="switch"] {
	--t-pico-switch-background-color: var(--t-pico-slate-350);
	--t-pico-switch-checked-background-color: var(--t-pico-primary-background);
}
```

See [CSS Variables](CSS-Variables) for a broader explanation of customization and cascade layers.

## Accessibility Considerations

T'Pico's form styling is designed around native HTML semantics.

When building forms:

- Associate every visible form control with an accessible label.
- Use `<fieldset>` and `<legend>` for groups of related checkboxes and radio buttons.
- Use the native `required` attribute for required fields.
- Communicate errors through readable text, not color or icons alone.
- Associate helper text and error messages using `aria-describedby`.
- Use `aria-invalid` only when it accurately reflects the control's validation state.
- Prefer native `disabled` and `readonly` attributes over visual approximations.
- Ensure keyboard users can identify the currently focused control.
- Keep touch targets sufficiently large and labels easy to activate.
- Verify custom colors in both light and dark themes.

T'Pico provides the visual foundation, but accessible validation, error handling, and application behavior remain the developer's responsibility.

## Browser Considerations

T'Pico targets modern browsers and uses native form behavior wherever possible.

Some controls, including date pickers, color pickers, file selectors, and multiple-selection menus, may have browser-specific appearances.

The framework also includes limited right-to-left adjustments for elements such as search inputs, select chevrons, and validation icons. Complete RTL compatibility is not guaranteed.

T'Pico does not include JavaScript replacements for unsupported native controls.

## Source Files

The form implementation is organized under `src/elements/form/`.

| File | Responsibility |
|---|---|
| `form.css` | Shared control styling, variables, spacing, and focus states |
| `input.css` | General input sizing |
| `label.css` | Labels and label-control relationships |
| `fieldset.css` | Fieldsets and legends |
| `select.css` | Select menus and chevron styling |
| `textarea.css` | Multiline text controls |
| `checkbox.css` | Checkboxes and indeterminate states |
| `radio.css` | Radio buttons |
| `search.css` | Search input appearance |
| `range.css` | Sliders and thumb styling |
| `date.css` | Date and time input adjustments |
| `color.css` | Native color swatches |
| `file.css` | File input presentation |
| `validation.css` | Validation colors, indicators, and helper text |
| `icons.css` | CSS-based form icons |

The switch component is defined separately in:

```text
src/components/switch.css
```

Button styling is defined in:

```text
src/elements/button.css
```

These files are combined into T'Pico's distribution stylesheets during the build process.
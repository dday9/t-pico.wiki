# Content

T'Pico provides consistent styling for native HTML elements used to present structured content, media, quotations, code, and other information.

Like the rest of the framework, these elements are styled automatically without requiring additional classes or framework-specific attributes.

T'Pico follows many of Pico CSS's original styling conventions while incorporating modern CSS and native browser capabilities.

## Tables

The `<table>` element represents information organized into rows and columns.

T'Pico provides consistent cell padding, borders, colors, and typography for native HTML tables.

### Basic Table

```html
<table>
	<thead>
		<tr>
			<th scope="col">Product</th>
			<th scope="col">Price</th>
			<th scope="col">Availability</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>Apples</td>
			<td>$2.50</td>
			<td>In Stock</td>
		</tr>
		<tr>
			<td>Oranges</td>
			<td>$3.00</td>
			<td>In Stock</td>
		</tr>
		<tr>
			<td>Bananas</td>
			<td>$1.75</td>
			<td>Out of Stock</td>
		</tr>
	</tbody>
</table>
```

The framework automatically applies:

- Consistent cell spacing.
- Horizontal borders between rows.
- Appropriate text and background colors.
- Distinct styling for table headers.
- Light and dark theme support.

Tables use the available width of their containing element.

### Table Captions

Use `<caption>` to provide a descriptive title for a table.

```html
<table>
	<caption>Monthly Sales Report</caption>
	<thead>
		<tr>
			<th scope="col">Month</th>
			<th scope="col">Sales</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>January</td>
			<td>$1,500</td>
		</tr>
		<tr>
			<td>February</td>
			<td>$1,850</td>
		</tr>
	</tbody>
</table>
```

Captions help users understand the table's purpose, particularly when navigating with assistive technology.

### Table Headers

Use `<th>` for header cells and `<td>` for ordinary data cells.

The `scope` attribute can clarify the relationship between headers and data cells.

```html
<table>
	<tbody>
		<tr>
			<th scope="row">Name</th>
			<td>Jane Doe</td>
		</tr>
		<tr>
			<th scope="row">Department</th>
			<td>Engineering</td>
		</tr>
		<tr>
			<th scope="row">Location</th>
			<td>Louisiana</td>
		</tr>
	</tbody>
</table>
```

For more complex tables, `colspan`, `rowspan`, and explicit header associations can be used as needed.

### Table Footers

The `<tfoot>` element identifies summary rows.

```html
<table>
	<thead>
		<tr>
			<th scope="col">Item</th>
			<th scope="col">Amount</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>Subtotal</td>
			<td>$100.00</td>
		</tr>
		<tr>
			<td>Tax</td>
			<td>$8.00</td>
		</tr>
	</tbody>
	<tfoot>
		<tr>
			<th scope="row">Total</th>
			<td>$108.00</td>
		</tr>
	</tfoot>
</table>
```

T'Pico provides distinct styling for table footer cells, helping distinguish totals and summary information.

### Responsive Considerations

Tables can become difficult to read on narrow screens, particularly when they contain many columns.

T'Pico does not automatically transform tables into cards or other layouts because doing so can interfere with their semantic relationships.

For wide tables, developers may provide a horizontally scrollable container using application-specific CSS.

Avoid using tables for general page layout. Use them only for genuinely tabular information.

## Code

T'Pico provides styling for several native elements associated with computer code and technical content.

These elements use a monospace font and appropriate background and text colors.

### Inline Code

Use `<code>` for short fragments of computer code, filenames, commands, and similar technical text.

```html
<p>
	Add the <code>aria-current="page"</code> attribute
	to identify the current navigation link.
</p>
```

T'Pico applies a distinct background, text color, and padding to inline code.

### Code Blocks

For multiline code, place `<code>` inside `<pre>`.

```html
<pre><code>function greet(name) {
	return `Hello, ${name}!`;
}</code></pre>
```

The `<pre>` element preserves whitespace and line breaks.

T'Pico provides block-level styling and horizontal overflow handling for longer code examples.

For HTML examples, reserved characters must be escaped:

```html
<pre><code>&lt;button type="button"&gt;
	Click Me
&lt;/button&gt;</code></pre>
```

T'Pico does not include syntax highlighting. Applications that require language-specific coloring must provide that functionality separately.

### Keyboard Input

Use `<kbd>` to represent user input, particularly keyboard commands.

```html
<p>
	Press <kbd>Ctrl</kbd> + <kbd>S</kbd>
	to save your changes.
</p>
```

T'Pico gives keyboard input a distinct appearance from ordinary inline code.

The element communicates that the content represents input provided by a user.

### Sample Output

Use `<samp>` to represent output produced by a program or computer system.

```html
<p>
	The command returned:
	<samp>Operation completed successfully.</samp>
</p>
```

For longer output:

```html
<pre><samp>Starting application...
Connecting to database...
Connection successful.</samp></pre>
```

T'Pico provides monospace styling consistent with its other code-related elements.

### Variables

Use `<var>` for variable names in mathematical expressions, programming contexts, or technical documentation.

```html
<p>
	The area of a rectangle is
	<var>length</var> multiplied by <var>width</var>.
</p>
```

The `<var>` element communicates the meaning of the text rather than simply changing its appearance.

Use `<code>` for literal source code and `<var>` when the content represents a variable.

## Blockquotes

The `<blockquote>` element identifies a quotation taken from another source.

T'Pico provides a distinct visual treatment using spacing and a border along the beginning of the quotation.

### Basic Blockquote

```html
<blockquote>
	<p>
		The sun has found its home in the western sky.
		It is Saturday night in Death Valley
	</p>
</blockquote>
```

The quotation is visually distinguished from surrounding content without requiring a class.

### Attribution

An attribution can be provided using a `<footer>` element.

```html
<blockquote>
	<p>
		Semantic HTML provides a strong foundation
		for accessible web development.
	</p>
	<footer>
		From <cite>A Guide to Semantic HTML</cite>
	</footer>
</blockquote>
```

T'Pico uses smaller, muted styling for attribution content.

The `<cite>` element identifies the title of a referenced work.

For attribution to a person, ordinary text is appropriate.

### Source URLs

The `cite` attribute can identify the URL of the quoted source.

```html
<blockquote cite="https://example.com/article">
	<p>
		This quotation originated from another document.
	</p>
</blockquote>
```

The `cite` attribute provides source information but does not automatically create a visible hyperlink.

If readers should be able to visit the source, include a visible anchor.

## Images

T'Pico styles native `<img>` elements to work naturally within the document layout.

Images are constrained to their available container width while preserving their proportions.

### Basic Image

```html
<img
	src="/images/landscape.jpg"
	alt="Landscape overlooking a Louisiana bayou"
>
```

The browser determines the image's intrinsic dimensions, while T'Pico provides responsive styling.

### Image Dimensions

When possible, provide the intrinsic image dimensions.

```html
<img
	src="/images/landscape.jpg"
	alt="Landscape overlooking a Louisiana bayou"
	width="1200"
	height="800"
>
```

The `width` and `height` attributes help browsers reserve appropriate space before an image finishes loading.

T'Pico's responsive styling allows the image to fit within narrower containers.

### Alternative Text

The `alt` attribute communicates an image's purpose or meaning to users who cannot see it.

For meaningful images, provide a concise description.

```html
<img
	src="/images/greenhouse.jpg"
	alt="Greenhouse with a gable roof and transparent panels"
>
```

Decorative images that do not communicate meaningful content should generally use an empty alternative text value.

```html
<img src="/images/decorative-border.svg" alt="">
```

CSS cannot determine whether an image is informative or decorative. This remains the developer's responsibility.

## Figures and Captions

The `<figure>` element represents self-contained content that may be accompanied by a caption.

Figures are commonly used for images, diagrams, illustrations, and code examples.

### Image with a Caption

```html
<figure>
	<img
		src="/images/bayou.jpg"
		alt="Cypress trees growing along a Louisiana bayou"
	>
	<figcaption>
		A Louisiana bayou surrounded by cypress trees.
	</figcaption>
</figure>
```

T'Pico provides consistent figure spacing and styles the caption as supplementary content.

### Figures Are Not Limited to Images

The `<figure>` element can also contain code examples.

```html
<figure>
	<pre><code>const message = "Hello, T'Pico!";</code></pre>
	<figcaption>
		Example JavaScript variable declaration.
	</figcaption>
</figure>
```

Use `<figure>` when the content forms a self-contained unit that benefits from an associated caption.

Do not use it simply as a generic styling container.

## Horizontal Rules

The `<hr>` element represents a thematic break between sections of content.

T'Pico styles horizontal rules using the framework's border colors and spacing.

```html
<p>
	This section discusses the framework's design goals.
</p>

<hr>

<p>
	This section introduces a separate topic.
</p>
```

Use `<hr>` when there is a meaningful change in topic or context.

For purely decorative separators, application-specific CSS may be more appropriate.

The element does not require a closing tag.

## Addresses

The `<address>` element represents contact information associated with its nearest relevant article or document.

```html
<address>
	<p>
		Example Organization
	</p>
	<p>
		Paroisse de Lafourche, Louisiana
	</p>
	<p>
		<a href="mailto:user@email.com">
			user@email.com
		</a>
	</p>
</address>
```

T'Pico provides styling consistent with the framework's typography.

The `<address>` element may contain email addresses, telephone numbers, mailing addresses, and other relevant contact information.

It should not be used merely because a piece of text contains a geographical address.

For example, mentioning the location of a historical event does not necessarily make `<address>` appropriate.

## Progress Indicators

The `<progress>` element represents the completion progress of a task.

T'Pico styles native progress indicators using the selected color palette and the current light or dark theme.

### Determinate Progress

When progress can be measured, provide `value` and `max` attributes.

```html
<label for="upload-progress">File Upload</label>
<progress id="upload-progress" value="65" max="100"></progress>
```

This indicates that the task is 65% complete.

The browser exposes the progress value through the native element's accessibility semantics.

### Indeterminate Progress

When the amount of completed work is unknown, omit the `value` attribute.

```html
<label for="loading-progress">Loading Content</label>
<progress id="loading-progress"></progress>
```

The browser presents an indeterminate progress state.

The visual appearance may differ between browsers because it relies on their native rendering behavior and supported styling capabilities.

### Updating Progress

CSS controls the presentation of the progress indicator, but it does not calculate the completion of a task.

Applications must update the `value` attribute when the underlying task progresses.

Avoid using progress indicators for values that do not represent task completion. For measurements, use `<meter>` instead.

## Meters

The `<meter>` element represents a scalar measurement within a known range.

Unlike `<progress>`, it does not describe the completion of a task.

T'Pico includes custom meter styling designed to visually distinguish favorable, intermediate, and unfavorable ranges where supported by the browser.

### Basic Meter

```html
<label for="storage-usage">Storage Usage</label>
<meter id="storage-usage" value="40" min="0" max="100"></meter>
```

This represents a measurement of 40 within a range of 0 to 100.

### Defining Measurement Ranges

The `<meter>` element supports several attributes:

| Attribute | Purpose |
|---|---|
| `value` | Current measurement |
| `min` | Minimum permitted value |
| `max` | Maximum permitted value |
| `low` | Upper boundary of the low range |
| `high` | Lower boundary of the high range |
| `optimum` | Preferred measurement |

For example, a battery indicator:

```html
<label for="battery-level">Battery Level</label>
<meter
	id="battery-level"
	value="80"
	min="0"
	max="100"
	low="20"
	high="60"
	optimum="100"
></meter>
```

Here, higher values are preferable.

The browser uses the declared ranges to determine whether the current measurement is optimal, suboptimal, or unfavorable.

T'Pico's meter implementation uses green, amber, and red styling to communicate those states where supported.

### Progress vs. Meter

Although `<progress>` and `<meter>` may look similar, they communicate different meanings.

| Element | Use Case |
|---|---|
| `<progress>` | Upload completion, download progress, processing tasks |
| `<meter>` | Battery level, storage usage, temperature, ratings |

Use the element that accurately describes the underlying information.

### Browser Differences

Native meters expose browser-specific styling interfaces.

T'Pico uses these interfaces to provide a consistent appearance where possible, but exact rendering may differ between browsers.

Do not rely on color alone to communicate whether a measurement is favorable or unfavorable.

When the measurement's interpretation is important, provide an accompanying textual explanation.

## Output

The `<output>` element represents the result of a calculation or user action.

```html
<form>
	<label for="quantity">Quantity</label>
	<input
		type="number"
		id="quantity"
		name="quantity"
		value="2"
		min="1"
	>

	<p>
		Total: <output name="total" for="quantity">$20.00</output>
	</p>
</form>
```

T'Pico uses a monospace presentation for output values, keeping them visually consistent with technical and computed information.

The `for` attribute identifies the controls associated with the result.

However, the `<output>` element does not automatically perform calculations.

In the example above, `$20.00` is an initial value. Application logic is required to update it when the quantity changes.

This distinction follows T'Pico's philosophy of separating HTML semantics, CSS presentation, and application behavior.

## Customizing Content Elements

T'Pico exposes CSS custom properties for customizing many of these elements.

For example, table colors and borders can be adjusted through the corresponding table variables.

```css
table {
	--t-pico-table-border-color: var(--t-pico-muted-border-color);
}
```

Code-related elements also expose color variables.

```css
code {
	--t-pico-code-background-color: var(--t-pico-muted-border-color);
}
```

These examples demonstrate component-level customization.

The full set of available variables depends on the element. Consult the corresponding source file for the actual property definitions and defaults.

Application-specific CSS should generally be placed in a separate stylesheet loaded after T'Pico.

For additional information, see [CSS Variables](CSS-Variables).

## Accessibility Considerations

T'Pico uses native HTML elements to preserve meaningful document structure and accessibility information.

When using these elements:

- Use tables for tabular information, not page layout.
- Provide meaningful captions and headers for complex tables.
- Use `<code>`, `<kbd>`, `<samp>`, and `<var>` according to their intended meanings.
- Provide descriptive alternative text for meaningful images.
- Use `<figure>` and `<figcaption>` when content benefits from a caption.
- Use `<blockquote>` for genuine quotations.
- Associate progress and meter elements with meaningful labels.
- Distinguish task completion from scalar measurements.
- Do not rely on color alone to communicate status.
- Ensure dynamically updated values remain understandable to assistive technology.

Native elements provide useful accessibility semantics, but application developers remain responsible for accessible content and interactions.

## Source Files

T'Pico separates content styling into individual CSS modules.

Relevant files include:

- `src/elements/table.css` - Tables, headers, cells, and footers.
- `src/elements/code.css` - Code, keyboard input, samples, and preformatted text.
- `src/elements/var.css` - Variable text.
- `src/elements/blockquote.css` - Quotations and attribution.
- `src/elements/image.css` - Responsive image styling.
- `src/elements/figure.css` - Figures and captions.
- `src/elements/hr.css` - Thematic breaks.
- `src/elements/address.css` - Contact information.
- `src/elements/progress.css` - Task progress.
- `src/elements/meter.css` - Scalar measurements.
- `src/elements/output.css` - Calculated results and output values.

These modules are combined into the final distribution stylesheets during the build process.
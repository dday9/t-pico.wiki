# Typography

T'Pico provides consistent typography for native HTML elements without requiring classes or additional styling.

The framework follows Pico CSS's typography conventions while using modern CSS, responsive font sizing, and customizable design tokens.

Headings, paragraphs, inline text, and lists are styled automatically based on their HTML elements.

## Base Typography

T'Pico uses a system font stack by default, allowing text to use fonts that are familiar to the user's operating system.

The primary typography variables are:

| Variable | Default |
|---|---|
| `--t-pico-font-family` | System sans-serif font stack |
| `--t-pico-font-size` | Responsive percentage |
| `--t-pico-font-weight` | `400` |
| `--t-pico-line-height` | `1.5` |
| `--t-pico-typography-spacing-vertical` | `1rem` |

The default font size adjusts according to the viewport width, following Pico's responsive typography approach.

| Minimum viewport width | Root font size |
|---|---|
| Below 576px | 100% |
| 576px | 106.25% |
| 768px | 112.5% |
| 1024px | 118.75% |
| 1280px | 125% |
| 1536px | 131.25% |

These percentages are relative to the browser's default font size.

Using relative units allows typography to respond to browser font-size preferences.

## Headings

T'Pico styles all six native heading elements, from `<h1>` through `<h6>`.

```html
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

Each heading has its own font size, line height, and color, with appropriate values for light and dark themes.

| Element | Font size | Line height |
|---|---|---|
| `<h1>` | `2rem` | `1.125` |
| `<h2>` | `1.75rem` | `1.15` |
| `<h3>` | `1.5rem` | `1.175` |
| `<h4>` | `1.25rem` | `1.2` |
| `<h5>` | `1.125rem` | `1.225` |
| `<h6>` | `1rem` | `1.25` |

All headings use a font weight of `700` by default.

### Heading Hierarchy

Headings should be selected according to the structure of the document, rather than their visual appearance.

For example:

```html
<main>
	<h1>Documentation</h1>

	<section>
		<h2>Getting Started</h2>
		<p>Introduction to the framework.</p>

		<section>
			<h3>Installation</h3>
			<p>Instructions for installing the framework.</p>
		</section>
	</section>

	<section>
		<h2>Components</h2>
		<p>Available components and their usage.</p>
	</section>
</main>
```

This establishes a meaningful document hierarchy for users and assistive technologies.

Avoid choosing a heading level solely because you prefer its font size.

### Heading Spacing

T'Pico automatically provides vertical spacing between headings and surrounding content.

Headings that follow certain block-level elements also receive additional space above them, helping distinguish sections of content.

This spacing is handled by the framework and does not require manually inserting line breaks or empty elements.

## Heading Groups

The `<hgroup>` element groups a heading with related introductory content, such as a subtitle or tagline.

```html
<hgroup>
	<h1>Welcome to T'Pico</h1>
	<p>A modern, classless CSS framework.</p>
</hgroup>
```

T'Pico removes the individual bottom margins of the group's direct children and provides spacing after the group itself.

The final child, when it is not the first child, receives muted text styling and a regular font size.

This makes `<hgroup>` useful for page titles accompanied by short descriptions.

Use `<hgroup>` when the content forms a heading and its associated subtitle, rather than as a general-purpose container.

## Paragraphs

The `<p>` element is used for ordinary blocks of text.

```html
<p>
	T'Pico styles semantic HTML automatically, allowing
	developers to focus on content and structure.
</p>

<p>
	Paragraphs receive consistent spacing without
	requiring additional classes or CSS.
</p>
```

Paragraphs inherit the document's font family and use the framework's standard text color and weight.

T'Pico provides bottom spacing through `--t-pico-typography-spacing-vertical`.

Avoid using multiple `<br>` elements to separate paragraphs. Use separate `<p>` elements instead.

## Inline Text

T'Pico supports the standard HTML elements used to convey emphasis, importance, annotations, and other inline meanings.

### Strong Importance and Bold Text

Use `<strong>` to indicate strong importance and `<b>` to draw attention to text without implying additional importance.

```html
<p>
	<strong>Important:</strong> Save your changes before leaving.
</p>

<p>
	This article introduces the <b>T'Pico framework</b>.
</p>
```

Both elements are displayed with a heavier font weight, but their semantic meanings are different.

Prefer `<strong>` when the importance of the text is meaningful.

### Emphasis and Italic Text

Use `<em>` for stress emphasis, `<i>` for text that is set apart from surrounding prose, and `<cite>` for titles of creative works.

```html
<p>
	You <em>must</em> complete the required fields.
</p>

<p>
	The French phrase <i>laissez les bons temps rouler</i>
	is associated with Louisiana culture.
</p>

<p>
	One of the books discussed was
	<cite>The Adventures of Huckleberry Finn</cite>.
</p>
```

T'Pico presents these elements in italic text.

Although their visual appearance is similar, their HTML meanings should guide their use.

### Small Text

The `<small>` element represents side comments and small print.

```html
<p>
	Your subscription renews automatically.
</p>

<small>
	Additional terms and conditions may apply.
</small>
```

It is useful for disclaimers, legal notices, and supplementary text.

Do not use `<small>` simply to reduce the font size of ordinary content that has no small-print meaning.

### Highlighted Text

The `<mark>` element identifies text that is highlighted or relevant in a particular context.

```html
<p>
	Search results for T'Pico:
	<mark>Modern CSS</mark> without utility classes.
</p>
```

T'Pico applies a highlighted background and contrasting text color.

The colors adapt to light and dark themes.

Use `<mark>` to communicate contextual relevance rather than general emphasis.

### Inserted and Deleted Text

The `<ins>` and `<del>` elements represent additions and removals.

```html
<p>
	The original price was <del>$50.00</del>.
	The updated price is <ins>$40.00</ins>.
</p>
```

T'Pico uses distinct colors for inserted and deleted content.

Deleted content retains its strikethrough appearance, while inserted content does not receive an underline by default.

These elements can also include `datetime` attributes to describe when a change occurred.

```html
<p>
	The meeting was moved from
	<del datetime="2026-11-10">$50 registration</del>
	to
	<ins datetime="2026-11-13">$40 registration</ins>.
</p>
```

Use these elements when the addition or deletion has meaning, rather than merely as decorative text styling.

### Abbreviations

Use `<abbr>` to identify abbreviations or acronyms.

```html
<p>
	T'Pico uses <abbr title="Cascading Style Sheets">CSS</abbr>
	to style semantic HTML.
</p>
```

When the `title` attribute is present, T'Pico displays a dotted underline and a help cursor.

However, the `title` attribute should not be the only way important information is communicated.

For better accessibility, consider writing the full term at its first occurrence:

```html
<p>
	Cascading Style Sheets (CSS) control the appearance
	of HTML documents.
</p>
```

### Subscript and Superscript

The `<sub>` and `<sup>` elements represent subscript and superscript text.

```html
<p>
	The chemical formula for water is H<sub>2</sub>O.
</p>

<p>
	Einstein's equation is E = mc<sup>2</sup>.
</p>
```

T'Pico reduces the font size and adjusts the vertical position of these elements.

Use them when their positioning contributes to the meaning of the content.

## Lists

T'Pico provides styling for unordered lists, ordered lists, and description lists.

### Unordered Lists

Use `<ul>` when the order of items is not significant.

```html
<ul>
	<li>Semantic HTML</li>
	<li>Modern CSS</li>
	<li>Light and dark themes</li>
	<li>Native browser components</li>
</ul>
```

T'Pico uses square markers for unordered list items and applies consistent vertical spacing.

### Ordered Lists

Use `<ol>` when the sequence of items matters.

```html
<ol>
	<li>Download T'Pico.</li>
	<li>Include the stylesheet.</li>
	<li>Write semantic HTML.</li>
	<li>Customize the appearance if needed.</li>
</ol>
```

The browser provides the ordered markers, while T'Pico handles spacing and typography.

Native HTML attributes such as `start`, `reversed`, and `type` can be used when appropriate.

For example:

```html
<ol start="5">
	<li>Fifth step</li>
	<li>Sixth step</li>
	<li>Seventh step</li>
</ol>
```

### Nested Lists

Lists can be nested when an item contains a subordinate group of items.

```html
<ul>
	<li>
		Elements
		<ul>
			<li>Typography</li>
			<li>Forms</li>
			<li>Tables</li>
		</ul>
	</li>
	<li>
		Components
		<ul>
			<li>Accordion</li>
			<li>Dropdown</li>
			<li>Modal</li>
		</ul>
	</li>
</ul>
```

T'Pico applies adjusted spacing to nested lists to keep the hierarchy compact.

Avoid creating deeply nested lists when a simpler document structure would be easier to understand.

### Description Lists

The `<dl>` element associates terms with descriptions.

```html
<dl>
	<dt>HTML</dt>
	<dd>Defines the structure and meaning of content.</dd>

	<dt>CSS</dt>
	<dd>Controls the visual presentation of content.</dd>

	<dt>JavaScript</dt>
	<dd>Provides additional application behavior.</dd>
</dl>
```

Unlike `<ul>` and `<ol>`, description lists do not use list markers.

They are appropriate for glossaries, terminology, metadata, and other term-description relationships.

A term can have multiple descriptions, and multiple terms can share a description.

For example:

```html
<dl>
	<dt>T'Pico</dt>
	<dd>A modern CSS framework.</dd>
	<dd>An independent fork of Pico CSS.</dd>
</dl>
```

T'Pico preserves the native term-description structure without requiring a grid or additional classes.

## Customizing Typography

T'Pico exposes typography settings through CSS custom properties.

For example, to change the document font family and line height:

```css
:root {
	--t-pico-font-family: Arial, Helvetica, sans-serif;
	--t-pico-line-height: 1.6;
}
```

To customize an individual heading, target that element:

```css
h1 {
	--t-pico-font-size: 2.25rem;
	--t-pico-font-weight: 700;
}
```

Heading typography variables are defined locally on the headings, so targeting the corresponding element is preferable to changing the root variables when only heading styling should change.

You can also change the spacing used between text elements:

```css
:root {
	--t-pico-typography-spacing-vertical: 1.25rem;
}
```

These overrides should be placed in a separate stylesheet loaded after T'Pico.

For a more complete explanation of customization, see [CSS Variables](CSS-Variables).

## Accessibility Considerations

Typography influences how easily users can read and understand a website.

When using T'Pico, follow these principles:

- Use heading levels to express document hierarchy rather than visual size.
- Maintain readable text sizes and appropriate line spacing.
- Use semantic elements such as `<strong>` and `<em>` according to their meanings.
- Avoid using color or font styling as the only way to communicate important information.
- Ensure that custom typography remains readable when users zoom or increase their browser's font size.
- Prefer native lists for collections of related items.
- Avoid relying solely on `title` attributes to explain abbreviations.

T'Pico provides a consistent visual foundation, but accessible typography also depends on the content and structure of the application.

## Source Files

T'Pico's typography implementation is divided into small, maintainable CSS files.

The primary source files are:

- `src/core/root.css` - Global font settings and responsive font sizing.
- `src/core/typography.css` - Shared heading styles, spacing, and text selection.
- `src/elements/h1.css` through `h6.css` - Individual heading styles.
- `src/elements/hgroup.css` - Heading groups.
- `src/elements/p.css` - Paragraphs.
- `src/elements/bold.css` - Strong and bold text.
- `src/elements/italics.css` - Emphasis, italics, and citations.
- `src/elements/small.css` - Small text.
- `src/elements/mark.css` - Highlighted text.
- `src/elements/ins.css` and `del.css` - Inserted and deleted content.
- `src/elements/abbr.css` - Abbreviations.
- `src/elements/sub.css` and `sup.css` - Subscript and superscript.
- `src/elements/ul.css`, `ol.css`, `dl.css`, and `lists.css` - List styling.

These files are combined into the final T'Pico distributions during the build process.
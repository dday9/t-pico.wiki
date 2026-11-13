# Card

T'Pico provides a card component using the native HTML `<article>` element.

Cards are useful for presenting self-contained content, such as blog posts, announcements, product descriptions, and other independent sections of a document.

T'Pico automatically styles `<article>` elements with a background, rounded corners, box shadow, and consistent spacing.

Optional `<header>` and `<footer>` elements provide additional structure without requiring classes or framework-specific attributes.

## Basic Card

The simplest card consists of an `<article>` containing ordinary HTML content.

```html
<article>
	<h2>Welcome to T'Pico</h2>
	<p>
		T'Pico is a modern, classless CSS framework
		designed for semantic HTML.
	</p>
</article>
```

T'Pico automatically applies:

- A background appropriate for the active color scheme.
- Rounded corners.
- A subtle box shadow.
- Internal padding.
- Spacing below the card.

No additional attributes or CSS are necessary.

### Article Semantics

The `<article>` element represents a self-contained composition that can reasonably stand on its own.

Examples include:

- Blog posts and news articles.
- Product descriptions.
- User-submitted comments.
- Announcements.
- Independently meaningful content summaries.

T'Pico uses this native element as its card component because its semantic purpose aligns with many common card use cases.

However, not every visually separated section of a page should be an article.

For general-purpose containers that do not represent independent content, use an appropriate element and application-specific CSS instead.

## Cards with Headers

An `<article>` can contain a `<header>` to introduce its content.

```html
<article>
	<header>
		<h2>Getting Started</h2>
		<p>Everything you need to begin using T'Pico.</p>
	</header>

	<p>
		Download the stylesheet, include it in your
		HTML document, and start writing semantic HTML.
	</p>
</article>
```

T'Pico styles a direct-child header with:

- A subtly contrasting background.
- A bottom border separating it from the content.
- Padding consistent with the card's spacing.
- Rounded top corners.

The header extends to the card's horizontal edges while the main content retains the card's internal padding.

### Header Content

Headers can contain headings, paragraphs, metadata, or other appropriate introductory content.

For example:

```html
<article>
	<header>
		<h2>Framework Update</h2>
		<small>Published November 13, 2026</small>
	</header>

	<p>
		The latest update introduces several
		improvements to the framework.
	</p>
</article>
```

The header does not require a specific heading level.

Choose the heading level according to the surrounding document hierarchy.

## Cards with Footers

An `<article>` can also contain a `<footer>` for supplementary information.

```html
<article>
	<h2>Documentation</h2>

	<p>
		Explore the available elements and components.
	</p>

	<footer>
		<a href="/documentation">Read Documentation</a>
	</footer>
</article>
```

T'Pico styles a direct-child footer with:

- A subtly contrasting background.
- A top border separating it from the content.
- Consistent padding.
- Rounded bottom corners.

The footer extends to the card's horizontal edges, matching the header's appearance.

### Footer Content

Card footers can contain links, publication information, attribution, or other supplementary content.

For example:

```html
<article>
	<h2>Community Announcement</h2>

	<p>
		A new collection of examples is now available.
	</p>

	<footer>
		<small>Posted by the T'Pico project</small>
	</footer>
</article>
```

The `<footer>` element should contain information related to the article rather than unrelated page content.

## Complete Card

A card can contain both a header and footer.

```html
<article>
	<header>
		<h2>Introducing T'Pico</h2>
		<p>A modern approach to classless CSS.</p>
	</header>

	<p>
		T'Pico builds on Pico CSS's minimalist
		philosophy while embracing modern CSS
		and native browser capabilities.
	</p>

	<p>
		The framework includes 20 color palettes,
		light and dark themes, and CSS-only components.
	</p>

	<footer>
		<a href="/documentation">Explore Documentation</a>
	</footer>
</article>
```

This is the most complete card structure supported by T'Pico.

The framework handles the visual relationship between the three regions:

1. Header - Introduces the card.
2. Content - Contains the main information.
3. Footer - Provides supporting information or actions.

There is no dedicated card body element.

Any ordinary content placed directly between the header and footer remains within the card's padded content area.

## Cards Without Headers or Footers

Headers and footers are optional.

A card can contain only its primary content:

```html
<article>
	<p>
		This is a simple announcement without
		a separate header or footer.
	</p>
</article>
```

It can also contain a header without a footer or a footer without a header.

T'Pico automatically adjusts the styling based on whichever elements are present.

There is no need to add empty header or footer elements.

## Cards with Images

Cards can contain images using the native `<img>` element.

```html
<article>
	<header>
		<h2>Louisiana Bayous</h2>
	</header>

	<img
		src="/images/bayou.jpg"
		alt="Cypress trees along a Louisiana bayou"
		width="1200"
		height="800"
	>

	<p>
		Louisiana's bayous are home to a diverse
		collection of plants and wildlife.
	</p>

	<footer>
		<a href="/articles/louisiana-bayous">
			Read Article
		</a>
	</footer>
</article>
```

T'Pico's image styling ensures that images do not exceed the available container width.

Images remain within the card's padded content area by default.

The framework does not automatically stretch images to the card's outer edges or crop them to a fixed aspect ratio.

These effects can be implemented using application-specific CSS when necessary.

### Images with Captions

For an image that benefits from a caption, use `<figure>` and `<figcaption>`.

```html
<article>
	<header>
		<h2>Louisiana Wildlife</h2>
	</header>

	<figure>
		<img
			src="/images/egret.jpg"
			alt="White egret standing in shallow water"
		>
		<figcaption>
			A white egret in a Louisiana wetland.
		</figcaption>
	</figure>

	<p>
		Wetlands provide important habitats
		for birds and other wildlife.
	</p>
</article>
```

T'Pico applies its normal figure and caption styling inside the card.

## Multiple Cards

Multiple articles can appear consecutively within a section.

```html
<section aria-labelledby="latest-articles">
	<h2 id="latest-articles">Latest Articles</h2>

	<article>
		<h3>Getting Started</h3>
		<p>Learn how to install and use T'Pico.</p>
		<a href="/articles/getting-started">Read More</a>
	</article>

	<article>
		<h3>Color Palettes</h3>
		<p>Explore the 20 available color palettes.</p>
		<a href="/articles/color-palettes">Read More</a>
	</article>

	<article>
		<h3>Native Components</h3>
		<p>Discover components built with native HTML.</p>
		<a href="/articles/components">Read More</a>
	</article>
</section>
```

T'Pico applies spacing below each article, keeping the cards visually separated.

By default, articles participate in the normal document flow.

### Card Grids

T'Pico does not provide a built-in card grid or arbitrary column layout system.

When a grid is needed, developers can use standard CSS Grid in their application stylesheet.

For example:

```html
<section id="articles" aria-label="Featured articles">
	<article>
		<h2>Article One</h2>
		<p>First article description.</p>
	</article>

	<article>
		<h2>Article Two</h2>
		<p>Second article description.</p>
	</article>

	<article>
		<h2>Article Three</h2>
		<p>Third article description.</p>
	</article>
</section>
```

```css
#articles {
	display: grid;
	gap: var(--t-pico-spacing);
	grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr));
}

#articles > article {
	margin-block-end: 0;
}
```

This creates a responsive grid without introducing framework-specific utility classes.

The CSS is application-specific and is not included in T'Pico.

## Direct-Child Headers and Footers

T'Pico's card styling specifically targets direct-child headers and footers:

```css
:where(article > header, article > footer) {
	/* Card section styling */
}
```

This means the following structure receives the expected card header styling:

```html
<article>
	<header>
		<h2>Article Title</h2>
	</header>

	<p>Article content.</p>
</article>
```

However, a header nested inside another element does not receive the card's header styling:

```html
<article>
	<section>
		<header>
			<h2>Section Title</h2>
		</header>

		<p>Section content.</p>
	</section>
</article>
```

The nested header retains its ordinary HTML semantics, but it is not treated as the card's sectioning header.

The same distinction applies to footers.

This allows developers to include nested sections and other structured content without unintentionally applying the card header or footer appearance.

## Customizing Cards

T'Pico exposes several CSS custom properties for controlling the card's appearance.

| Variable | Purpose |
|---|---|
| `--t-pico-card-background-color` | Main card background |
| `--t-pico-card-border-color` | Header and footer separator borders |
| `--t-pico-card-box-shadow` | Card shadow |
| `--t-pico-card-sectioning-background-color` | Header and footer backgrounds |
| `--t-pico-border-radius` | Corner radius |
| `--t-pico-border-width` | Separator border thickness |
| `--t-pico-block-spacing-horizontal` | Horizontal padding |
| `--t-pico-block-spacing-vertical` | Vertical padding and card spacing |

The card-specific variables are declared directly on `<article>`.

When overriding them, target the article element rather than relying exclusively on inherited root variables.

### Changing the Card Background

```css
article {
	--t-pico-card-background-color: light-dark(
		oklch(98% 0.01 250),
		oklch(20% 0.01 250)
	);
}
```

Using `light-dark()` preserves separate values for the light and dark themes.

### Removing Card Shadows

```css
article {
	--t-pico-card-box-shadow: none;
}
```

This removes the card shadow without changing the shadow styling used by other components.

### Changing Header and Footer Backgrounds

```css
article {
	--t-pico-card-sectioning-background-color: light-dark(
		oklch(95% 0.01 250),
		oklch(25% 0.01 250)
	);
}
```

The header and footer share the same background variable.

Changing it affects both sections.

### Changing Card Borders

```css
article {
	--t-pico-card-border-color: var(--t-pico-primary);
}
```

This changes the separator borders between the header, content, and footer.

**Note:** T'Pico does not apply an outer border around the entire card by default. The card border color variable controls the header and footer separators.

To add an outer border, use ordinary CSS:

```css
article {
	border: var(--t-pico-border-width) solid var(--t-pico-muted-border-color);
}
```

### Customizing a Specific Card

Applications can target individual cards using their own IDs or selectors.

```html
<article id="featured-article">
	<header>
		<h2>Featured Article</h2>
	</header>

	<p>Highlighted content.</p>
</article>
```

```css
#featured-article {
	--t-pico-card-box-shadow: none;
	--t-pico-card-sectioning-background-color: var(--t-pico-background-color);
}
```

T'Pico does not require IDs or classes for its default card styling, but applications are free to use them when needed.

## Accessibility Considerations

The `<article>` element communicates that its content represents an independent composition.

When building cards:

- Use `<article>` for genuinely self-contained content.
- Provide a descriptive heading when the article's subject may not otherwise be clear.
- Choose heading levels according to the surrounding document hierarchy.
- Use direct-child `<header>` and `<footer>` elements when their semantic meanings are appropriate.
- Give images meaningful alternative text.
- Use native `<a>` elements for navigation.
- Use native `<button>` elements for actions.
- Preserve visible keyboard focus indicators.
- Avoid relying exclusively on background colors to communicate important information.

### Cards Are Not Interactive by Default

T'Pico does not make the entire card clickable.

For example:

```html
<article>
	<h2>Getting Started</h2>
	<p>Learn the fundamentals of T'Pico.</p>
	<a href="/getting-started">Read More</a>
</article>
```

Only the anchor is interactive.

If a card needs to navigate to another page, provide a meaningful link within it.

Avoid attaching `role="button"` or `tabindex="0"` to an article solely to make it appear interactive.

Such changes do not automatically provide the complete keyboard behavior expected from a native control.

## Browser Considerations

T'Pico's card component relies primarily on widely supported CSS features.

It uses logical properties such as:

- `padding-block`
- `padding-inline`
- `margin-block`
- `margin-inline`
- `border-block-start`
- `border-block-end`

These properties adapt to the document's writing direction.

The component also uses `light-dark()` and `color-mix()` for theme-aware backgrounds and borders.

Cards do not require JavaScript or any native browser interaction APIs.

## Source File

T'Pico's card implementation is defined in:

```text
src/components/card.css
```

The component also uses shared variables defined in:

- `src/core/root.css` - Spacing, border radius, and border width.
- `src/themes/colors.css` - Semantic document and muted colors.
- `src/themes/shadows.css` - Shared box shadow definitions.

The card component is included in all T'Pico distribution stylesheets and does not require additional dependencies.
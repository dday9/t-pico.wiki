# Getting Started

T'Pico is a modern, classless CSS framework designed to make semantic HTML look great with minimal effort.

Unlike traditional CSS frameworks, T'Pico doesn't require utility classes, custom attributes, or JavaScript to style a webpage. Simply include a stylesheet and write HTML using its native elements.

This guide covers everything you need to get started.

## Installation

T'Pico provides precompiled, minified CSS files in the `dist` directory.

Visit the [T'Pico GitHub repository](https://github.com/dday9/t-pico) to download the framework.

Each distribution file contains the complete framework, including its selected color palette. You only need one stylesheet.

### Using a Distribution File

Copy `t-pico.min.css` from the `dist` directory into your website's CSS directory.

Then reference it in your HTML document:

```html
<link rel="stylesheet" href="/css/t-pico.min.css">
```

This loads T'Pico with its default Azure palette.

No JavaScript or additional dependencies are required.

### Building from Source

If you're working with the source code, T'Pico can be built using Node.js and Lightning CSS.

Clone the repository:
```
git clone https://github.com/dday9/t-pico.git
cd t-pico
```

Install the build dependencies:
```
npm install
```
Build the distribution files:
```
npm run build
```
The build generates the minified stylesheets in the dist directory.

For additional information about the source structure and build process, see [Development](https://github.com/dday9/t-pico/wiki/Development).

## Your First Page

Create an `index.html` file and include the T'Pico stylesheet.

Here's a complete example:

```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<title>My First T'Pico Page</title>
	<link rel="stylesheet" href="/css/t-pico.min.css">
</head>
<body>
	<header>
		<nav aria-label="Main navigation">
			<a href="/" aria-current="page">Home</a>
			<a href="#about">About</a>
			<a href="#contact">Contact</a>
		</nav>
	</header>

	<main>
		<h1>Welcome to T'Pico!</h1>
		<p>A modern, classless CSS framework for semantic HTML.</p>

		<section id="about">
			<h2>About This Page</h2>
			<p>
				This page uses native HTML elements without
				any custom CSS classes.
			</p>

			<article>
				<header>
					<h3>Getting Started</h3>
				</header>

				<p>
					T'Pico automatically styles typography,
					forms, buttons, and other HTML elements.
				</p>

				<footer>
					<a href="#contact">Contact Us</a>
				</footer>
			</article>
		</section>

		<section id="contact">
			<h2>Contact</h2>

			<form>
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

				<button type="submit">Submit</button>
			</form>
		</section>
	</main>

	<footer>
		<p>Built with T'Pico.</p>
	</footer>
</body>
</html>
```

Adjust the stylesheet URL to match where you placed the CSS file.

The page includes navigation, typography, a card, and a form, all styled without classes.

*Note: The example form demonstrates styling and native validation. Submitting data requires an application endpoint or additional application logic.*

## Color Palettes

T'Pico includes 20 color palettes inspired by Pico CSS.

| Palette | Stylesheet |
|---|---|
| Azure (default) | `t-pico.min.css` |
| Amber | `t-pico.amber.min.css` |
| Blue | `t-pico.blue.min.css` |
| Cyan | `t-pico.cyan.min.css` |
| Fuchsia | `t-pico.fuchsia.min.css` |
| Green | `t-pico.green.min.css` |
| Grey | `t-pico.grey.min.css` |
| Indigo | `t-pico.indigo.min.css` |
| Jade | `t-pico.jade.min.css` |
| Lime | `t-pico.lime.min.css` |
| Orange | `t-pico.orange.min.css` |
| Pink | `t-pico.pink.min.css` |
| Pumpkin | `t-pico.pumpkin.min.css` |
| Purple | `t-pico.purple.min.css` |
| Red | `t-pico.red.min.css` |
| Sand | `t-pico.sand.min.css` |
| Slate | `t-pico.slate.min.css` |
| Violet | `t-pico.violet.min.css` |
| Yellow | `t-pico.yellow.min.css` |
| Zinc | `t-pico.zinc.min.css` |

To change the palette, simply reference a different stylesheet.

For example, to use Jade:

```html
<link rel="stylesheet" href="/css/t-pico.jade.min.css">
```

Each palette is a complete, standalone stylesheet. Do not load multiple palette distributions simultaneously.

See [Themes and Palettes](Themes-and-Palettes) for additional information.

## Light and Dark Themes

T'Pico supports light and dark color schemes through native CSS.

### Automatic Theme

By default, T'Pico follows the user's operating system preference using `prefers-color-scheme`.

No additional HTML attributes or JavaScript are necessary.

```html
<html lang="en">
```

### Explicit Light Theme

To force the light theme, add `data-theme="light"` to the root element:

```html
<html lang="en" data-theme="light">
```

### Explicit Dark Theme

To force the dark theme:

```html
<html lang="en" data-theme="dark">
```

The same stylesheet supports both themes. You do not need separate light and dark CSS files.

## Customizing T'Pico

T'Pico uses CSS custom properties, all prefixed with `--t-pico-`.

These variables control colors, spacing, typography, borders, and other design values.

For example, you can override the default spacing:

```css
:root {
	--t-pico-spacing: 1.25rem;
}
```

Application-specific customizations should generally be placed in a separate stylesheet loaded after T'Pico.

For a complete reference to available tokens and customization techniques, see [CSS Variables](CSS-Variables).

## Using Components

T'Pico provides several components built around native HTML.

For example, creating an accordion requires only `<details>` and `<summary>`:

```html
<details>
	<summary>What is T'Pico?</summary>
	<p>T'Pico is a modern, classless CSS framework.</p>
</details>
```

The browser manages the opening and closing behavior without JavaScript.

Other components, such as dropdowns and modals, use newer native browser capabilities including the Popover API and Dialog API.

See the individual component documentation for their required markup.

## Browser Support

T'Pico targets modern, evergreen browsers, including Chrome, Edge, Firefox, and Safari.

Because T'Pico uses modern CSS and HTML features, some components may behave differently across browsers or require newer browser versions.

T'Pico does not include JavaScript compatibility fallbacks.

## Compatibility with Pico CSS

Although T'Pico is based on Pico CSS v2.1.1, it is a complete rewrite rather than a drop-in replacement.

Some features have been redesigned, and others have been intentionally omitted.

For example, T'Pico does not provide Pico's CSS Grid component or CSS-generated tooltips. Full right-to-left layout parity with Pico is not guaranteed.

Existing Pico CSS applications should review their markup and custom styles before migrating.

## Next Steps

Now that you've installed T'Pico and created your first page, explore the rest of the documentation:

- [Philosophy](Philosophy) - Learn about T'Pico's design principles.
- [Themes and Palettes](Themes-and-Palettes) - Explore color schemes and palette selection.
- [CSS Variables](CSS-Variables) - Customize the framework.
- [Typography](Typography) - Learn how text elements are styled.
- [Forms](Forms) - Explore native form controls and validation.
- [Navigation](Navigation) - Build horizontal navigation, sidebars, and breadcrumbs.
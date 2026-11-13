# T'Pico Documentation

Welcome to the official documentation for **T'Pico**, a modern, classless CSS framework for semantic HTML.

T'Pico is an independent fork and complete rewrite of [[Pico CSS](https://github.com/picocss/pico)](https://github.com/picocss/pico) v2.1.1. It preserves Pico's minimalist, HTML-first philosophy while embracing modern CSS and native browser capabilities.

The goal is simple: **write semantic HTML and let CSS handle the presentation.**

## [Getting Started](https://github.com/dday9/t-pico/wiki/Getting-Started)

New to T'Pico? Start with the [Getting Started](https://github.com/dday9/t-pico/wiki/Getting-Started) guide to learn how to install the framework, select a color palette, and create your first page.

Here's a minimal example:

```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<title>Hello, T'Pico!</title>
	<link rel="stylesheet" href="dist/t-pico.min.css">
</head>
<body>
	<main>
		<h1>Bonjour, Cher!</h1>
		<p>Semantic HTML, styled automatically.</p>
		<button type="button">Get Started</button>
	</main>
</body>
</html>
```

No classes or JavaScript required.

## Documentation

### Fundamentals

- [[Getting Started](https://github.com/dday9/t-pico/wiki/Getting-Started)](https://github.com/dday9/t-pico/wiki/Getting-Started) — Installation, usage, and your first page.
- [[Philosophy](https://github.com/dday9/t-pico/wiki/Philosophy)](https://github.com/dday9/t-pico/wiki/Philosophy) — Design goals and guiding principles.
- [[Themes and Palettes](https://github.com/dday9/t-pico/wiki/Themes-and-Palettes)](https://github.com/dday9/t-pico/wiki/Themes-and-Palettes) — Light and dark modes, color palettes, and customization.
- [[CSS Variables](https://github.com/dday9/t-pico/wiki/CSS-Variables)](https://github.com/dday9/t-pico/wiki/CSS-Variables) — Customize T'Pico using design tokens.

### Elements

- [[Typography](https://github.com/dday9/t-pico/wiki/Typography)](https://github.com/dday9/t-pico/wiki/Typography) — Headings, paragraphs, inline text, and lists.
- [[Content](https://github.com/dday9/t-pico/wiki/Content)](https://github.com/dday9/t-pico/wiki/Content) — Tables, code, blockquotes, progress, meters, and other elements.
- [[Buttons and Links](https://github.com/dday9/t-pico/wiki/Buttons-and-Links)](https://github.com/dday9/t-pico/wiki/Buttons-and-Links) — Interactive elements and their states.
- [[Forms](https://github.com/dday9/t-pico/wiki/Forms)](https://github.com/dday9/t-pico/wiki/Forms) — Inputs, validation, select menus, checkboxes, radios, and switches.

### Components

- [[Accordion](https://github.com/dday9/t-pico/wiki/Accordion)](https://github.com/dday9/t-pico/wiki/Accordion)
- [[Card](https://github.com/dday9/t-pico/wiki/Card)](https://github.com/dday9/t-pico/wiki/Card)
- [[Dropdown](https://github.com/dday9/t-pico/wiki/Dropdown)](https://github.com/dday9/t-pico/wiki/Dropdown)
- [[Group](https://github.com/dday9/t-pico/wiki/Group)](https://github.com/dday9/t-pico/wiki/Group)
- [[Loading](https://github.com/dday9/t-pico/wiki/Loading)](https://github.com/dday9/t-pico/wiki/Loading)
- [[Modal](https://github.com/dday9/t-pico/wiki/Modal)](https://github.com/dday9/t-pico/wiki/Modal)
- [[Navigation](https://github.com/dday9/t-pico/wiki/Navigation)](https://github.com/dday9/t-pico/wiki/Navigation)
- [[Offcanvas](https://github.com/dday9/t-pico/wiki/Offcanvas)](https://github.com/dday9/t-pico/wiki/Offcanvas)
- [[Toolbar](https://github.com/dday9/t-pico/wiki/Toolbar)](https://github.com/dday9/t-pico/wiki/Toolbar)

### Reference

- [[Accessibility](https://github.com/dday9/t-pico/wiki/Accessibility)](https://github.com/dday9/t-pico/wiki/Accessibility) — Accessibility considerations and native HTML semantics.
- [[Browser Support](https://github.com/dday9/t-pico/wiki/Browser-Support)](https://github.com/dday9/t-pico/wiki/Browser-Support) — Browser requirements and compatibility considerations.
- [[Development](https://github.com/dday9/t-pico/wiki/Development)](https://github.com/dday9/t-pico/wiki/Development) — Source architecture, palette generation, and distribution builds.

## A Note on Compatibility

T'Pico is not a drop-in replacement for Pico CSS. Although it preserves much of Pico's appearance and classless philosophy, some features have changed or been omitted.

For example, T'Pico uses the native Popover and Dialog APIs for interactive components and deliberately excludes utility-based grid layouts and CSS-generated tooltips.

Consult the component documentation when migrating an existing Pico CSS application.

## Project Resources

- [[GitHub Repository](https://github.com/dday9/t-pico)](https://github.com/dday9/t-pico)
- [[README](https://github.com/dday9/t-pico#readme)](https://github.com/dday9/t-pico#readme)
- [[Original Pico CSS](https://github.com/picocss/pico)](https://github.com/picocss/pico)
- [[MIT License](https://github.com/dday9/t-pico/blob/main/LICENSE.md)](https://github.com/dday9/t-pico/blob/main/LICENSE.md)
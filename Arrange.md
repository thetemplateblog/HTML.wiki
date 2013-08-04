*Arrange* is a very simple, flexible grid framework for quick-building, prototyping, or production-level code.


## Getting Started

The first step to getting started with using Arrange is to include the CSS file on your page. You can do this with a call that looks like so:

```html
<link href="arrange.css" rel="stylesheet">
```

**Note:** you'll want to change the path of your `href` attribute to point to the actual file, wherever it's located on your server.


## Core Concepts

There are a couple of core concepts you'll want to understand to know how Arrange works:

- Each set of columns should be held in a container that has either the class `container` or `row` applied to it
- Column widths should total up to twelve columns (barring the special off-grid equal columns that come with Arrange)
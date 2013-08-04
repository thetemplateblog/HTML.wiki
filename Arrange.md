*Arrange* is a very simple, flexible grid framework for quick-building, prototyping, or production-level code. Sections covered in this document:

- [Getting Started](Arrange/#getting-started)
- [Core Concepts](Arrange/#core-concepts)


## Getting Started

The first step to getting started with using Arrange is to include the CSS file on your page. You can do this with a call that looks like so:

```html
<link href="arrange.css" rel="stylesheet">
```

**Note:** you'll want to change the path of your `href` attribute to point to the actual file, wherever it's located on your server.

That's it, you should be good to go. Arrange doesn't have any JavaScript components to make it work, everything is contained in that one CSS file.


## Core Concepts

There are a couple of core concepts you'll want to understand to know how *Arrange* works.

### Containing Element
Each set of columns should be held within a container element. This element should have either the `container` or `row` class applied to it. This will ensure that the element is self-clearing, expanding to the height of the tallest column within itself.

### A Twelve Column System
*Arrange* is a based upon a twelve-column grid. This means that column sizes (including offsets) will ideally add up to twelve. This rule does not apply to the special off-grid equal-width-columns that also come with *Arrange*.
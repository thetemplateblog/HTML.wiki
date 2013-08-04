*Arrange* is a very simple, flexible grid framework for quick-building, prototyping, or production-level code.  Its goal is to help you by doing as little as possible while staying out of your way.

The sections covered in this document:

- [Getting Started](Arrange/#getting-started)
- [Core Concepts & Features](Arrange/#core-concepts)


## Getting Started

The first step to getting started with using Arrange is to include the CSS file on your page. You can do this with a call that looks like so:

```html
<link href="arrange.css" rel="stylesheet">
```

**Note:** you'll want to change the path of your `href` attribute to point to the actual file, wherever it's located on your server.

That's it, you should be good to go. Arrange doesn't have any JavaScript components to make it work, everything is contained in that one CSS file.


## Core Concepts & Features

There are a couple of core concepts and features you'll want to understand to know how *Arrange* works.

### Containing Element
Each set of columns should be held within a container element. This element should have either the `container` or `row` class applied to it. This will ensure that the element is self-clearing, expanding to the height of the tallest column within itself.

### A Twelve Column System
*Arrange* is a based upon a twelve-column grid. This means that column sizes (including offsets) will ideally add up to twelve. This rule does not apply to the special off-grid equal-width-columns that also come with *Arrange*.

### Nestable & Reversable
*Arrange* columns can be nested and also laid out in reverse order. These features will help you quickly layout full and rather complex pages that can easily be adjusted for smaller or larger screens as needed.

### Perforated Code Sections
The *Arrange* file is broken into three parts: the core grid, the reverse grid, and off-grid equal-column layouts. The core grid is the *only* required piece, if you aren't using the reverse grid or the off-grid equal-column layouts, you can safely remove these from the file to trim the file-size down quite a bit.


## Basic Usage
In its most basic for, *Arrange* will work something like this:

```html
<div class="row">
    <div class="four columns">
        <!-- this would be a 1/3-width column -->
    </div>
    <div class="eight columns">
        <!-- this would be a 2/3-width column -->
    </div>
</div>
```

What's happening here:

- An element with the class row wraps the columns you wish to set up, this element is responsible for clearing your columns (which are floated) so that as content in the columns expand, the row expands with it
- Child elements with the class columns and the number of columns to span are included within, each of these elements is being floated left
*Arrange* is a very simple, flexible grid framework for quick-building, prototyping, or production-level code.  Its goal is to help you by doing as little as possible while staying out of your way.

The sections covered in this document:

- [Getting Started](Arrange/#getting-started)
- [Basic Usage](Arrange/#basic-usage)


## Getting Started

The first step to getting started with using Arrange is to include the CSS file on your page. You can do this with a call that looks like so:

```html
<link href="arrange.css" rel="stylesheet">
```

**Note:** you'll want to change the path of your `href` attribute to point to the actual file, wherever it's located on your server.

That's it, you should be good to go. Arrange doesn't have any JavaScript components to make it work, everything is contained in that one CSS file.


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
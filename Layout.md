Aside from traditional column layout available in Magento Blank Prime offers two additional types of layouts for distributing content across the page:
1. Flex layout
2. Grid layout


## Flex layout
![Flex Layout](images/layout_flex.png)

To add flexbox model to an element add class `.flex` or use `.flex-set()` mixin on a parent element.

To specify column width add class `.flex-<width>` to the children elements, eg. flex-25

See the reference table below for available classes, mixins and values.
Class | Mixin | Mixin values / Comment
----- | ----- | ------------
.flex | .flex-set() | flex* / inline-flex
.flex-wrap | .flex-wrap() | wrap* / nowrap / wrap-reverse
.flex-row | .flex-direction(@direction: row) |  column / row* / row-reverse / column-reverse
.flex-item | | Mandatory for all children elements
.flex-50 | .flex-basis(@width: 50%) | auto / `<lenght>`
.flex-33 | .flex-basis(@width: 33%) | auto / `<lenght>`
.flex-25 | .flex-basis(@width: 25%) | auto / `<lenght>`
&nbsp; | .flex-align(@position: center) | flex-start / flex-end / center* / baseline / stretch
&nbsp; | .flex-justify(@position) | flex-start / flex-end / center / space-between / space around / space-evenly

`*` - default value (can be omitted)

## Grid layout
![Flex Layout](images/layout_grid.png)
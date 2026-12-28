# TODO

- **A fixed item lies over its whole layer, whatever its `zIndex`.** `pin`
  (`src/draw.js`) paints it after every item that is not fixed, and it takes
  their presses; CSS orders both by `zIndex`. So the options of a Select in
  rui-core's Dialog open under the Dialog, and a Pin or a Dialog stays over a
  Modal opened later.
- **An Action's own text is not mirrored right to left.** Under
  `dir="rtl"` the start of a row (`justify`) and of a column's cross axis
  (`align`) is the right, as the DOM lays it out. `captionOf`
  (`src/draw.js`) places the text without looking at `dir`: `start` is
  painted at the left and `end` at the right (rui-core's DateSelect,
  MonthSelect and YearSelect fields show it).
- **A fixed item counts in what a Scroll around it scrolls.** It is laid out
  where it would flow, and the Scroll's extents (`scrollWidth`,
  `scrollHeight`) take that box in; a browser leaves a fixed box out. A
  Popover in place (rui-core's `portal={false}`) shows it: while it is open,
  a Scroll around it scrolls as far as the viewport is wide and high beyond
  its trigger.

# TODO

- **An Action's own text is not mirrored right to left.** Under
  `dir="rtl"` the start of a row (`justify`) and of a column's cross axis
  (`align`) is the right, as the DOM lays it out. `captionOf`
  (`src/draw.js`) places the text without looking at `dir`: `start` is
  painted at the left and `end` at the right (rui-core's DateSelect,
  MonthSelect and YearSelect fields show it).

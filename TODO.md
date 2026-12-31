# TODO

- **A fixed item counts in what a Scroll around it scrolls.** It is laid out
  where it would flow, and the Scroll's extents (`scrollWidth`,
  `scrollHeight`) take that box in; a browser leaves a fixed box out. A
  Popover in place (rui-core's `portal={false}`) shows it: while it is open,
  a Scroll around it scrolls as far as the viewport is wide and high beyond
  its trigger.

gpui: Place a line's baseline on a whole device pixel, as the CSS line box does:
the ascent and descent are rounded to device pixels and the half-leading is
floored. At some fractional scale factors text sat a device pixel lower in its
line than in a browser. The first baseline that `items_baseline` aligns on
follows the same rule.

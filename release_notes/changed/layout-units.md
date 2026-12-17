gpui: Lay out in 1/64 of a device pixel, as browsers do, instead of rounding
every authored length and measured leaf to whole device pixels before layout.
At a fractional scale factor, a run of boxes no longer drifts by up to half a
device pixel per box. Box edges are still snapped to device pixels, and border
widths to whole device pixels. `AnyElement::layout_as_root` returns the size as
laid out rather than the span of its snapped edges.
Measured text keeps its width to 1/64 of a device pixel at every scale factor
instead of growing to the next whole device pixel.

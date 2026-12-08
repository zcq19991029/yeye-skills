# Platform automation mapping

## macOS PowerPoint

Use PowerPoint's AppleScript dictionary:

- `timeline of slide`
- `main sequence of timeline`
- `add effect ... fx animation type fade trigger on page click`
- `visible of shape`
- `slide of view of document window`

macOS has no Windows COM/VBS server. Accessibility, Automation, and Screen Recording permissions may be required for visible operation.

## Windows PowerPoint

Use PowerPoint COM/VBA:

- `PowerPoint.Application`
- `Slide.TimeLine.MainSequence.AddEffect(...)`
- `Shape.Visible`
- `ActiveWindow.View.GotoSlide(...)`

Relevant Office constants:

- `msoAnimEffectFade = 10`
- `msoAnimTriggerOnPageClick = 1`
- `msoTrue = -1`
- `msoFalse = 0`

## WPS

WPS may open and play many `.pptx` files but does not expose the same stable macOS external document and animation API. Use Microsoft PowerPoint for deterministic animation authoring and live demonstrations.

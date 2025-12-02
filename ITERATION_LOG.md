# ITERATION_LOG.md

## Iteration 1
**Problem**: ui needed clearer messaging for empty input and short inputs
**Prompt**: "please make empty input show a friendly message and treat very short input as neutral."
**Result**: Fixed: empty input now shows a message and short input returns Neutral.
**Status**: Fixed

## Iteration 2
**Problem**: tags were too sparse for some phrases.
**Prompt**: "add more tag keywords for performance and multiplayer."
**Result**: partially improved — more keywords added to TAG_KEYWORDS in the JS.
**Status**: partially working

## Notes
- keep each change small and test in the browser.
- save versioned files (v1.html, v2.html) between iterations

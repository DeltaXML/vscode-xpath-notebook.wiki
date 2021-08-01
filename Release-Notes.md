# Release 0.0.4
*Not yet release*

## Features
- (Change) An empty-sequence is now represented in the application/json cell output as an empty array: `[]` previously `null` was used

## Bug Fixes
- Evaluation of an XPath cell that returned an array with a single `null` array-item would never complete. This has now been fixed.

# Release 0.0.3
*31 July 2021*

## Features
- [issue #3](https://github.com/DeltaXML/vscode-xpath-notebook/issues/3) Context file used for cell evaluation now shows in status bar even when cell execution fails
- Preparation for support of `ipynb` files (awaiting upstream fixes for persisting language-info metadata for non-python code cells)

## Bug Fixes
- [issue #4](https://github.com/DeltaXML/vscode-xpath-notebook/issues/4) When XPath notebook cells were executed on a Windows platform, an error 'Invalid hexadecimal escape sequence' occurred. This issue has now been fixed
# Tree selection

Owns how the FileTree lets a consumer select items — the keyboard drive, the pointer gestures, and the attribute a caller reads to know what is selected.

## Surface
- Selection reaches the consumer through `onSelectionChange(ids: string[])`, and the focused item through `onSelectChange(item)`; a controlled `selectedId` overrides the internal focus.
- Every `[role=treeitem]` carries `aria-selected`, so a caller — or a test — reads selection from the accessibility tree rather than from a styling class.
- `itemClassName(depth)` styles rows per depth, which is how a consumer applies a density preference without the component owning one.

## MUST
- Drive selection by keyboard as the primary path: arrows move focus, enter opens, F2 renames, delete removes, cmd-A selects all, and a printable key jumps by type-ahead. Why: a tree is a keyboard surface first, and a consumer that hand-rolls any of these ships a second implementation that diverges from the built-in one.
- Select a range with shift, toggle one with cmd or ctrl, and sweep a region by dragging from empty space. Why: reorganising many files at once is the reason a tree exists, and a single-select tree pushes that work back onto the consumer.
- Start a marquee only from a pointer-down that lands on the container itself, never on a row, and ignore any event whose target sits outside the container's own DOM. Why: a portalled context menu is a React child of the tree, so its clicks reach the container's handlers and would otherwise start a sweep that clears the selection the menu was opened against.
- Track the sweep rectangle in the container's own coordinate space, converting to viewport coordinates only to test intersection. Why: the container scrolls, so a rectangle stored in viewport coordinates drifts the moment the content moves under it.

## NEVER
- Never capture the pointer for a marquee. Cost: capture redirects every subsequent pointer event to the container, so a menu item rendered in a portal stops receiving its own clicks and the menu appears inert.
- Never read selection from a background or highlight class. Cost: styling is presentation and changes freely; `aria-selected` is the contract.
- Never add a second type-ahead, rename, or delete handler in a consumer. Cost: the built-in handler stops propagation, so a consumer's copy fires only when focus sits outside the tree and behaves differently there — one capability with two behaviours.

## Pitfall
- A marquee that clears selection on a click needs a minimum drag distance, or an ordinary click on empty space reads as a zero-area sweep and wipes the selection the user just built.
- The tree renders inside a scroll container, so the sweep rectangle must be positioned against a `relative` ancestor; without one it anchors to the page and appears to lag the content.

## Caught by
- The browser suite: a marquee drag from an empty point across rows asserts more than one `[role=treeitem][aria-selected=true]`, and the context-menu tests assert a portalled menu still activates while selection is held.

## Pairs with
- `editing.md` — the opt-in editable mode over the same component set.

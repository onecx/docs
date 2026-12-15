# OneCX CustomGroupColumnSelector

## [](#overview)Overview

The CustomGroupColumnSelector component (`<ocx-custom-group-column-selector>`) opens a dialog with a pick-list that lets the user choose which columns are active (shown) and which are inactive (hidden) for a data view. It also exposes the dialog’s own configuration.

The component is a building block hosted by [InteractiveDataView](interactive-data-view/index.html) in the `table` layout. The dialog configuration inputs below are forwarded from `InteractiveDataView` to the hosted selector.

## [](#inputs)Column group selector dialog inputs

__Table 1\. Column group selector dialog inputs__
| Input name                         | Type    | Default | Description                                                                                                                                                                                                                                       |
| ---------------------------------- | ------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| dialogTitleHeadingLevel            | number  | 2       | Heading level (1-6) of the column selection dialog title. The sub heading inside the dialog is one level deeper. The page header renders the level 1 heading, so the default is 2.                                                                |
| draggableColumnGroupSelectorDialog | boolean | true    | Whether the column selection dialog can be dragged by the user.                                                                                                                                                                                   |
| resizableColumnGroupSelectorDialog | boolean | true    | Whether the column selection dialog can be resized by the user. Independent of draggableColumnGroupSelectorDialog.                                                                                                                                |
| restoreColumnGroupSelectorOrder    | boolean | false   | When enabled, transferring columns rebuilds the active and inactive lists in the order of the configured columns, so the active columns keep the main column order after a save. When disabled, the normal pick-list transfer order is preserved. |

## [](#behavior)Save behavior

The Save button is enabled only when at least one column is active and the active columns or the action-column settings have actually changed. Merely highlighting a pick-list item does not count as a change, and restoring all committed values disables Save again. When enabled, transferring and saving a column keeps the active columns in the main column order.

## [](#outputs)Outputs

__Table 2\. CustomGroupColumnSelector outputs__
| Output name               | Type                                                  | Description                                                            |
| ------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------- |
| columnSelectionChanged    | EventEmitter<ColumnSelectionChangedEvent>             | Emits the resulting active columns when the column selection is saved. |
| actionColumnConfigChanged | EventEmitter<ActionColumnChangedEvent>                | Emits the frozen/position action-column settings when they are saved.  |
| componentStateChanged     | EventEmitter<CustomGroupColumnSelectorComponentState> | Emits the combined component state after save or initialization.       |

## [](#custom-group-column-selector-a11y-popup-trigger)Popup trigger semantics

The open button (`<p-button id="customGroupColumnSelectorButton">`) opens the column selection dialog (`<p-dialog id="customGroupColumnSelectorDialog">`). The inner native `<button>` — not the `p-button` host, which has no ARIA role — carries the trigger semantics, passed through via the `pt` input:

* `aria-haspopup="dialog"`
* `aria-expanded` — reflects the dialog’s `visible` state
* `aria-controls` — the dialog’s id while open, absent while closed

| |  Tests or page objects that queried aria-\*/tabindex on the p-button host element must select the inner button instead; the host never carries these attributes. |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |

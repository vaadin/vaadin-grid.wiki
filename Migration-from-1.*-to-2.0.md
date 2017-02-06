# API Changes

## Styling Mixins
#### `--vaadin-grid-row-height` **Removed**
- Apply the desired cell height to your body cell contents.
- Alternatively, use `--vaadin-grid-body-cell` to apply height to all body cells.

#### `--vaadin-grid-header-row-height` **Removed**
- Apply the desired cell height to your header cell contents.
- Alternatively, use `--vaadin-grid-header-cell` to apply height to all header cells.

#### `--vaadin-grid-footer-row-height` **Removed**
- Apply the desired cell height to your footer cell contents.
- Alternatively, use `--vaadin-grid-footer-cell` to apply height to all footer cells.

#### `--vaadin-grid-selected-row-cell` **Renamed**
– Use `--vaadin-grid-body-row-selected-cell` for applying styles to body cells on selected rows.

#### `--vaadin-grid-row-cell` **Renamed**
– Use `--vaadin-grid-body-cell` for applying styles to body cells.

#### `--vaadin-grid-row-stripe-cell` **Renamed**
- Use `--vaadin-grid-body-row-odd-cell` for applying styles to body cells on odd rows.

## Properties and Attributes
- columns removed
- detailedEvents removed
- disabled removed
- footer removed
- frozenColumns removed
- header removed
- items changed
- selection removed
- sortOrder removed
- visibleRows removed

# Methods
- addColumn removed
- cellClassGenerator removed
- getItem removed
- refreshItems renamed
- removeColumn removed
- rowClassGenerator removed
- rowDetailsGenerator removed
- scrollToEnd removed
- scrollToRow removed
- scrollToStart removed
- setRowDetailsVisible removed
- then removed

# Events
- column-order-changed removed
- column-resized removed
- detailed-event removed
- selection-mode-changed removed
- sort-order-changed removed


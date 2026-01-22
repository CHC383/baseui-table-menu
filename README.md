# baseui-table-menu

Reproduction for
https://github.com/mui/base-ui/issues/3693#issuecomment-3781033214

## Reproduction

1. `pnpm dev`
1. Visit `http://localhost:3000`
1. Click on the Status or Amount header to observe the issue.

## Current behavior

The column width changed after the popup menu opens due to the added hidden
`<span>` element. Wrapping a `<div>` around the trigger doesn't help.

## Expected behavior

Column width stays the same.

## Embracing ESM-only builds ⚡ (WIP)
This new release is focused around 2 things, we now ship ESM-only package (in other words, CJS or CommonJS builds are dropped) which should help decrease the production build size a bit more (at the minimum, npm download size would be cut by half). The other main change in this release is a big reorg internally, since we're moving all framework wrappers directly into Slickgrid-Universal (Angular, Aurelia, React and Vue wrappers are now located in the [frameworks/](https://github.com/ghiscoding/slickgrid-universal/tree/master/frameworks/) folder), this will help tremendously with the project maintenance (any new PR will run all on all frameworks all at once (catching bugs early), publishing a new version is now a single execution for all frameworks all at once, also 1 single codebase to test & troubleshoot any wrapper, etc...).

#### Major Changes - Quick Summary
- minimum requirements bump
  - Aurelia 2
  - Node v20.0+
- upgrade Vanilla-Calendar-Pro to v3 with [flat config](#date-editorfilter-flat-config)
- [shorter attribute names](#shorter-attribute-names)

> **Note:** if you come from an earlier version, please make sure to follow each migrations in their respected order (review previous migration guides)

## Changes

### Shorter Attribute Names
We are changing the `columnDefinitions` and `gridOptions` attribute names to much simpler single world names. Basically, I'm not exactly sure why I chose the long name when I created the library, but going forward, I think it would be much simpler to use single name attributes (which can help slightly with build size)

```diff
<aurelia-slickgrid gridId="grid1"
  grid-id="grid2"
- column-definitions.bind="columnDefinitions"
- grid-options.bind="gridOptions"
+ columns.bind="columnDefinitions"
+ options.bind="gridOptions"
  dataset.bind="dataset"
></aurelia-slickgrid>
```

## Column Functionalities

### Date Editor/Filter (flat config)
Vanilla-Calendar-Pro was upgraded to v3.0 and the main breaking change is that they migrated to flat config (instead of complex object config) and this mean that if you use any of their option, then you'll have to update them to be flat.

The biggest change that you will most probably have to update is the min/max date setting when using the `'today'` shortcut as shown below:

```diff
import { type VanillaCalendarOption } from '@slickgrid-universal/common';

prepareGrid() {
  this.columnDefinitions = [{
    id: 'finish', field: 'finish', name: 'Finish',
    editor: {
      model: Editors.date,
-      editorOptions: { range: { min: 'today' } } as VanillaCalendarOption,
+      editorOptions: { displayDateMin: 'today' } as VanillaCalendarOption,
    }
  }];
}
```

> [!NOTE]
> for a complete list of option changes, visit the Vanilla-Calendar-Pro [migration](https://github.com/uvarov-frontend/vanilla-calendar-pro/wiki/%5BMigration-from-v2.*.*%5D-New-API-for-all-options-and-actions-in-v3.0.0) page, which details every single options with their new option names.

## Grid Functionalities

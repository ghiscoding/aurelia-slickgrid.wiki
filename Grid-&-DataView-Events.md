##### updated doc to `2.x` version

SlickGrid has a nice amount of [Grid Events](https://github.com/6pac/SlickGrid/wiki/Grid-Events) or [DataView Events](https://github.com/6pac/SlickGrid/wiki/Dataview-Events) which you can use by simply hook a `subscribe` to them (the `subscribe` are a custom `SlickGrid Event` and are **NOT** an `RxJS Observable` type but they very similar). There are 3 options to get access to all these events (For the first 2 you will have to get access to the `Grid` and the `DataView` objects which are exposed in `Aurelia-Slickgrid`):

**From the list below, the number 1. is by far the easiest and preferred way**

1. with `delegate` Event Dispatch binding so you can add event handlers in your view. This library bubbles all events for the Grid and DataView by converting the camelcase methods to kebab case (ie. onMouseEnter will be sg-on-mouse-enter. "sg" (SlickGrid) is just an identifier to indicate the event is dispatched from slickgrid). Also, we expose events emitted from the `AureliaSlickgridCustomElement` (see [Example with Event Aggregators](#example-with-event-aggregators)). Slickgrid's EventData and Args parameters will be passed via $event.detail.eventData and $event.detail.args
2. with `bindable` values, so you can just call `gridChanged` and/or `dataviewChanged`
3. with `EventAggregator` has multiple event aggregators available (`Aurelia-Slickgrid` uses `publish` when the `Grid` and `DataView` becomes ready). Once you can the `grid` and/or `dataview` objects, you can then hook to any of the [SlickGrid Grid Events](https://github.com/6pac/SlickGrid/wiki/Grid-Events) and/or [SlickGrid DataView Events](https://github.com/6pac/SlickGrid/wiki/Dataview-Events).  

### 1. Example with `delegate` Event Dispatch `(asgOnX)`
#### Event Dispatch is the preferred way to access any [Slick Grid](https://github.com/6pac/SlickGrid/wiki/Grid-Events) or [DataView Events](https://github.com/6pac/SlickGrid/wiki/Dataview-Events)
All the Slick Grid events (and DataView) are exposed through Event Dispatch and are available as `(sgOnX)`and that's it.

All the Slick Grid and DataView Events typically start with `onX` will become `sg-on-x` in Aureli. There are 2 prefixes in Aurelia-Slickgrid, all events that are built in the lib have the prefix `asg-...` and all Slick Grid & DataView Events have the prefix `sg-...`. For example the Slick Grid `onClick` Event will be called as `sg-on-click.delegate` in the Aurelia-Slickgrid component.

##### View
```html
<template>
  <aurelia-slickgrid 
    grid-id="gridId" 
    column-definitions.bind="columnDefs" 
    grid-options.bind="gridOptions" 
    dataset.bind="myDataset"
    asg-on-aurelia-grid-created.delegate="aureliaGridReady($event.detail)"
    sg-on-click.delegate="onCellClicked($event.detail.eventData, $event.detail.args)"
    sg-on-cell-change.delegate="onCellChanged($event.detail.eventData, $event.detail.args)"
    sg-on-mouse-enter.delegate="onMouseEntered($event.detail.eventData, $event.detail.args)">
  </aurelia-slickgrid>
</template>
```

##### ViewModel
Hook yourself to the Changed event of the bindable grid object.

```javascript
export class GridExample {
  aureliaGrid: AureliaGridInstance;
  gridObj: any;
  dataViewObj: any;

  aureliaGridReady(aureliaGrid: AureliaGridInstance) {
    this.aureliaGrid = aureliaGrid;

    // the Aurelia Grid Instance exposes both Slick Grid & DataView objects
    this.gridObj = aureliaGrid.slickGrid;
    this.dataViewObj = aureliaGrid.dataView;

    // it also exposes all the Services
    // this.aureliaGrid.resizerService.resizeGrid(10);
  }

  attached() {
    // populate the grid
  }

  onCellClicked(e, args) {
    // do something
  }

  onCellChanged(e, args) {
    this.updatedObject = args.item;
    this.aureliaGrid.resizerService.resizeGrid(10);
  }

  onMouseEntered(e, args) {
    // do something
  }
}
```

#### Available Internal Dispatched Events

| Dispatched Events             | Event Aggregator (deprecated) |
|-------------------------------|-------------------------------|
| asg-on-before-export-to-excel | excelExportService:onBeforeExportToExcel |
| asg-on-after-export-to-excel | excelExportService:onAfterExportToExcel |
| asg-on-before-export-to-file | exportService:onBeforeExportToFile |
| asg-on-after-export-to-file | exportService:onAfterExportToFile |
| asg-on-grid-state-changed | gridStateService:changed |
| asg-on-item-added | gridService:onItemAdded |
| asg-on-item-deleted | gridService:onItemDeleted |
| asg-on-item-updated | gridService:onItemUpdated |
| asg-on-item-upserted | gridService:onItemUpserted |
| asg-on-before-resize | resizerService:onBeforeResize |
| asg-on-after-resize | resizerService:onAfterResize |

### 2. Example with Bindable Grid/Dataview
##### View
Bind `dataview.bind` and `grid.bind`
```html
<aurelia-slickgrid 
  gridId="grid2" 
  dataview.bind="dataviewObj" 
  grid.bind="gridObj"
  column-definitions.bind="columnDefinitions" 
  grid-options.bind="gridOptions" 
  dataset.bind="dataset">
</aurelia-slickgrid>
```

##### ViewModel
Hook yourself to the `Changed` event of the bindable `grid` object.
```javascript
export class GridEditorComponent {
  gridObjChanged(grid) {
    this.gridObj = grid;
  }
}
```

#### How to use Grid/Dataview Events
Once the `Grid` and `DataView` are ready (via `changed` bindable events), you can subscribe to any [SlickGrid Events (click to see the full list)](https://github.com/6pac/SlickGrid/wiki/Grid-Events). See below for the `gridChanged(grid)` and `dataviewChanged(dataview)` functions. 
- The `GridExtraUtils` is to bring easy access to common functionality like getting a `column` from it's `row` and `cell` index.
- The example shown below is subscribing to `onClick` and ask the user to confirm a delete, then will delete it from the `DataView`. 
- Technically, the `Grid` and `DataView` are created at the same time by `Aurelia-Slickgrid`, so it's ok to call the `dataViewObj` within some code of the `gridObjChanged()` function since `DataView` object will already be available at that time.

**Note** The example below is demonstrated with `bind` with event `Changed` hook on the `grid` and `dataview` objects. However you can also use the `EventAggregator` as shown earlier. It's really up to you to choose the way you want to call these objects.

##### ViewModel
```javascript
import { inject, bindable } from 'aurelia-framework';
import { Editors, Formatters, GridExtraUtils } from 'aurelia-slickgrid';

export class GridEditorComponent {
  @bindable() gridObj: any;
  @bindable() dataviewObj: any;
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset: any[];  
  dataviewObj: any;
  onCellChangeSubscriber: any;
  onCellClickSubscriber: any;

  constructor(private controlService: ControlAndPluginService) {
    // define the grid options & columns and then create the grid itself
    this.defineGrid();
  }

  detached() {
    // don't forget to unsubscribe to the Slick Grid Events
    this.onCellChangeSubscriber.unsubscribe();
    this.onCellClickSubscriber.unsubscribe();
  }

  defineGrid() {
    this.columnDefinitions = [
      { id: 'delete', field: 'id', formatter: Formatters.deleteIcon, maxWidth: 30 }
      // ...
    ];

    this.gridOptions = {
      editable: true,
      enableCellNavigation: true,
      autoEdit: true
    };
  }

  // with bindable Dataview and Changed event
  dataviewObjChanged(dataview) {
    this.dataviewObj = dataview;
  }

  // with bindable Grid and Changed event
  gridObjChanged(grid) {
    this.gridObj = grid;
    this.subscribeToSomeGridEvents(grid);
  }

  subscribeToSomeGridEvents(grid) {
    this.onCellChangeSubscriber = grid.onCellChange.subscribe((e, args) => {
      console.log('onCellChange', args);
      // for example, CRUD with WebAPI calls
    });

    this.onCellClickSubscriber = grid.onClick.subscribe((e, args) => {
      const column = GridExtraUtils.getColumnDefinitionAndData(args);

      if (column.columnDef.id === 'delete') {
        if (confirm('Are you sure?')) {
          this.dataviewObj.deleteItem(column.dataContext.id);
          this.dataviewObj.refresh();
        }
      }
    });
  }
}
```

### 3. Example with Event Aggregators
Aurelia-Slickgrid (starting with version `1.3.x`) have the following Events that you can subscribe to with an Event Aggregator:
- `onDataviewCreated`
- `onGridCreated`
- `onBeforeGridCreate`
- `onBeforeGridDestroy`
- `onAfterGridDestroyed`

##### ViewModel
```javascript
gridCreatedSubscriber: Subscription;
gridBeforeCreationSubscriber: Subscription;

constructor(private ea: EventAggregator) {
  this.gridCreatedSubscriber = ea.subscribe('onGridCreated', (grid) => {
    this.gridObj = grid;
  });
  this.gridBeforeCreationSubscriber = ea.subscribe('onBeforeGridDestroy', (resp) => {
    console.log('onBeforeGridDestroy', resp);
  });
}

detached() {
  this.gridCreatedSubscriber.dispose();
  this.gridBeforeCreationSubscriber.dispose();
}
```
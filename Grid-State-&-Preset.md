##### updated doc to `2.x` version

#### index
- [Description](/ghiscoding/aurelia-slickgrid/wiki/Grid-State-&-Preset#descriptions)
- [Grid State](/ghiscoding/aurelia-slickgrid/wiki/Grid-State-&-Preset#grid-state-1)
- [Grid Presets](/ghiscoding/aurelia-slickgrid/wiki/Grid-State-&-Preset#grid-presets)
- [Grid State Events](/ghiscoding/aurelia-slickgrid/wiki/Grid-State-&-Preset#grid-state-events)

### Demo
Look at your developer console before leaving the page
#### Regular grid
[Demo Page](https://ghiscoding.github.io/aurelia-slickgrid/#/slickgrid/example4) / [Demo Component](/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/examples/slickgrid/example4.ts)

#### with Backend Service
[Demo Page](https://ghiscoding.github.io/aurelia-slickgrid/#/slickgrid/example6) / [Demo Component](/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/examples/slickgrid/example6.ts)

### Descriptions
#### Grid State
The `Grid State` are what we defined as the currently used `Columns` / `Filters` / `Sorters` / `Pagination` of the actual grid (pagination is only returned when used in combo with the Backend Service API). 
#### Presets
Presets can be used to preset a grid with certain `Columns` / `Filters` / `Sorters` / `Pagination`. When we say `Columns`, we actually mean their size, order position and visibility (shown/hidden) in the grid. 
#### Combining the two together
So basically, the idea is to save the `Grid State` in Local Storage (or DB) before the grid gets destroyed and once we come back to that same page we can preset the grid with the exact same state as it was before leaving the page (just like if we were doing a forward/back button with browser history).

## Grid State
You can get the `Grid State` at any point in time. However if you wish to save the grid state before leaving the page and store that in Local Storage, then the best way is to use the `detached()` of your ViewModel.

##### View
```html
<aurelia-slickgrid 
    grid-id="gridId" 
    column-definitions.bind="columnDefs" 
    grid-options.bind="gridOptions" 
    dataset.bind="myDataset"
    asg-on-aurelia-grid-created.delegate="aureliaGridReady($event.detail)">
  </aurelia-slickgrid>
```

##### ViewModel
```javascript
import { AureliaGridInstance, GridState } from 'aurelia-slickgrid';

export class GridExample {
  aureliaGrid: AureliaGridInstance;

  aureliaGridReady(aureliaGrid: any) {
    this.aureliaGrid = aureliaGrid;
  }

  attached() {
    // populate the grid
  }

  detached() {
    this.saveCurrentGridState()
  }

  // you can save it to Local Storage of DB in this call
  saveCurrentGridState() {
    const gridState: GridState = this.aureliaGrid.gridStateService.getCurrentGridState();
    console.log('Leaving page with current grid state', gridState);
  }
}
```

### Using Grid Presets & Filter SearchTerm(s)
What happens when we use the grid `presets` and a [Filter Default SearchTerms](/ghiscoding/aurelia-slickgrid/wiki/Select-Filter#default-search-terms)? In this case, the `presets` will win over filter `searchTerms`. The cascading order of priorities is the following
1. Do we have any `presets`? Yes use them, else go to step 2
2. Do we have any Filter `searchTerms`? Yes use them, else go to step 3
3. No `presets` and no `searchTerms`, load grid with default grid & column definitions

## Grid Presets
### Structure
The current structure of a Grid Presets is the following
```javascript
export interface CurrentColumn {
  columnId: string;
  cssClass?: string;
  headerCssClass?: string;
  width?: number;
}
export interface CurrentFilter {
  columnId: string;
  operator?: OperatorType | OperatorString;
  searchTerms?: SearchTerm[];
}
export interface CurrentSorter {
  columnId: string;
  direction: SortDirection | SortDirectionString;
}
export interface GridState {
  columns?: CurrentColumn[] | null;
  filters?: CurrentFilter[] | null;
  sorters?: CurrentSorter[] | null;
  pagination?: {
    pageNumber: number;
    pageSize: number;
  };
}
```

#### Example
For example, we can set `presets` on a grid like so:

**ViewModel**
```javascript
import { AureliaGridInstance, GridState } from 'aurelia-slickgrid';

export class GridDemoComponent {
  aureliaGrid: AureliaGridInstance;

  aureliaGridReady(aureliaGrid: any) {
    this.aureliaGrid = aureliaGrid;
  }

  attached() {
    this.columnDefinitions = [
      { id: 'name', name: 'Name', field: 'name', filterable: true, sortable: true, sortable: true },
      { id: 'duration', name: 'Duration', field: 'duration', filterable: true, sortable: true },
      { id: 'complete', name: '% Complete', field: 'percentComplete', filterable: true, sortable: true },
    ];

    this.gridOptions = {
      enableFiltering: true,

      // use columnDef searchTerms OR use presets as shown below
      presets: {
        // the column position in the array is very important and represent
        // the position that will show in the grid
        columns: [
          { columnId: 'duration', width: 88, headerCssClass: 'customHeaderClass' },
          { columnId: 'complete', width: 57 }
        ],
        filters: [
          { columnId: 'duration', searchTerms: [2, 22, 44] },
          { columnId: 'complete', searchTerm: '>5' }
        ],
        sorters: [
          { columnId: 'duration', direction: 'DESC' },
          { columnId: 'complete', direction: 'ASC' }
        ],

        // with Backend Service ONLY, you can also add Pagination info
        pagination: { pageNumber: 2, pageSize: 20 }
      }
    };
}
```

### Grid State Events
There are 2 ways of subscribing to GridState Service event changed.
1. Through `asg-on-grid-state-service-changed` dispatched event
2. Through `gridStateService:changed` Event Aggregator 

Examples
#### 1. `asg-on-grid-state-service-changed` dispatched event
##### View
```html
<aurelia-slickgrid grid-id="grid1" dataview.bind="dataview" grid.bind="gridObj" 
    dataset.bind="dataset"
    grid-options.bind="gridOptions" 
    column-definitions.bind="columnDefinitions"
    asg-on-aurelia-grid-created.delegate="aureliaGridReady($event.detail)"
    asg-on-grid-state-service-changed.delegate="gridStateChanged($event.detail)">
  </aurelia-slickgrid>
```
##### ViewModel (recommended way)
```javascript
export class Example {
  gridStateChanged(gridState) {
    console.log(gridState);
  }
}
```

#### 2. Through `gridStateService:changed` Event Aggregator 
##### ViewModel
```javascript
import { autoinject } from 'aurelia-framework';
import { Subscription, EventAggregator } from 'aurelia-event-aggregator';
import { AureliaGridInstance, GridStateChange } from 'aurelia-slickgrid';

@autoinject()
export class Example {
  aureliaGrid: AureliaGridInstance;
  subscriber: Subscription;

  constructor(private ea: EventAggregator) {
    this.subscriber = this.ea.subscribe('gridStateService:changed', (data: GridStateChange) => console.log(data));
  }

  aureliaGridReady(aureliaGrid: AureliaGridInstance) {
    this.aureliaGrid = aureliaGrid;
  }

  detached() {
    // don't forget to dispose of the subscriber
    this.subscriber.dispose();
  }
}
```
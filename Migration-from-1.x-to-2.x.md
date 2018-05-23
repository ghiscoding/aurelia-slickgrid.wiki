Migration Changes Guide from version `1.x` to `2.x` 

#### Services
- Aurelia-Slickgrid Services are no longer Singleton and are no longer available as Dependency Injection (DI) anymore, they are instead available in the Aurelia Grid Instance that can be obtained by the `onAureliaGridCreated` Event Aggregator (or Event Dispatch)
   - **not finalized**, we will see when we get there (discussion is all in #36)
- `GridExtraService` got renamed to `GridService`
- `GroupingAndColspanService` got renamed to `GroupingService`
- `ControlAndPluginService` got renamed to `PluginService`
   - **not finalized** this might end up being split into 2 Services
- `GridExtraUtil` no longer exist, the only function (`getColumnDefinitionAndData()`) that was in it, got moved into the `GridService` and renamed
   - the function `getColumnDefinitionAndData` got renamed to `getColumnFromEventArguments`


#### Column Definitions

#### Grid Options
- For consistencies, all **Grid Menu** `showX` flags were renamed to `hideX` to align with some of the SlickGrid `hideX` ones
  - Since these flags are now inverse, please do not forget to also inverse your `boolean` value
  - `showClearAllFiltersCommand` renamed to `hideClearAllFiltersCommand`
  - `showClearAllSortingCommand` renamed to `hideClearAllSortingCommand`
  - `showExportCsvCommand` renamed to `hideExportCsvCommand`
  - `showExportTextDelimitedCommand` renamed to `hideExportTextDelimitedCommand`
  - `showRefreshDatasetCommand` renamed to `hideRefreshDatasetCommand`
  - `showToggleFilterCommand` renamed to `hideToggleFilterCommand`
- `exportWithFormatter` is no longer available directly in the Grid Options, it is now under `exportOptions` Grid Options (see [below](https://github.com/ghiscoding/aurelia-slickgrid/wiki/Migration-from-1.x-to-2.x#exportwithformatter-flag))

#### Backend Service API
- For `BackendServiceApi`, the `service` property now as to contain a `new` instance of the Backend Service that you want to use (`GraphqlService` or `GridOdataService`). See explanation [below](/ghiscoding/aurelia-slickgrid/wiki/Migration-from-1.x-to-2.x#backend-service-api---service-with-new)
- All 3 `onX` service methods were renamed `processOnX` to remove confusion with `onX` Event Emitters of the same names
   - this will **not** concern you unless you built your own custom Backend Service API (if you are not using Graphql or GridOdata services)
   - `onFilterChanged` was renamed to `processOnFilterChanged`
   - `onPaginationChanged` was renamed to `processOnPaginationChanged`
   - `onSortChanged` was renamed to `processOnSortChanged`

##### Backend Service API - service with `new` 
###### Before
```javascript
export class MyGrid {
  constructor(private graphqlService: GraphqlService, private i18n: I18N) {
  }
    this.gridOptions = {
      backendServiceApi: {
        service: this.graphqlService,
        preProcess: () => this.displaySpinner(true),
        process: (query) => this.getCustomerApiCall(query),
        postProcess: (result: GraphqlResult) => this.displaySpinner(false)
      }
    };
```
###### After

```diff
export class MyGrid {
-  constructor(private graphqlService: GraphqlService, private i18n: I18N) {
+  constructor(private i18n: I18N) {
  }
    this.gridOptions = {
      backendServiceApi: {
-        service: this.graphqlService,
+        service: new GraphqlService(),
        preProcess: () => this.displaySpinner(true),
        process: (query) => this.getCustomerApiCall(query),
        postProcess: (result: GraphqlResult) => this.displaySpinner(false)
      },
      params: {
        i18: this.translate
      }
    };
```

##### `exportWithFormatter` flag 

Previously available directly in the grid options but is now accessible **only** from the `exportOptions` property
###### Before
```javascript
this.gridOptions = {
  exportWithFormatter: true
};
```
###### After
```diff
this.gridOptions = {
-  exportWithFormatter: true
  exportOptions: {
+    exportWithFormatter: false,
  }
};
```

#### SingleSelect & MultipleSelect Filters, `selectOptions` removed
This was already renamed long time ago but was still available. It is now removed, if you have any references simply change `selectOptions` to `collection`
##### Before
```javascript
// column definitions
this.columnDefinitions = [
  { 
     id: 'isActive', name: 'Is Active', field: 'isActive', 
     type: FieldType.boolean,
     filterable: true,
     filter: {
       selectOptions: [ { value: '', label: '' }, { value: true, label: 'true' }, { value: false, label: 'false' } ],
       type: FilterType.multipleSelect,
       searchTerms: [], // default selection
     }
  }
];
```
##### After
```diff
// column definitions
this.columnDefinitions = [
  { 
     id: 'isActive', name: 'Is Active', field: 'isActive', 
     type: FieldType.boolean,
     filterable: true,
     filter: {
-       selectOptions: [ { value: '', label: '' }, { value: true, label: 'true' }, { value: false, label: 'false' } ],
+       collection: [ { value: '', label: '' }, { value: true, label: 'true' }, { value: false, label: 'false' } ],
       type: FilterType.multipleSelect,
       searchTerms: [], // default selection
     }
  }
];
```

#### BackendService `initOptions` removed 
This `initOptions` function that was available in the `BackendService` is now removed and should be replaced by the `init` function.

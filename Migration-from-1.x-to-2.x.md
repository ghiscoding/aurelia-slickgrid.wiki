Migration Changes Guide from version `1.x` to `2.x` 

- Aurelia-Slickgrid Services are not available as Dependency Injection (DI) anymore, they are instead available in the Aurelia Grid Instance that can be obtained by the `onAureliaGridCreated` Event Aggregator (or Event Dispatch)
   - **not finalized**, we will see when we get there (discussion is all in #36)
- `GridExtraService` got renamed to `GridService`
- `GroupingAndColspanService` got renamed to `GroupingService`
- `ControlAndPluginService` got renamed to `PluginService`
   - **not finalized** this might end up being split into 2 Services
- For `BackendServiceApi`, the `service` property now as to contain a `new` instance of the Backend Service that you want to use (`GraphqlService` or `GridOdataService`) like so
##### Before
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
##### After

```diff
export class MyGrid {
-  constructor(private graphqlService: GraphqlService, private i18n: I18N) {
+  constructor(private i18n: I18N) {
  }
    this.gridOptions = {
      backendServiceApi: {
-        service: this.graphqlService,
+        service: new GraphqlService(this.i18n),
        preProcess: () => this.displaySpinner(true),
        process: (query) => this.getCustomerApiCall(query),
        postProcess: (result: GraphqlResult) => this.displaySpinner(false)
      }
    };
```

#### `exportWithFormatter` flag 
Previously available directly in the grid options but is now accessible **only** from the `exportOptions` property
##### Before
```javascript
this.gridOptions = {
  exportWithFormatter: true
};
```
##### After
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

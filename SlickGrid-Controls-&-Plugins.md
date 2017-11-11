#### Index
- [Column Picker](ghiscoding/aurelia-slickgrid/wiki/SlickGrid-Controls-%26-Plugins/_edit#column-picker)
- [Row Selection](ghiscoding/aurelia-slickgrid/wiki/SlickGrid-Controls-%26-Plugins/_edit#row-selection)
- [Register a Plugin](ghiscoding/aurelia-slickgrid/wiki/SlickGrid-Controls-&-Plugins#register-a-plugin)

## Column Picker
Enable by default and provides the list of available fields by simply doing a `right+click` over any column header, you can then hide/show the column(s) you want. 

#### Grid Options
To enable/disable the Column Picker, simply call the `enableColumnPicker` flag in the Grid Options (enable by default).
```javascript
this.gridOptions = {
  enableColumnPicker: true
}
```
#### Sample
![Column Picker](https://github.com/ghiscoding/aurelia-slickgrid/blob/master/screenshots/column-picker.png)

## Row Selection
Provide a way to do row selection and do actions with an Event callback function.

#### Grid Options
To enable/disable Row(s) Selection, you can call the `enableRowSelection` flag in the Grid Options. You could also choose to select the active row (`false` by default) by calling `rowSelection: { selectActiveRow: true; }`
```javascript
this.gridOptions = {
  enableRowSelection: true,
  rowSelection: {
    selectActiveRow: true;
  }
}
```

#### Event
You can `subscribe` to a SlickGrid Event (not an `Observable`) named `onSelectedRowsChanged` and hook a callback function to it. 
```javascript
// args is an object returning: { rows: number[] }
grid.onSelectedRowsChanged.subscribe((e, args) => {
  console.log('onSelectedRowsChanged', args);
});
```
Refer to the [Wiki - Grid On Events](https://github.com/ghiscoding/aurelia-slickgrid/wiki/Grid-&-DataView-Events) to know how to connect an Event.

## Register a Plugin
You can register a Plugin or multiple Plugins by calling `registerPlugins` from the Grid Options. The property accept a single Plugin or an array of Plugins.

#### Grid Option
To enable/disable Row(s) Selection, you can call the `enableRowSelection` flag in the Grid Options. You could also choose to select the active row (`false` by default) by calling `rowSelection: { selectActiveRow: true; }`
```javascript
this.gridOptions = {
  registerPlugins: myPlugin
}
```
OR multiple Plugins
```javascript
this.gridOptions = {
  registerPlugins: [myPlugin1, myPlugin2]
}
```

##### updated doc to `1.x` version

#### index
* [How to Use Inline Editors](/ghiscoding/aurelia-slickgrid/wiki/Editors#how-to-use-inline-editors)
* [Perform an Action after Inline Edit](/ghiscoding/aurelia-slickgrid/wiki/Editors#perform-an-action-after-inline-edit)
* [Inline onClick Action Editor (icon click)](/ghiscoding/aurelia-slickgrid/wiki/Editors#inline-onclick-editor-icon-click)
* [Select (single/multi) Editors](/ghiscoding/aurelia-slickgrid/wiki/Editors#select-editors)
* [Custom Editor](/ghiscoding/aurelia-slickgrid/wiki/Editors#custom-editor)

## Inline Editors
`Aurelia-Slickgrid` ships with a few default inline editors (checkbox, dateEditor, float, integer, text, longText). You can see the full list [here](/ghiscoding/aurelia-slickgrid/tree/master/aurelia-slickgrid/src/aurelia-slickgrid/editors). 

**Note:** For the Float Editor, you can provide decimal places with `params: { decimalPlaces: 2 }` to your column definition else it will be 0 decimal places by default.

### Demo
[Demo Page](https://ghiscoding.github.io/aurelia-slickgrid/#/slickgrid/example3) / [Demo ViewModel](https://github.com/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/examples/slickgrid/example3.ts)

### How to use Inline Editors
Simply call the editor in your column definition with the `Editors` you want, as for example (`editor: { model: Editors.text }`). Here is an example with a full column definition:
```javascript 
this.columnDefinitions = [      
  { id: 'title', name: 'Title', field: 'title', type: FieldType.string, editor: { model: Editors.longText } },
  { id: 'duration', name: 'Duration (days)', field: 'duration', type: FieldType.number, editor: { model: Editors.text } },
  { id: 'complete', name: '% Complete', field: 'percentComplete', type: FieldType.number, editor: { model: Editors.integer } },
  { id: 'start', name: 'Start', field: 'start', type: FieldType.date, editor: { model: Editors.date } },
  { id: 'finish', name: 'Finish', field: 'finish', type: FieldType.date, editor: { model: Editors.date } },
  { id: 'effort-driven', name: 'Effort Driven', field: 'effortDriven', formatter: Formatters.checkmark, type: FieldType.number, editor: { model: Editors.checkbox } }
];
```

#### Editor Output Type
You could also define an `outputType` to an inline editor. The only built-in Editor with this functionality for now is the `dateEditor`. For example, on a date field, we can call this `outputType: fieldType.dateIso` (by default it uses `dateUtc` as the output):
```javascript
this.columnDefinitions = [  
 { id: 'start', name: 'Start', field: 'start', 
   type: FieldType.date, 
   editor: { model: Editors.date }, outputType: fieldType.dateIso 
  }
];
```

### Perform an action After Inline Edit
#### Recommended way
What is ideal is to bind to a SlickGrid Event, for that you can take a look at this [Wiki - On Events](/ghiscoding/aurelia-slickgrid/wiki/Grid-&-DataView-Events)

#### Not the recommended way
You could also, perform an action after the item changed event with `onCellChange`. However, this is not the recommended way, since it would require to add a `onCellChange` on every every single column definition. 

## Inline OnClick Action Editor (icon click)
Instead of an inline editor, you might want to simply click on an edit icon that could call a modal window, or a redirect URL, or whatever you wish to do. For that you can use the inline `onCellClick` event and define a callback function for the action (you could also create your own [Custom Formatter](https://github.com/ghiscoding/aurelia-slickgrid/wiki/Formatters)). 
- The `Formatters.editIcon` will give you a pen icon, while a `Formatters.deleteIcon` is an "x" icon
```javascript
this.columnDefinitions = [
   {
      id: 'edit', field: 'id',
      formatter: Formatters.editIcon,
      maxWidth: 30,
      onCellClick: (args: OnEventArgs) => {
        console.log(args);
      }
   },
   // ...
];
```
The `args` returned to the `onCellClick` callback is of type `OnEventArgs` which is the following:
```javascript
{
  columnDef: Column;
  dataContext: any;  // basically the row data
  dataView: any;
  grid: any;
  gridDefinition: GridOption;
}
```

### Select Editors
The library ships with two select editors: [singleSelectEditor](https://github.com/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/aurelia-slickgrid/editors/singleSelectEditor.ts) and the [multipleSelectEditor](https://github.com/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/aurelia-slickgrid/editors/multipleSelectEditor.ts). Both support the [multiple-select](https://github.com/ghiscoding/aurelia-slickgrid/tree/master/aurelia-slickgrid/assets/lib/multiple-select) library, but fallback to the bootstrap form-control style if you decide to exclude this library from your build. These editors will work with a list of foreign key values (custom structure not supported) and can be displayed properly with the [collectionFormatter](https://github.com/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/aurelia-slickgrid/formatters/collectionFormatter.ts). [example 3](https://github.com/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/examples/slickgrid/example3.ts) has all the details for you to get started with these editors. Finally, the select editor collection can be filtered similar to the select filters. See https://github.com/ghiscoding/aurelia-slickgrid/wiki/Select-Filter#collection-filterbysortby for more details and remember to use `columnDef.params` instead of `columnDef.filter` 

### Custom Editor
To create a Custom Editor, simply create a `class` following the [Editor interface](/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/aurelia-slickgrid/models/editor.interface.ts). For an example, you can take a look at the built-in [textEditor](/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/aurelia-slickgrid/editors/textEditor.ts) or for an example with dependency injection take a look at the [dateEditor](/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/aurelia-slickgrid/editors/dateEditor.ts). You can also take a look at the official [SlickGrid Custom Editor](https://github.com/6pac/SlickGrid/wiki/Writing-custom-cell-editors) documentation.

**To use dependency injection with an `Editor` make sure your aurelia dependencies are before the `args` constructor parameter. `args` must be the last parameter in your constructor because we wrap all `Editors` in Aurelia's `Factory` resolver so DI can work with slickgrid `Editors`** 

Once you are done with the class, just reference it's class name as the `editor`, for example:
##### Class implementing Editor
```javascript
export class IntegerEditor implements Editor {
  constructor(private args: any) {
    this.init();
  }

  init(): void {}
  destroy() {}
  focus() {}
  loadValue(item: any) {}
  serializeValue() {}
  applyValue(item: any, state: any) {}
  isValueChanged() {}
  validate() {}
}
```

##### Use it in your Column Definition
```javascript
this.columnDefinitions = [
   {
      id: 'edit', field: 'id',
      editor: myCustomEditor
   },
   // ...
];
```
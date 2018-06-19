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
 { 
   id: 'start', name: 'Start', field: 'start', 
   type: FieldType.date, 
   editor: { model: Editors.date }, outputType: fieldType.dateIso 
  }
];
```

### Perform an action After Inline Edit
#### Recommended way
What is ideal is to bind to a SlickGrid Event, for that you can take a look at this [Wiki - On Events](/ghiscoding/aurelia-slickgrid/wiki/Grid-&-DataView-Events)

#### Not recommended
You could also, perform an action after the item changed event with `onCellChange`. However, this is not the recommended way, since it would require to add a `onCellChange` on every every single column definition. 

## OnClick Action Editor (icon click)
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
export interface OnEventArgs {
  row: number;
  cell: number;
  columnDef: Column;
  dataContext: any;
  dataView: any;
  grid: any;
  gridDefinition: GridOption;
}
```

### Select Editors
The library ships with two select editors: [singleSelectEditor](/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/aurelia-slickgrid/editors/singleSelectEditor.ts) and the [multipleSelectEditor](/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/aurelia-slickgrid/editors/multipleSelectEditor.ts). Both support the [multiple-select](/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/assets/lib/multiple-select/multiple-select.js) library, but fallback to the bootstrap form-control style if you decide to exclude this library from your build. These editors will work with a list of foreign key values (custom structure not supported) and can be displayed properly with the [collectionFormatter](/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/aurelia-slickgrid/formatters/collectionEditorFormatter.ts). [example 3](https://ghiscoding.github.io/aurelia-slickgrid/#/slickgrid/example3) has all the details for you to get started with these editors.

Here's an example with a `collection`, `collectionFilterBy` and `collectionSortBy`

```javascript
this.columnDefinitions = [
  {
    id: 'prerequisites', name: 'Prerequisites', field: 'prerequisites',
    type: FieldType.string,
    editor: {
      model: Editors.multipleSelect,
      collection: Array.from(Array(12).keys()).map(k => ({ value: `Task ${k}`, label: `Task ${k}` })),
      collectionSortBy: {
        property: 'label',
        sortDesc: true
      },
      collectionFilterBy: {
        property: 'label',
        value: 'Task 2'
      }
    }
  }
];
```

### Custom Inline Editor
To create a Custom Editor, you need to create a `class` that will extend the [`Editors` interface](/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/aurelia-slickgrid/models/editor.interface.ts) and then use it in your grid with `editor: myCustomEditor` and that should be it. 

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
For Custom Editor class example, take a look at [custom-inputEditor.ts](/ghiscoding/aurelia-slickgrid/blob/master/aurelia-slickgrid/src/examples/slickgrid/custom-inputEditor.ts)

```javascript
this.columnDefinitions = [
  {
    id: 'title2', name: 'Title, Custom Editor', field: 'title',
    type: FieldType.string,
    editor: {
      model: Editors.custom,        // use the "custom" type
      customEditor: CustomInputEditor // reference your custom editor class
    },
  }
];
```
### Demo

#### Context Menu with Grouping
[Grouping Demo](https://ghiscoding.github.io/aurelia-slickgrid/#/slickgrid/example13) / [Demo Component](/ghiscoding/aurelia-slickgrid/blob/master/src/examples/slickgrid/example13.ts)

#### Custom Context Menu
[Context Menu Demo](https://ghiscoding.github.io/aurelia-slickgrid/#/slickgrid/example24) / [Demo Component](/ghiscoding/aurelia-slickgrid/blob/master/src/examples/slickgrid/example24.ts)

### Description
A Context Menu is triggered by a mouse right+click and can show a list of Commands (execute a command) and/or Options (to change the value of a field). The lib comes with a default list of custom internal commands (copy cell, export, grouping commands). 

### Default Usage
#### with Commands 
Technically, it's enabled by default (copy, export) and so you don't have anything to do to enjoy it. However, if you want to customize the content of the Context Menu, then continue reading.
```ts
this.gridOptions = {
  enableFiltering: true,
  enableContextMenu: true, // enabled by default 
  contextMenu: {
    hideCloseButton: false,
    commandTitle: 'Commands', // optional, add title
    commandItems: [
      'divider',
      { divider: true, command: '', positionOrder: 60 },
      { 
        command: 'command1', title: 'Command 1', positionOrder: 61,
        // you can use the "action" callback and/or use "onCommand" callback from the grid options, they both have the same arguments
        action: (e, args) => {
          console.log(args.dataContext, args.column); // action callback.. do something
        }
      },
      { command: 'help', title: 'HELP', iconCssClass: 'fa fa-question-circle', positionOrder: 62 }
    ],
  }
};
```

#### with Options
```ts
this.gridOptions = {
  contextMenu: {
    hideCloseButton: false,
    optionTitle: 'Change Priority', // optional, add title
    optionItems: [       
      { option: true, title: 'True', iconCssClass: 'fa fa-check-square-o' },
      { option: false, title: 'False', iconCssClass: 'fa fa-square-o' },
      { divider: true, command: '', positionOrder: 60 },
    ],
    // you can use the "action" callback and/or use "onOptionSelected" callback from the grid options, they both have the same arguments
    onOptionSelected: (e, args) = {
      const columnDef = args.columnDef;
      const command = args.command;
      const dataContext = args.dataContext;

      switch (command) {
        case 'command1': alert('Command 1'); break;
        case 'command2': alert('Command 2'); break;
      }
    }
  }
};
```

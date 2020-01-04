You might find yourself re-using the same configurations over and over, in that case we got you covered. You can change any of the global options directly in the `main.js` (or `main.ts`) through a config as shown below:

**Note:** make sure to never assign directly to the grid options since that would override the entire [default global grid options](https://github.com/ghiscoding/aurelia-slickgrid/blob/master/src/aurelia-slickgrid/global-grid-options.ts). For example, never do `config.options = { enableFiltering: true };` since this would remove **all** global grid options and that would have unpredicted behaviors. 

```ts
export function configure(aurelia) {
  aurelia.use.standardConfiguration().developmentLogging();

  aurelia.use.plugin('aurelia-slickgrid', config => {
    // change any of the default global options
    // for example we can change the Grid Menu (hamburger menu) default icon 
    config.options.gridMenu.iconCssClass = 'fa fa-ellipsis-v';
  });

  aurelia.start().then(() => aurelia.setRoot('app'));
}
```
##### or with aurelia-webpack-plugin 2.0 :
```ts
export function configure(aurelia) {
  aurelia.use.standardConfiguration().developmentLogging();

  aurelia.use.plugin(PLATFORM.moduleName('aurelia-slickgrid'), config => {
    // change any of the default global options
    // for example we can change the Grid Menu (hamburger menu) default icon 
    config.options.gridMenu.iconCssClass = 'fa fa-ellipsis-v';
  });

  aurelia.start().then(() => aurelia.setRoot(PLATFORM.moduleName('app')));
}
```

##### or even better with the spread operator
We can use the spread operator to change a few properties without affecting the default global options. 

```ts
export function configure(aurelia) {
  aurelia.use.standardConfiguration().developmentLogging();

  aurelia.use.plugin(PLATFORM.moduleName('aurelia-slickgrid'), config => {
    // change any of the default global options
    config.options = {
      ...config.options,
      autoResize: {
        containerId: 'app-content-container',
        sidePadding: 15
      },
      enableAutoResize: true,
    }
  });

  aurelia.start().then(() => aurelia.setRoot(PLATFORM.moduleName('app')));
}
```

### List of Global Options
For the complete list of available Grid Option, you can take a look at the [Default Grid Options](/ghiscoding/aurelia-slickgrid/blob/master/src/aurelia-slickgrid/global-grid-options.ts) file and/or technically any of the options from the [grid options - interface](/ghiscoding/aurelia-slickgrid/blob/master/src/aurelia-slickgrid/models/gridOption.interface.ts) are configurable. 
<a name="step1"></a>
### 1. Install NPM Package
Install the `Aurelia-Slickgrid`, `Slickgrid`, `Bootstrap 3.x`, `Font-Awesome` and `jQuery 3.x` NPM packages with
```bash
npm install --save aurelia-slickgrid rxjs jquery bootstrap font-awesome
# or with yarn add
```

<a name="step2"></a>
### 2. Modify the `.aurelia-cli.json` file
Then modify your `.aurelia-cli.json` file with the following Styles and Scripts:

**Note:** The `Scripts` section includes every single controls/plugins, however if you wish to exclude some of them since you might never use some functionalities then just don't include them (for example if you never want to use the column picker, then just delete the `slick.columnpicker.js` file from the `Scripts` list).

```json
"styles": [
    "../node_modules/bootstrap/dist/css/bootstrap.css",
    "../node_modules/font-awesome/css/font-awesome.css",
    "styles.css"
],
"scripts": [
    "../node_modules/jquery/dist/jquery.js",
    "../node_modules/bootstrap/dist/js/bootstrap.js",
    "../node_modules/slickgrid/lib/jquery-ui-1.11.3.js",
    "../node_modules/slickgrid/lib/jquery.event.drag-2.3.0.js"
],
```

<a name="step3"></a>
### 3. CSS / SASS Styles
Load the default Bootstrap theme style and/or customize it to your taste (customization requires SASS)

#### CSS
Default compiled `css` (if you use the plain Bootstrap Theme CSS, you could simply add it to your `.aurelia-cli.json` file and be done with it).

**Note:** If you are also using `Bootstrap-SASS`, then there is no need to include the `bootstrap.css` in the `styles: []` section.

```json
"styles": [
    "../node_modules/bootstrap/dist/css/bootstrap.css",
    "../node_modules/font-awesome/css/font-awesome.css",
    "styles.css",
    "../node_modules/aurelia-slickgrid/styles/css/slickgrid-theme-bootstrap.css"
],
```

#### SASS (scss)
You could also compile the SASS files with your own customization, for that simply take any of the [_variables.scss](https://github.com/ghiscoding/aurelia-slickgrid/blob/master/dist/styles/sass/_variables.scss) (without the `!default` flag) variable file and make sure to import the Bootstrap Theme afterward. For example, you could modify your `style.scss` with the following changes:

```scss
/* for example, let's change the mouse hover color */
$cell-odd-background-color: lightyellow;
$selected-hover-color: lightgreen;

/* make sure to add the @import the SlickGrid Bootstrap Theme AFTER the variables changes */
@import '../node_modules/aurelia-slickgrid/styles/sass/slickgrid-theme-bootstrap.scss';
```

<a name="step4"></a>
### 4. Include it in your App Module

Include `AureliaSlickgridModule` in your App Module (app.module.ts)
```javascript
import { AureliaSlickgridModule } from 'aurelia-slickgrid';

@NgModule({
  declarations: [AppComponent],
  imports: [AureliaSlickgridModule],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
And finally use it your code, for example let's create a `grid-basic.component.html` example.
```html
<div class="container">
  <aurelia-slickgrid gridId="grid1"
            [columnDefinitions]="columnDefinitions"
            [gridOptions]="gridOptions"
            [dataset]="dataset">
  </aurelia-slickgrid>
</div>
```

<a name="step5"></a>
### 5. Create a basic grid
and then configure the Column Definitions, Grid Options and pass a Dataset to the grid:
```javascript
import { Component, OnInit } from '@aurelia/core';
import { Column, GridOption } from 'aurelia-slickgrid';

@Component({
  templateUrl: './grid-basic.component.html'
})
export class GridBasicComponent implements OnInit {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset: any[];

  ngOnInit(): void {
    this.columnDefinitions = [
      { id: 'title', name: 'Title', field: 'title', sortable: true },
      { id: 'duration', name: 'Duration (days)', field: 'duration', sortable: true },
      { id: '%', name: '% Complete', field: 'percentComplete', sortable: true },
      { id: 'start', name: 'Start', field: 'start' },
      { id: 'finish', name: 'Finish', field: 'finish' },
      { id: 'effort-driven', name: 'Effort Driven', field: 'effortDriven', sortable: true }
    ];
    this.gridOptions = {
      enableAutoResize: true,       // true by default
      enableCellNavigation: true
    };

    // fill the dataset with your data
    // VERY IMPORTANT, Aurelia-Slickgrid uses Slickgrid DataView which REQUIRES a unique "id" and it has to be lowercase "id" and be part of the dataset
    this.dataset = [];

    // for demo purpose, let's mock a 1000 lines of data
    for (let i = 0; i < 1000; i++) {
      const randomYear = 2000 + Math.floor(Math.random() * 10);
      const randomMonth = Math.floor(Math.random() * 11);
      const randomDay = Math.floor((Math.random() * 28));
      const randomPercent = Math.round(Math.random() * 100);

      this.dataset[i] = {
        id: i, // again VERY IMPORTANT to fill the "id" with unique values
        title: 'Task ' + i,
        duration: Math.round(Math.random() * 100) + '',
        percentComplete: randomPercent,
        start: `${randomMonth}/${randomDay}/${randomYear}`,
        finish: `${randomMonth}/${randomDay}/${randomYear}`,
        effortDriven: (i % 5 === 0)
      };
    }
  }
}
```

<a name="step6"></a>
### 6. Explore the Wiki page content
The last step is really to explore all the pages that are available in this Wiki, all the documentation will be place in here and so you should visit it often. For example a good starter is to look at the following
- all the `Grid Options` you can take a look at, [Wiki - Grid Options](/ghiscoding/aurelia-slickgrid/blob/master/src/app/modules/aurelia-slickgrid/models/gridOption.interface.ts)
- [Formatters](https://github.com/ghiscoding/aurelia-slickgrid/wiki/Formatters)

... and more to come
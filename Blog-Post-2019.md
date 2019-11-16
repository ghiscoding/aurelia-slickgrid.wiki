### Quick Introduction
Hello I'm Ghislain B., I live in Montreal Quebec in Canada, which is a French speaking province, and I speak both French and English almost every day (more on that later). We use Angular at work, that was not my choice, but my interest is still with Aurelia and I use it on all my personal projects. I also wrote a couple of plugins/libraries for Aurelia in hope of helping and growing the Aurelia community, and today I will talk about Aurelia-Slickgrid.

### What is Aurelia-Slickgrid?

It's basically a datagrid and it's a wrapper on top of the popular [SlickGrid](https://github.com/mleibman/SlickGrid) jQuery library (that's been around for well over 10 years). You might have heard about [Ag-Grid](https://www.ag-grid.com), well they basically got a big chunk of their ideas from SlickGrid when they started their library. Aurelia-Slickgrid offers a lot of the functionalities that Ag-Grid offers, except that it's totally open source and all features are available from the start. 

SlickGrid itself is described as "A lightning fast JavaScript grid/spreadsheet", it uses Virtual Rendering that makes it an extremely fast data grid, it can easily work with even a million row without sweating too much. Virtual Rendering will render what is visible on the screen and cache a few rows on top/bottom, when user starts scrolling up or down, it will render the necessary rows. 

### Little bit of History
At my work, nearly every project/applications, requires a datagrid for the business. We used SlickGrid a few years ago with plain jQuery (good old days), then we moved to AngularJS with [UI-Grid](http://ui-grid.info/) and finally upgraded to Angular 2+ but we quickly realized that there were not much free open source datagrid alternatives. There are of course libraries like [Ag-Grid](https://www.ag-grid.com/) and [KendoUI](https://www.telerik.com/kendo-ui) which offer basic grid features for free but their best features require licensing and can become quite expensive and our budget was near zero. 

So we decided at the time, that I spend a few days to just to find out if it was possible to use SlickGrid (a jQuery library) in Angular. After a few days playing around, Angular-Slickgrid was born and Aurelia-Slickgrid (which I had create a year earlier) was eventually rewritten. Fast-forward to today and both libraries are well alive and have had 2 major versions (3 in the case of Aurelia-Slickgrid) and are aligned in terms of functionalities. So the good thing about Angular is that whatever feature was added to Angular-Slickgrid (for work), was also added to Aurelia-Slickgrid and vice versa, they are both in sync in terms of functionalities. 

### Demos
You can start by taking a look at the [Bootstrap 3](https://ghiscoding.github.io/aurelia-slickgrid/#/slickgrid) or [Bootstrap 4](https://ghiscoding.github.io/aurelia-slickgrid-demos/#/slickgrid) demos. You can also clone the [aurelia-slickgrid-demos](https://github.com/ghiscoding/aurelia-slickgrid-demos) repo, it has demos for almost all bundlers (RequireJS, SystemJS and WebPack). A good place to start is the [HOWTO](https://github.com/ghiscoding/aurelia-slickgrid/wiki/HOWTO--Step-by-Step) Wiki, it has step by step instructions on how to get started with Aurelia-Slickgrid. 

### Basics
At the core, Aurelia-Slickgrid is a datagrid which requires the following 3 basic properties. 
- `column-definitions` which define each column options, it's associated field, width, etc..
- `grid-options` which define what the grid can do
   - for example `this.gridOptions = { enableFiltering: true, enableSorting: true }`
- `dataset` which is the array of data that you will pass to the grid

The most basic grid can be written with the following

#### View
```html
<template>
  <aurelia-slickgrid grid-id="grid1"
                     column-definitions.bind="columnDefinitions"
                     grid-options.bind="gridOptions"
                     dataset.bind="dataset"
                     grid-height="300"
                     grid-width="800">
  </aurelia-slickgrid>
</template>
```

#### ViewModel
```ts
import { Column, GridOption } from 'aurelia-slickgrid';

export class GridBasicComponent {
  columnDefinitions: Column[];
  gridOptions: GridOption;
  dataset: any[] = [];

  constructor() {
    this.prepareGrid();
  }

  attached() {
    this.dataset = [ /** ...your data... **/ ];
  }

  prepareGrid() {
    this.columnDefinitions = [
      { id: 'title', name: 'Title', field: 'title', sortable: true },
      { id: 'duration', name: 'Duration (days)', field: 'duration', sortable: true },
      { id: '%', name: '% Complete', field: 'percentComplete', sortable: true },
      { id: 'start', name: 'Start', field: 'start' },
      { id: 'finish', name: 'Finish', field: 'finish' },
    ];

    this.gridOptions = {
      enableSorting: true
    };    
  }
}
```

### Some Features
Alright so Aurelia-Slickgrid is just a simple wrapper then? Well actually **no**, it's a **lot more** than that... There's over 8000 lines of code (excluding all TypeScript related stuff) and a lot of functionalities just don't exist in SlickGrid itself (or it's just harder in SlickGrid), below are a few of these functionalities that only exist in Aurelia-Slickgrid 
- Built-in Filters & Editors
- OData and GraphQL Backend Services
- Export to Excel, CSV or even Tab Delimited
- I18N support (in Canada we have 2 official languages, so I18N is a must)
- Grid State & Grid Presets (allows to save the state of a grid in Local Storage then reload it with Grid Presets)
- Bootstrap theme (you could create custom theme, there's over 300+ SASS variables)
- written in TypeScript
- has unit tests
- and a lot more... for an exhaustive list of all the features implemented, see this closed tracking [issue](https://github.com/ghiscoding/aurelia-slickgrid/issues/31)

A good example of what is really easy to implement in Aurelia-Slickgrid, but requires quite a few lines of code in SlickGrid, are the Filters (Editors follow the same concept) that can be added to the grid (on top of each column). The steps to do that in SlickGrid are the following
1. loop through all column and add an `<input>` to filter the data
2. bind a `keyup` event to the input
3. and finally when the `keyup` event occurs filter the dataset and refresh the grid. 

While in Aurelia-Slickgrid, you do this with 1 line of code simply by updating your column definitions with the following
```ts
this.columnDefinitions = [
  { id: 'description', field: 'description', filterable: true, filter: { model: Filters.input } }
];
```
What is also nice is that I added over 10 type of Filters that you can use (input, singleSelect, multipleSelect, compoundDate, dateRange, slider, sliderRange, ...). Also in that list are what I call the Compound Filters, they combine an extra dropdown to choose an operator (`>`, `>=`, `<`, `<=`, ...) with a Filter, so it's like a 2 in 1 Filter which can be useful with a date picker or a number filter. 

### SlickGrid Plugins
SlickGrid is very customizable and over the years, a few plugins were created to add extra functionalities without affecting the core library. They are just external plugins that you can use with SlickGrid, some created by the author himself and some created by other users, you can see the full list [here](https://github.com/6pac/SlickGrid/tree/master/plugins). A few examples are (Cell Range Selector, Row Selection, Draggable Grouping, Header Menu, Grid Menu, Row Detail, ...). All of these plugins are available within Aurelia-Slickgrid and are easily accessible by enabling a simple flag (some plugins require a bit more setup), for example if you want to use the Grid Menu just set `enableGridMenu: true` in your Grid Options and you're good to go, Aurelia-Slickgrid will internally do all the setup for you.

Also note that I am a major contributor to the SlickGrid core library. While developing Aurelia-Slickgrid, I found and fixed a few issues in the core library and I even created some of these plugins. For example I created the Grid Menu plugin and also contributed to the Row Detail plugin and even the frozen column/row feature. 

### Contributions
Since I created the library, I had a few contributions and 1 major contributor Jeremy (@jmzagorski) which helped me with a few functionalities and also to add some standards in the library. For example, Jeremy introduced me to the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), which Aurelia itself also uses, this helps a lot when pushing a new version. With 1 command it pushes a new version on GitHub, update the changelog and outputs a clean and standardized changelog with all the commits, that I then copy over to all Aurelia-Slickgrid [releases](https://github.com/ghiscoding/aurelia-slickgrid/releases). 

### Technologies Used by the library
Some of the technologies and/or standards that Aurelia-Slickgrid uses are as follow
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
- [SASS](https://sass-lang.com/) and `node-sass` for custom styling (lib has over 300+ SASS variables) 
- [TypeScript](https://www.typescriptlang.org/) and `TSLint` to have cleaner code, typing and intellisense
- [Jest](https://jestjs.io/) for unit testing
- [Cypress](https://www.cypress.io/) for End to End testing (E2E)
- [Codecov](https://codecov.io/) for unit tests code coverage
- [CircleCI](https://circleci.com) to automate build process and unit testing

### Unit Testing 
I'm also happy to share that quite recently, I reached a major milestone in the library, a full test coverage in [Aurelia-Slickgrid](https://github.com/ghiscoding/aurelia-slickgrid/) :rocket: . I've been developing [Aurelia-Slickgrid](https://github.com/ghiscoding/aurelia-slickgrid) (and [Angular-Slickgrid](https://github.com/ghiscoding/Angular-Slickgrid)) for the past 2 years. I have been constantly adding new functionalities since then, but I also started adding Unit Tests with Jest sometime during the Spring of this year (about 8-9 months ago). I'm sure that over the time, I've spent well over a thousand hours in this library. 

#### Some Statistics on Testing
- 99.6% test coverage (~30 lines are not quite testable)
- 150 files tested 
- ~8000 lines  of code tested
- ~2200 unit tests
- a few Cypress E2E tests but the bulk are Jest Unit Tests

### Documentation
I create a ton a [Wiki](https://github.com/ghiscoding/aurelia-slickgrid/wiki) pages to explain most of the functionalities of the grid. A good stating point is the [HOWTO - Step by Step](https://github.com/ghiscoding/aurelia-slickgrid/wiki/HOWTO--Step-by-Step) Wiki which will get you started in minutes. 

### Sponsoring
Aurelia-Slickgrid is fully Open Source, I am not paid to develop it (though I had a couple of contributions, thank you ❤️) . If you use this great library on commercial projects, you might want to consider buying me a coffee via the sponsor [Ko-Fi](https://ko-fi.com/N4N679OT) link.

If we now compare the usage of both libraries, Angular-Slickgrid has (166) :star: while Aurelia-Slickgrid (57) :star: I would be happy to get more interest and usage on the Aurelia side :wink:  

### Final Word
I'd also be curious to know if any of you are using Aurelia-Slickgrid on big projects? 
Perhaps more in the future since it's now fully tested!?! 
You can reach out on [Discourse](https://discourse.aurelia.io/)

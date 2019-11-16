Hello I'm Ghislain B., I live in Montreal Quebec in Canada, which is French speaking province, and I speak both French and English nearly every day (more on that later). We use Angular at work, that was not my first choice, but I'm much more interested in Aurelia and I use it for my personal projects. I also wrote a couple of plugins/libraries for Aurelia in hope of helping and growing the Aurelia community, and today I will talk about Aurelia-Slickgrid. Please note that this article will mention Angular quite a lot and you will understand why if you continue reading.

What is Aurelia-Slickgrid you might ask? ...and what is the history behind the library?

You can start by taking a look at the [Bootstrap 3](https://ghiscoding.github.io/aurelia-slickgrid/#/slickgrid) or [Bootstrap 4](https://ghiscoding.github.io/aurelia-slickgrid-demos/#/slickgrid) demos

It's basically a datagrid and it's a wrapper on top of the popular [SlickGrid](https://github.com/mleibman/SlickGrid) jQuery library (that's been around for about 10 years). You might have heard about [Ag-Grid](https://www.ag-grid.com), well they basically got a big chunk of their ideas from SlickGrid when they started their library. At my work, nearly every project requires a datagrid for the business, we used SlickGrid a few years ago with plain jQuery (good old days), then we moved to AngularJS with [UI-Grid](http://ui-grid.info/) and finally we wanted to upgrade to Angular 2+ and we realized that there were not much free open source alternatives, well of course there are libraries like Ag-Grid and KendoUI which offer basic grid features for free but their best features are a little expensive and our budget was near zero. We decided at the time that I spend few days to find if it's possible to use SlickGrid in Angular and after a few days playing around, Angular-Slickgrid was born and Aurelia-Slickgrid (which existed a year earlier) eventually rewritten. Fast-forward to today and both libraries are alive and have had 2 major versions (3 in the case of Aurelia-Slickgrid) and are aligned in terms of functionalities. So the good thing about Angular is that whatever feature was added to Angular-Slickgrid (for work), was also added to Aurelia-Slickgrid and vice versa, they are both in sync in terms of functionalities. 

At the core, Aurelia-Slickgrid is a datagrid which requires the following 3 basic properties. 
- `column-definitions` which define each column options, it's associated field, width, etc..
- `grid-options` which define what the grid can do, for example `this.gridOptions = { enableFiltering: true, ... }`
- `dataset` which is the array of data that you will pass to the grid

Alright so Aurelia-Slickgrid is just a simple wrapper then? Well actually **no**, it's a **lot more** than that... There's over 8000 lines of code (excluding all TypeScript related stuff) and a lot of functionalities just don't exist in SlickGrid itself (or at least, harder to use in SlickGrid), below is a few of these functionalities that only exist in Aurelia-Slickgrid 
- OData/GraphQL Services
- Excel Export / CSV
- I18N support (in Canada we have 2 official languages, so I18N is a must)
- Bootstrap theme (it could themable, like Material, there's 300+ SASS variables)
- written in TypeScript
- and a lot more... 

A good example of what is really easy to implement in Aurelia-Slickgrid, but requires quite a few lines of code in SlickGrid, are the Filters that can be added on top of each column. The steps to do that in SlickGrid are
1. loop through all column and add an `<input>` to filter the data
2. bind a `keyup` event to the input
3. and finally when the `keyup` event occurs filter the dataset and refresh the grid. 

While in Aurelia-Slickgrid, you do this in 1 line of code, you change your column definitions with the following
```ts
this.columnDefinitions = [
  { id: 'description', field: 'description', filterable: true, filter: { model: Filters.input } }
];
```
What is also nice is that I added over 10 type of Filters that you can use (input, singleSelect, multipleSelect, compoundDate, dateRange, slider, sliderRange, ...). Also in that list are what I call the Compound Filters, they combine an extra dropdown to choose an operator (>, >=, <, <=, ...) with a Filter, so it's like a 2 in 1 Filter which can be useful with a date picker or a number filter. 

Since I created the library, I had a few contributions and 1 major contributor Jeremy (@jmzagorski) which helped me with a few functionalities and also to add some standards in the library. For example, Jeremy introduced me to the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), which Aurelia itself also uses, this helps a lot when pushing a new version. With 1 task it pushes a new version, update the changelog and outputs a clean and standardized changelog that I then copy over to all Aurelia-Slickgrid [releases](https://github.com/ghiscoding/aurelia-slickgrid/releases). 

Some of the technologies and/or standards that Aurelia-Slickgrid uses
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
- [SASS](https://sass-lang.com/) and `node-sass` for custom styling (lib has over 300+ SASS variables) 
- [TypeScript](https://www.typescriptlang.org/) and `TSLint` to have cleaner code, typing and intellisense
- [Jest](https://jestjs.io/) for unit testing
- [Cypress](https://www.cypress.io/) for End to End testing (E2E)
- [Codecov](https://codecov.io/) for unit tests code coverage
- [CircleCI](https://circleci.com) to automate build process and unit testing

I'm also happy to share that quite recently, I reached a major milestone in the library, a full test coverage in [Aurelia-Slickgrid](https://github.com/ghiscoding/aurelia-slickgrid/) (see the [demo](https://ghiscoding.github.io/aurelia-slickgrid/#/slickgrid) site) :rocket: . I've been developing [Aurelia-Slickgrid](https://github.com/ghiscoding/aurelia-slickgrid) (and [Angular-Slickgrid](https://github.com/ghiscoding/Angular-Slickgrid)) for the past 2 years. I have been constantly adding new functionalities since then, but I also started adding Unit Tests with Jest sometime during the Spring of this year (about 8-9 months ago). All in all, I'm sure that I've spent more than a thousand hours in this library. 

#### Some Statistics on Testing
- 99.6% test coverage (~30 lines are not quite testable)
- 150 files tested 
- ~8000 lines  of code tested
- ~2200 unit tests
- a few Cypress E2E tests but the bulk are Jest Unit Tests

Aurelia-Slickgrid is fully Open Source, I am not paid to develop it (though I had a couple of contributions, thank you ❤️) . If you use this great library on commercial projects, please consider buying my a coffee via the sponsor [Ko-Fi](https://ko-fi.com/N4N679OT) link.

If we now compare the usage of both libraries, Angular-Slickgrid has (166) :star: while Aurelia-Slickgrid (57) :star: I would be happy to get more interest and more usage on the Aurelia side :wink:  

I'd also be curious to know if any of you are using Aurelia-Slickgrid on big projects? 
Perhaps more in the future since it's now fully tested!?! 
You can reach out on [Discourse](https://discourse.aurelia.io/)

# Aurelia-Slickgrid
One of the best JavaScript data grid [SlickGrid](https://github.com/mleibman/SlickGrid) which was originally developed by @mleibman is now available to Aurelia. I personally tried a few data grids and SlickGrid beats most of them in terms of functionalities, customizability and performance (it can easily deal with even a million rows).

## Documentations
We have a new website (for version 7.x and higher), we recommend you visit the new [Documentions](https://ghiscoding.gitbook.io/aurelia-slickgrid/getting-started/quick-start) website powered by GitBook.

### Installation 
Follow the [HOWTO - Step by Step](https://github.com/ghiscoding/aurelia-slickgrid/wiki/HOWTO--Step-by-Step)

### Bootstrap support
`Aurelia-Slickgrid` works with `Bootstrap 4` and event the last `Bootstrap 5` or any other UI framework.
- [Bootstrap 4 demo](https://ghiscoding.github.io/aurelia-slickgrid-bs4-demo) / [examples repo](https://github.com/ghiscoding/aurelia-slickgrid-bs4-demo/tree/master/src/examples/slickgrid)
- [Bootstrap 5 demo](https://ghiscoding.github.io/aurelia-slickgrid) / [examples repo](https://github.com/ghiscoding/aurelia-slickgrid-demos/tree/master/webpack-bs5-demo)

### SlickGrid Source
We will be using [6pac SlickGrid fork](https://github.com/6pac/SlickGrid/) (the most active fork since the original @mleibman fork was closed some time ago by his author personal reasons).

### Goal
The goal is of course to be able to run SlickGrid within Aurelia but also to incorporate as much as possible the entire list of functionalities (and more) that SlickGrid offers (you can see a vast list of samples on the [6pac SlickGrid examples](https://github.com/6pac/SlickGrid/wiki/Examples) website).

### Demo page
[Demo page](https://ghiscoding.github.io/aurelia-slickgrid) includes sample for most of the features and it keeps growing (so you might want to consult it whenever a new version comes out).

### NPM Package
[Aurelia-Slickgrid on NPM](https://www.npmjs.com/package/aurelia-slickgrid)

## Wiki / Documentation
The Wiki is where all the documentation and instructions will go, so please consult the [Aurelia-Slickgrid - Wiki](https://github.com/ghiscoding/aurelia-slickgrid/wiki) before opening any issues. The [Wiki - HOWTO](https://github.com/ghiscoding/aurelia-slickgrid/wiki/HOWTO---Step-by-Step) is a great place to start with. You can also take a look at the [Demo page](https://ghiscoding.github.io/aurelia-slickgrid), it includes sample for most of the features and it keeps growing (so you might want to consult it whenever a new version comes out).

## Main features
You can see some screenshots below and the instructions down below.

This is a work in progress, but so far here are some of the features that `aurelia-slickgrid` brings (on top of Slickgrid itself):
- Easier use of SlickGrid within `Aurelia` as it is just a component (simply pass a column definitions and a dataset and you're good to go)
- Bootstrap Theme with SASS variables for extra customization (if you create a theme, then please make a PR)
- Auto-resize (boolean flag), will resize the datagrid viewport with available space, that includes when browser resize (basically takes available space from it's parent container)
- Inline Editors (number, float, text, longText, date, ... you can also create your own custom ones)
- Formatters to display something different in UI, for example a boolean flag can be shown as a Font-Awesome checkmark icon
- Filters (input text, select, multi-select, single-select & even custom filter)
  - input text also support operators at the beginning of the input text:
    - `<`, `<=`, `>`, `>=`, `<>`, `!=`, `==`, `*`
    - `*` can be used for startsWith and endsWith
- Support all the SlickGrid [Controls](https://github.com/6pac/SlickGrid/tree/master/controls) and [Plugins](https://github.com/6pac/SlickGrid/tree/master/plugins)
- Row(s) Selection
- Server side (backend) Services (filtering, sorting, pagination)
    - [GraphQL](https://github.com/ghiscoding/aurelia-slickgrid/wiki/GraphQL)
    - [OData](https://github.com/ghiscoding/aurelia-slickgrid/wiki/OData)
- Some features of SlickGrid itself which are working out of the gate
  - Sort/Multi-Sort (client/server side)
  - Header Row with Filters (currently support `Input` and `Select` dropdown, multi-select is planned)
  - Inline Editors (number, float, text, longText, date, ... you can also create your own custom ones)
  - Formatters (this as well includes some defaults and they are customizable)
  - Optimized DataView which brings a lot of functionalities (sort, grouping, and more)
    - even server side data is saved back into a SlickGrid DataView to use these functionalities (e.g grouping)
  - All the [SlickGrid Events](https://github.com/6pac/SlickGrid/wiki/Grid-Events) are supported, see the [Wiki](https://github.com/ghiscoding/aurelia-slickgrid/wiki/Grid-&-DataView-Events)
- Localization support with [Aurelia i18n](http://aurelia.io/docs/plugins/i18n), please read the [Wiki - Localization](https://github.com/ghiscoding/aurelia-slickgrid/wiki/Localization)
- Export to CSV
- Reload a grid with certain preset, that is Filters/Orders/Pagination (for more info, see [Grid State & Preset](https://github.com/ghiscoding/aurelia-slickgrid/wiki/Grid-State-&-Preset))
- Grouping
- Pinned (aka frozen) Columns/Rows, see the [Wiki](/ghiscoding/aurelia-slickgrid/wiki/Pinned-(aka-Frozen)-Columns-Rows)

## Missing features
What if `Aurelia-Slickgrid` is missing feature(s) versus the original `SlickGrid`?

Fear not and simply use directly the `SlickGrid` and `DataView` objects that are expose from the start through Event Emitters. For more info continue reading on [Wiki - SlickGrid & DataView objects](/ghiscoding/aurelia-slickgrid/wiki/SlickGrid-&-DataView-Objects) and [Wiki - Grid & DataView Events](https://github.com/ghiscoding/aurelia-slickgrid/wiki/Grid-&-DataView-Events)

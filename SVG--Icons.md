#### index
- [Using built-in Themes](/ghiscoding/aurelia-slickgrid/wiki/SVG-Icons#using-built-in-themes)
- [Using SVG with SASS](/ghiscoding/aurelia-slickgrid/wiki/SVG-Icons#using-custom-svgs-with-sass)

### Description
Aurelia-Slickgrid was built with a Font set, mainly Font-Awesome 4, and if you use SASS it was easy enough to replace Font-Awesome to any other Font based set. The question is how do we use SVG instead of a Font? Most frameworks are switching to SVGs instead of Fonts (for smaller size and also efficiency). Aurelia-Slickgrid now has 2/3 Styling Themes that support SVGs which are Material Design & Salesforce Themes. These 2 new Themes use a subset of [Material Design Icons](https://materialdesignicons.com/) SVGs (even a portion of the Salesforce theme). There are no Font-Awesome 5, I wouldn't mind adding a new Theme for that and if you wish to contribute then please open a new issue.

If you use SASS, you will find out that it's super easy to use either (Font) or (SVG), you simply have to replace the SASS necessary variables, more on that later.

### Demo
- Material Theme - [demo](https://ghiscoding.github.io/aurelia-slickgrid/#/slickgrid/example27)
- Salesforce Theme - [demo](https://ghiscoding.github.io/aurelia-slickgrid/#/slickgrid/example28)

### Using built-in Themes
The Material & Salesforce Themes are now using SVGs for the icons used by the grid. Each built-in Themes have CSS and SASS files associated with each theme. To take benefit of this, just import whichever CSS/SASS file associated to the Theme you wish to use.

##### with CSS
```scss
/* style.css */
@import 'aurelia-slickgrid/dist/styles/css/slickgrid-theme-bootstrap.css';

/* or other Themes */
// @import 'aurelia-slickgrid/dist/styles/css/slickgrid-theme-material.css'
// @import 'aurelia-slickgrid/dist/styles/css/slickgrid-theme-salesforce.css'
```

##### with SASS
```scss
/* change any SASS variables before loading the theme */
$primary-color: green;

/* style.scss */
@import 'aurelia-slickgrid/dist/styles/sass/slickgrid-theme-bootstrap.scss';

// or other Themes
// @import 'aurelia-slickgrid/dist/styles/sass/slickgrid-theme-material.scss'
// @import 'aurelia-slickgrid/dist/styles/sass/slickgrid-theme-salesforce.scss'
```

### Using Custom SVGs with SASS
You could use Custom SVGs and create your own Theme and/or a different set of SVG Icons, each of the icons used in Aurelia-Slickgrid has an associated SASS variables which allow you to override any one of them. All grid of the icons are loaded with the `content` property of the `:before` pseudo (for example, see this [line](https://github.com/ghiscoding/aurelia-slickgrid/blob/master/src/aurelia-slickgrid/styles/slick-bootstrap.scss#L357)) and the difference between Font and SVG is simple, if you want to use a Font then you use the Font Unicode but if you want an SVG then you use a `url` with `svg+xml` as shown below. 

##### with Font
```scss
$primary-color: blue;
$icon-sort-color:       $primary-color
$icon-sort-asc:         "\f0d8";
$icon-sort-desc:        "\f0d7";
$icon-sort-font-size:   13px;
$icon-sort-width:       13px;

// then on the last line, import the Theme that you wish to override
@import 'aurelia-slickgrid/dist/styles/sass/slickgrid-theme-bootstrap.scss';
```

##### with SVG
```scss
// a simple utility that will encode a color with hash sign into a valid HTML URL (e.g. #red => %23red)
// you could also skip the use of this and simply manually change # symbol to %23
@import 'aurelia-slickgrid/dist/styles/sass/sass-utilities';

$primary-color: blue;

$icon-sort-color:       $primary-color
$icon-sort-asc:         url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" fill="#{encodecolor($icon-sort-color)}" viewBox="0 0 24 24"><path d="M13,20H11V8L5.5,13.5L4.08,12.08L12,4.16L19.92,12.08L18.5,13.5L13,8V20Z"></path></svg>');
$icon-sort-desc:        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" fill="#{encodecolor($icon-sort-color)}" viewBox="0 0 24 24"><path d="M11,4H13V16L18.5,10.5L19.92,11.92L12,19.84L4.08,11.92L5.5,10.5L11,16V4Z"></path></svg>');
$icon-sort-font-size:   13px;
$icon-sort-width:       13px;

// then on the last line, import the Theme that you wish to override
@import 'aurelia-slickgrid/dist/styles/sass/slickgrid-theme-material.scss';
```
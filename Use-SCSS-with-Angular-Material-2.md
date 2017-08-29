### Updating existing projects:
* `ng set defaults.styleExt scss`
* Update `.angular-cli.json`:
```json
"styles": [
    "styles.scss"
]
```
Link: https://stackoverflow.com/questions/36220256/angular2-angular-cli-sass-options
### Create custom theme:
* Create color palette in variables.scss
* Create theme.scss file for defining custom theme
* Include it in `.angular-cli.json`
```json
"styles": [
    "styles.scss",
    "theme.scss"
]
```
Link: https://material.angular.io/guide/theming
### Use SCSS to access variables in Material Design
* Include `variables.scss`: `@import "variables.scss"`
* Extract color by using `mat-color` mixin:
```scss
div {
   background-color: mat-color($app-primary)
}
Link: https://material.angular.io/guide/theming-your-components
```
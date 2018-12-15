We used the css extension Sass for styling to have access to reusable variables as well as the option to share styles using inheritance. [Learn more about sass](https://sass-lang.com/guide).

# Custom Theme
Angular has built-in themes which can simply be imported into the src/styles.scss to use throughout an Angular application:
```
deeppurple-amber.css
indigo-pink.css
pink-bluegrey.css
purple-green.css
```
However, using a custom theme provides flexibility to design an application using necessary and unique styling. The custom theme for this application can be found in src/theme.scss. This application's custom theme does the following:
* Import the mat-core() sass mixin to have access to common styles.
* Declare variables holding all of the various shades and contrasting colors for the primary, complementary, and warning themes -- the palettes.
* Declare the palettes for the primary theme, complementary theme, and warning theme -- with each consisting of a default, lighter, and darker hue.
* Declare a theme variable composed of a primary theme, complementary theme, and warning theme.
* Make the custome theme available throughout the application by including it as an angular-material-theme.

theme.scss is then imported into the application's global sass file, src/styles.scss where it is made available throughout the application by means of a class, `.my-theme`.

[More about custom themes](https://material.angular.io/guide/theming).

# src/theme.scss
```sass
@import '~@angular/material/theming';
@include mat-core();
$dark-primary-text: rgba(black, 0.87);
$light-primary-text: white;
$orangePallet: (
    50: #fff2e0,
    100: #ffdeb3,
    200: #ffc980,
    300: #ffb34d,
    400: #ffa226,
    500: #ff9200,
    600: #ff8a00,
    700: #ff7f00,
    800: #ff7500,
    900: #ff6300,
    A100: #ffffff,
    A200: #fff6f2,
    A400: #ffd4bf,
    A700: #ffc3a6,
    contrast: (
        50 : #000000,
        100 : #000000,
        200 : #000000,
        300 : #000000,
        400 : #000000,
        500 : #000000,
        600 : #000000,
        700 : #000000,
        800 : #000000,
        900 : #000000,
        A100 : #000000,
        A200 : #000000,
        A400 : #000000,
        A700 : #000000,
      )
);

$bluePallete: (
    50 : #e2e5f9,
    100 : #b6bdef,
    200 : #8691e5,
    300 : #5665da,
    400 : #3144d2,
    500 : #0d23ca,
    600 : #0b1fc5,
    700 : #091abd,
    800 : #0715b7,
    900 : #030cab,
    A100 : #d4d6ff,
    A200 : #a1a4ff,
    A400 : #6e72ff,
    A700 : #5559ff,
    contrast: (
        50 : #000000,
        100 : #000000,
        200 : #000000,
        300 : #ffffff,
        400 : #ffffff,
        500 : #ffffff,
        600 : #ffffff,
        700 : #ffffff,
        800 : #ffffff,
        900 : #ffffff,
        A100 : #000000,
        A200 : #000000,
        A400 : #000000,
        A700 : #ffffff,
    )
);

$redPallete: (
    50 : #ffe0e0,
    100 : #ffb3b3,
    200 : #ff8080,
    300 : #ff4d4d,
    400 : #ff2626,
    500 : #ff0000,
    600 : #ff0000,
    700 : #ff0000,
    800 : #ff0000,
    900 : #ff0000,
    A100 : #ffffff,
    A200 : #fff2f2,
    A400 : #ffbfbf,
    A700 : #ffa6a6,
    contrast: (
        50 : #000000,
        100 : #000000,
        200 : #000000,
        300 : #000000,
        400 : #ffffff,
        500 : #ffffff,
        600 : #ffffff,
        700 : #ffffff,
        800 : #ffffff,
        900 : #ffffff,
        A100 : #000000,
        A200 : #000000,
        A400 : #000000,
        A700 : #000000,
    )
);


$my-theme-primary: mat-palette($orangePallet, 700, 300, 900);
$my-theme-accent: mat-palette($bluePallete, 700, 300, 900);
$my-theme-warn: mat-palette($redPallete, 700, 300, 900);

$my-app-theme: mat-light-theme($my-theme-primary, $my-theme-accent, $my-theme-warn);
@include angular-material-theme($my-app-theme);
```

# src/styles.scss
```sass
@import 'theme.scss';
...

.my-theme {
    @include angular-material-theme($my-app-theme);
}
```
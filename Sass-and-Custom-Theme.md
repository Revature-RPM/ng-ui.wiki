We used the css extension Sass for styling to have access to reusable variables as well as the option to share styles using inheritance. [Learn more about sass](https://sass-lang.com/guide).

# Custom Theme
Angular has built-in themes which can simply be imported into a css or sass file:
```
deeppurple-amber.css
indigo-pink.css
pink-bluegrey.css
purple-green.css
```
The custom theme for this application can be found in src/theme.scss. A custom theme does two things:
1. Import the mat-core() sass mixin to have access to common styles.
2. Declare a theme variable composed of a primary theme, complementary theme, and warning theme.

The primary, complementary, and warning themes are all palletes which are collections of various shades of a particlar color as well as contrasting colors.
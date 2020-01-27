What follows is our preferred methodology for front-end development. Keeping our front-end tooling consistent across projects should help reduce context switching. Refer to the theme in our [Drupal 8 starter](https://github.com/adaptdk/drupal8-starter) for an example implementation.

These rules aren't set in stone. In the [words of Orwell](https://www.writingclasses.com/toolbox/tips-masters/george-orwell-6-questions-6-rules):
> Break any of these rules sooner than say anything outright barbarous.

## Build tool

- [Laravel Mix](https://github.com/JeffreyWay/laravel-mix): Provides a convenient wrapper around webpack. Despite the name, it's not specific to Laravel. It solves the 80% use case really well.

## Typography

- [RFS](https://github.com/twbs/rfs): Responsive type sizing

## CSS

- [Sass](https://sass-lang.com): Do I need to explain? (we prefer the `.scss` syntax)
- [TailwindCSS](https://tailwindcss.com): Utility CSS library. Using this helps reduce the amount of custom sass we need to write. [Pay attention to file size](https://tailwindcss.com/docs/controlling-file-size/) when using this tool. Check out the [Drupal 8 starter](https://github.com/adaptdk/drupal8-starter) for an example of Tailwind + Purge CSS + Laravel mix

## VDOM JS Framework

- [Preact](https://preactjs.com/): If you are considering using React, please first consider Preact in order to reduce bundle size.

## Component Spacing

- Prefer `margin-bottom` and avoid `margin-top` for component spacing. This helps ensure components can be re-arranged without breaking the layout.
- Use a standard unit for `margin-bottom` so that components will each have the same spacing (further encouraging re-arranging). If the project uses tailwind, use the [margin utility classes](https://tailwindcss.com/docs/margin), for instance: `.mb-10`.
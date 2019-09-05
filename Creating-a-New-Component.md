# Contributing components
Each component requires several files.

## Assuming "foo" is the component:

### SCSS

1. `scss/components/foo.scss` 
1. `src/foo.scss` 
    - `@import "../scss/components/foo.scss"`, include fonts or icons if the component will need them.

### Testing

1. in `test/templates/index.njk` add `<li><a href="foo">.fd-foo</a></li>`
1. create `test/templates/foo/data.json` to define properties, modifiers, states and aria options (i.e., a primitive schema) for the component. The only requirement is `id`. 
1. `test/templates/foo/component.njk` is Nunjucks macro with a basic constructor. 
    - Do not use additional components. This should be a pure implementation of the new component. Placeholder classes are available in `test/resouces/layout.css` if needed (for example, use `<button class="btn-playground">Click</button>` instead of `<button class="fd-button">Click</button>`. 
1. `test/templates/foo/index.njk` imports above macro and data file to output the base component
   - be sure to encapsulate each example inside `format` utility from `test/templates/format.njk` in order for it to be captured by the visual testing framework.
   - an example should be created for each additional class or variation of your component.
1. Run `npm run start:playground`. Navigate to `localhost:3030/foo` to see the page.
> Note: The server must be restarted if `data.json` changes. It will hot reload changes to any other files.

### Documentation

1. add component page to `docs/pages/components`
  - be sure to include relevant examples and information about different states.
1. add component to `docs/_data/components.yml` for it to show in the component list
1. add component to `docs/_data/sidebars/left-navigation-sidebar.yml` for it to show in the sidebar
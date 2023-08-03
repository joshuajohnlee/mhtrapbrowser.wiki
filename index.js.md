Index.js is the main React component which routes to different elements using the React HashRouter. I hope to use the Browser router eventually, however hosting on GitHub pages does not support it.

# Structure

## Includes

Index.ks includes React and the React router, as well as all of the below listed components.
CSS files are includes from [[styles.css]].

## Router
The `Routing` function contains:
- The [[PageHeader.js]] component, which appears on every page.
- Routes to:
    - The index element: [[Home.js]]
    - The `/mhtrapbrowser` URL (which returns to the same as index): [[Home.js]]
    - The `/weapons` URL: [[WeaponApp.js]]
    - The `/bases` URL: [[BaseApp.js]]
    - The `/help` URL: [[Help.js]]
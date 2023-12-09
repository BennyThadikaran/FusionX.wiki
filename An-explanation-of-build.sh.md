This shell script generates a dist folder with bundled and minified javascript and css.

Below are steps:

1. Create the `dist` folder and other project folders
2. Create a temporary `src/public/js/main.js` file (used by RollupJs to generate bundled css and js files). Append lines to import css files.
3. Append the contents of `src/public/js/app.js` into `main.js`.
4. Run `rollup` with the config file `rollup.config.mjs` in the project root. This outputs `dist/bundled.min.js` and `dist/bundled.min.css` and `dist/admin.min.js`.
5. Run `rollup` to convert `src/public/js/validate.js/src/validate.js` to `cjs` format and output to `src/services/validate.js`
6. Delete `main.js` and move the generated files to its respective folders in `dist`
7. Copy all other files in `src` to `dist` folder including the package.json in the project root.
8. Lastly remove some lines of code from `server.js` which are not required in production. I used a combination of `sed` and `grep` commands to achieve it.
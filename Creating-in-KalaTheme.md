This documents creating a theme with KalaStatic within.

1. Install [KalaTheme](https://www.drupal.org/project/kalatheme)

2. Create a new folder for the theme, something like `sites/all/themes/kt_sub`

3. Extract [KalaStatic](https://github.com/kalamuna/kalastatic) to a sub-folder `sites/all/themes/kt_sub/kalastatic`

4. Create a `sites/all/themes/kt_sub/kt_sub.info` file with the following contents:
  ```
  name = kt_sub 
  description = A Kalatheme subtheme powered by Twitter Bootstrap & Science. 
  base theme = kalatheme 
  core = 7.x 
  regions[content] = Content 
  stylesheets[all][] = kalastatic/build/styles/main.css
  stylesheets[all][] = css/kt_sub.css 
  ```

5. Build Kalastatic:
  ```
  cd sites/all/themes/kt_sub/kalastatic
  npm install
  npm test
  ```
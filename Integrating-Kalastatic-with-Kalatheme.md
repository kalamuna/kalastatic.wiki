This documents creating a Drupal 7 installation that binds [Kalatheme](https://www.drupal.org/project/kalatheme) with Kalastatic.

1. Install [Kalatheme](https://www.drupal.org/project/kalatheme)

2. Create a new folder for your Kalathem subtheme, something like `sites/all/themes/mysubtheme`. See [Using Kalatheme and Best Practices](https://github.com/drupalprojects/kalatheme/wiki/Using-Kalatheme-and-Best-Practices) for more info.

3. Extract [Kalastatic](https://github.com/kalamuna/kalastatic) to a sub-folder `sites/all/themes/mysubtheme/mysubtheme`

4. Create a `sites/all/themes/mysubtheme/mysubtheme.info` file with the following contents:
  ```
  name = mysubtheme 
  description = A Kalatheme subtheme powered by Twitter Bootstrap & Science. 
  base theme = kalatheme 
  core = 7.x 
  regions[content] = Content 
  stylesheets[all][] = kalastatic/build/styles/main.css
  stylesheets[all][] = css/mysubtheme.css 
  ```

5. Build Kalastatic:
  ```
  cd sites/all/themes/mysubtheme/kalastatic
  npm install
  npm test
  ```
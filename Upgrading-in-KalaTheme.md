To upgrade KalaStatic when it lives in the KalaTheme context, go through the following:

1. Create a new branch in your theme
  ```
  git checkout -b upkstatic
  ```

2. Delete the `kalastatic` folder from the theme

3. Download the latest version of KalaStatic by [visiting the KalaStatic project page](https://github.com/kalamuna/kalastatic) and clicking [Download ZIP](https://github.com/kalamuna/kalastatic/archive/master.zip)

4. Extract it to `kalastatic` within your theme

5. Review and restore any of your custom changes with:
  ```
  git diff
  ```

6. Add the changes
  ```
  git add -A
  ```

7. Commit and push the changes
  ```
  git commit -m "Update KalaStatic"
  git push origin upkstatic
  ```
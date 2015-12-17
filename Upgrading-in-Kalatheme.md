To upgrade Kalastatic when it lives in the Kalatheme context, go through the following:

1. Create a new branch in your theme
  ```
  git checkout -b upkstatic
  ```

2. Delete the `kalastatic` folder from the theme

3. Download the latest version of Kalastatic by [visiting the Kalastatic project page](https://github.com/kalamuna/kalastatic) and clicking [Download ZIP](https://github.com/kalamuna/kalastatic/archive/master.zip)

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
  git commit -m "Update Kalastatic"
  git push origin upkstatic
  ```
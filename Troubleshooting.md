Here are a few things you can do to troubleshoot KalaStatic.

## 1. Check Dependencies

KalaStatic requires [node](http://nodejs.org/) >=0.12:

    node --version
    npm --version

## 2. Clear caches and local changes

Sometimes older node modules and various local changes can cause issues. Clearing them may help:

    git reset --hard HEAD
    git clean -d -x -f
    rm -rf node_modules
    rm -rf ~/.npm
    npm install